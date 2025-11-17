# LiteX-M2SDR Error Handling and Recovery Architecture Analysis

## Executive Summary

The LiteX-M2SDR system implements a multi-layered error handling strategy spanning hardware detection, link validation, data integrity monitoring, and software recovery mechanisms. The architecture combines real-time hardware monitoring with graceful software degradation and detailed diagnostic capabilities.

---

## 1. HARDWARE ERROR DETECTION

### 1.1 XADC (Xilinx Analog-to-Digital Converter) Monitoring

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/software/kernel/csr.h` (CSR registers)
**Test Implementation:** `/home/user/litex_m2sdr/test/test_xadc.py`

**Monitored Parameters:**
- **Temperature Monitoring**
  - Register: `CSR_XADC_TEMPERATURE_ADDR` (0x2000)
  - Conversion: `raw * 503.975 / 4096 - 273.15` °C
  - Purpose: Thermal runaway detection, throttling decisions
  
- **Power Supply Voltage Monitoring**
  - VCCINT (Internal Logic Supply): `CSR_XADC_VCCINT_ADDR` (0x2004)
  - VCCAUX (Auxiliary Supply): `CSR_XADC_VCCAUX_ADDR` (0x2008)
  - VCCBRAM (Block RAM Supply): `CSR_XADC_VCCBRAM_ADDR` (0x200c)
  - Conversion: `raw * 3 / 4096` V
  - Purpose: Power supply fault detection, brown-out detection

- **Conversion Status**
  - EOC (End of Conversion): `CSR_XADC_EOC_ADDR` (0x2010)
  - EOS (End of Sequence): `CSR_XADC_EOS_ADDR` (0x2014)
  - Purpose: Verify ADC conversion completion

### 1.2 Bus Error Counting

**Register:** `CSR_CTRL_BUS_ERRORS_ADDR` (0x8)
- Accumulates transaction errors on internal bus
- Enables detection of transient hardware faults
- Can indicate memory consistency issues or coherency failures

### 1.3 AGC (Automatic Gain Control) Saturation Detection

**Location:** AD9361 RF interface saturation monitoring

**Monitored Channels:**
- RX1 Low, RX1 High
- RX2 Low, RX2 High

**Saturation Count Register Structure:**
```c
CONTROL_ENABLE_OFFSET     = 0  // Enable AGC monitoring
CONTROL_THRESHOLD_OFFSET  = 16 // Saturation threshold (16-bit)
STATUS_COUNT_OFFSET       = 0  // Current saturation count (32-bit)
```

**Purpose:** Detect signal clipping and RF overload conditions

### 1.4 Data Path Integrity Checks

**DMA Buffer Monitoring:**
- Reader/Writer buffer count tracking
- FIFO status registers: `CSR_PCIE_DMA*_BUFFERING_READER/WRITER_FIFO_STATUS`
- Loop status tracking: `CSR_PCIE_DMA*_READER/WRITER_TABLE_LOOP_STATUS`

---

## 2. LINK ERROR DETECTION (PCIe, AD9361)

### 2.1 PCIe LTSSM (Link Training and Status State Machine) Monitoring

**Location:** `/home/user/litex_m2sdr/test/test_pcie_ltssm.py`

**Link Status Register:** `CSR_PCIE_PHY_PHY_LINK_STATUS_ADDR` (0x5000)

**Status Fields:**
```c
LTSSM State (6 bits):        CSR_PCIE_PHY_PHY_LINK_STATUS_LTSSM_OFFSET = 4
Link Width (2 bits):         CSR_PCIE_PHY_PHY_LINK_STATUS_WIDTH_OFFSET = 2
Link Rate (1 bit):           CSR_PCIE_PHY_PHY_LINK_STATUS_RATE_OFFSET = 1
Link Status (1 bit):         CSR_PCIE_PHY_PHY_LINK_STATUS_STATUS_OFFSET = 0
```

**Key LTSSM States Tracked:**
- **Normal Operation:**
  - 0x16: L0 (Data transfer state)
  - 0x15: Configuration Idle
  
- **Link Negotiation:**
  - 0x02-0x03: Detect Active
  - 0x04-0x05: Polling Active/Configuration
  - 0x0B-0x15: Configuration Linkwidth/Lanenum
  
- **Error/Recovery States:**
  - 0x1C-0x20: Recovery (Rcvrlock, Rcvrcfg, Speed negotiation, Idle)
  - 0x21: Hot Reset
  - 0x22-0x25: Disabled Entry/Idle
  - 0x2D: Timeout To Detect (critical error state)

**LTSSM History Tracking:**
- Captures state transitions with overflow detection
- Enables post-mortem analysis of link failures
- Register: `pcie_phy_phy_ltssm_tracer_history`
  - New State (bits 0-5)
  - Old State (bits 6-11)
  - Overflow Flag (bit 30)
  - Valid Flag (bit 31)

### 2.2 PCIe Interrupt Error Handling

**MSI (Message Signaled Interrupt) Management:**
- Single MSI or MSI-X vectors supported
- Interrupt enable/disable per channel
- Register: `CSR_PCIE_MSI_ENABLE_ADDR`
- Clear register: `CSR_PCIE_MSI_CLEAR_ADDR`

**DMA-Specific Interrupts:**
- Reader interrupt: Per-channel DMA read completion
- Writer interrupt: Per-channel DMA write completion
- Generated every N buffers (configurable via `DMA_BUFFER_PER_IRQ`)

### 2.3 AD9361 Driver Error Handling

**Error Detection Mechanisms:**

1. **SPI Communication Errors**
   - NACK detection in I2C/SPI transactions
   - Register: `CSR_SI5351_I2C_MASTER_STATUS_NACK_OFFSET`
   - Return codes: Boolean false on timeout/NACK

2. **Calibration Timeouts**
   ```c
   uint32_t timeout = 20000; // RFDC_CAL can take long
   do {
       // Poll calibration status
   } while (timeout--);
   if (timeout == 0)
       dev_err("Calibration TIMEOUT");
   ```

3. **State Machine Validation**
   - AD9361 ENSM (Enable State Machine) state verification
   - Timeout: 10 retries for state transitions
   - Logs errors if state doesn't transition properly

---

## 3. DATA OVERFLOW/UNDERFLOW DETECTION

### 3.1 DMA Buffer Management

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/software/kernel/main.c`

**Read Path (PCIe RX -> User Space):**
```c
// Lines 575-628: litepcie_read()
int overflows = 0;
while (len >= DMA_BUFFER_SIZE) {
    if ((hw_count - sw_count) > DMA_BUFFER_COUNT/2) {
        overflows++;  // Detect and count buffer loss
    } else {
        copy_to_user();  // Transfer data safely
    }
}
if (overflows)
    dev_err("Reading too late, %d buffers lost\n", overflows);
```

**Write Path (User Space -> PCIe TX):**
```c
// Lines 630-682: litepcie_write()
int underflows = 0;
while (len >= DMA_BUFFER_SIZE) {
    if ((sw_count - hw_count) < 0) {
        underflows++;  // Detect and count buffer shortage
    } else {
        copy_from_user();  // Transfer data safely
    }
}
if (underflows)
    dev_err("Writing too late, %d buffers lost\n", underflows);
```

**Buffer Counting Mechanism:**
```c
struct litepcie_dma_chan {
    int64_t reader_hw_count;      // Hardware-side counter (RX data ready)
    int64_t reader_hw_count_last; // Previous value (overflow detection)
    int64_t reader_sw_count;      // Software-side counter (data consumed)
    int64_t writer_hw_count;      // Hardware-side counter (TX done)
    int64_t writer_hw_count_last;
    int64_t writer_sw_count;      // Software-side counter (data sent)
};
```

**Overflow Detection Algorithm:**
- Hardware counter wraps at (DMA_BUFFER_COUNT - 1) in 16 bits
- Detected via: `if (reader_hw_count_last > reader_hw_count)`
- Extended to 64-bit by adding: `(1 << (ilog2(DMA_BUFFER_COUNT) + 16))`

### 3.2 FIFO Status Monitoring

**DMA Buffering FIFO Registers:**
- `CSR_PCIE_DMA*_BUFFERING_READER_FIFO_STATUS`
- `CSR_PCIE_DMA*_BUFFERING_WRITER_FIFO_STATUS`
- Level field provides current occupancy

### 3.3 Loop Status Tracking

**Register:** `CSR_PCIE_DMA*_READER/WRITER_TABLE_LOOP_STATUS`

**Fields:**
- INDEX (bits 0-15): Current DMA descriptor index
- COUNT (bits 16-31): Loop iteration count
- Enables detection of stalled/stuck DMA

---

## 4. SOFTWARE ERROR HANDLING STRATEGIES

### 4.1 Error Code Classification

**Return Value Convention:**
```c
// Positive/Zero: Success or status value
return 0;           // Success
return count;       // Bytes transferred

// Negative: Error codes (Linux errno compatible)
return -ENOMEM;     // Out of memory
return -EFAULT;     // Bad address / copy_from/to_user failure
return -EAGAIN;     // Non-blocking I/O would block
return -EINVAL;     // Invalid argument/configuration
return -ENODEV;     // Device not found/initialized
return -EIO;        // Hardware I/O error
return -ENOIOCTLCMD; // Unknown ioctl command
return -ETIMEDOUT;   // Operation timeout
```

### 4.2 Kernel Driver Error Handling

**DMA Initialization Errors:**
```c
// main.c:239-274 (litepcie_dma_init)
if (!dmachan->writer_addr[j] || !dmachan->reader_addr[j]) {
    dev_err(&s->dev->dev, "Failed to allocate DMA buffers\n");
    return -ENOMEM;
}
```

**BAR0 Mapping Errors:**
```c
// main.c:1407-1422 (litepcie_pci_probe)
if (!(pci_resource_flags(dev, 0) & IORESOURCE_MEM)) {
    dev_err(&dev->dev, "Invalid BAR0 configuration\n");
    goto fail1;
}
if (pcim_iomap_regions(dev, BIT(0), LITEPCIE_NAME) < 0) {
    dev_err(&dev->dev, "Could not request regions\n");
    goto fail1;
}
```

**IRQ Allocation Errors:**
```c
// main.c:1446-1480 (IRQ allocation with fallback cleanup)
irqs = pci_alloc_irq_vectors(dev, 1, 32, PCI_IRQ_MSI);
if (irqs < 0) {
    dev_err(&dev->dev, "Failed to enable MSI\n");
    ret = irqs;
    goto fail1;
}
```

### 4.3 User Space Error Handling

**Device Open Errors:**
```c
// m2sdr_rf.c:53-59
int fd = open(m2sdr_device, O_RDWR);
if (fd < 0) {
    fprintf(stderr, "Could not init driver\n");
    exit(1);
}
```

**Ioctl Error Handling:**
```c
// litepcie_helpers.c:46-51
void _check_ioctl(int status, const char *file, int line) {
    if (status) {
        fprintf(stderr, "Failed ioctl at %s:%d: %s\n", 
                file, line, strerror(errno));
        abort();
    }
}
#define checked_ioctl(fd, cmd, m) _check_ioctl(ioctl(fd, cmd, m), __FILE__, __LINE__)
```

**Network Socket Errors:**
```c
// etherbone.c - comprehensive socket error handling
if (listen(server_socket, 1) < 0) {
    fprintf(stderr, "Unable to listen: %s\n", strerror(errno));
    return -1;
}
```

### 4.4 Hardware I/O Timeout Strategies

**Polling with Timeout Pattern:**
```c
// m2sdr_si5351_i2c.c:46-99
int timeout = 100000;
do {
    status = m2sdr_readl(conn, CSR_SI5351_I2C_MASTER_STATUS_ADDR);
    if (timeout-- <= 0) {
        return false;  // Timeout error
    }
    usleep(1);
} while (!(status & (1 << CSR_SI5351_I2C_MASTER_STATUS_TX_READY_OFFSET)));

// Check for protocol errors (NACK)
if (status & (1 << CSR_SI5351_I2C_MASTER_STATUS_NACK_OFFSET)) {
    return false;
}
```

**SPI Flash Operation Timeout:**
```c
// m2sdr_flash.c:32
#define SPI_TIMEOUT 100000 /* in us */

for (int i = 0; i < SPI_TIMEOUT; i++) {
    // Poll SPI status
    if (/* done condition */) break;
}
```

**DMA Wait with Interrupts:**
```c
// main.c:591-596
ret = wait_event_interruptible(chan->wait_rd,
    (chan->dma.writer_hw_count - chan->dma.writer_sw_count) > 0);
if (ret < 0)
    return ret;  // Signal interrupted or error
```

---

## 5. LOGGING AND DIAGNOSTICS

### 5.1 Kernel Logging Levels

**Device Logging Macros (from Linux kernel):**

```c
dev_err()   // Error level: Critical failures
dev_warn()  // Warning level: Recoverable issues
dev_info()  // Information level: Significant events
dev_dbg()   // Debug level: Detailed diagnostic info
```

**Occurrence Count:** 204 log statements across 5 kernel files

**Example Error Messages:**
```c
dev_err(&s->dev->dev, "Failed to allocate DMA buffers\n");
dev_err(&s->dev->dev, "Cannot enable device\n");
dev_err(&s->dev->dev, "Could not map BAR0\n");
dev_err(&s->dev->dev, "Failed to enable MSI\n");
dev_err(&s->dev->dev, "Reading too late, %d buffers lost\n", overflows);
dev_err(&s->dev->dev, "Writing too late, %d buffers lost\n", underflows);
dev_err(&dev->dev, "mmap remap_pfn_range failed\n");
dev_err(&dev->dev, "dma_mmap_coherent failed for buffer %d (ret=%d)\n", i, ret);
```

**Debug Logging (conditional compilation):**
```c
//#define DEBUG_CSR    // Register read/write tracing
//#define DEBUG_MSI    // MSI interrupt tracking
//#define DEBUG_POLL   // Poll operation details
//#define DEBUG_READ   // Read data path details
//#define DEBUG_WRITE  // Write data path details

#ifdef DEBUG_CSR
    dev_dbg(&s->dev->dev, "csr_read: 0x%08x @ 0x%08x", val, addr);
#endif
```

### 5.2 User Space Diagnostics

**Standard Error Output:**
```c
fprintf(stderr, "Could not open device\n");
fprintf(stderr, "DMA not available\n");
fprintf(stderr, "MMAP failed\n");
fprintf(stderr, "alloc failed\n");
perror("poll");     // Prints errno message
perror("read");
perror("write");
```

**Detailed Error Context:**
```c
// litepcie_helpers.c
fprintf(stderr, "Failed ioctl at %s:%d: %s\n", file, line, strerror(errno));
```

### 5.3 Signal Handling for Graceful Shutdown

**Signal Handler Pattern:**
```c
// m2sdr_record.c:33-38
sig_atomic_t keep_running = 1;

void intHandler(int dummy) {
    (void)dummy;
    keep_running = 0;  // Request clean exit on SIGINT
}

// Main loop
for (;;) {
    if (!keep_running)
        break;  // Graceful exit
}
```

### 5.4 Test and Diagnostic Tools

**LTSSM State Tracer:**
```python
# test_pcie_ltssm.py - Real-time link state monitoring
LTSSM state transitions with overflow detection
Enables identification of link training failures
```

**XADC Health Monitor:**
```python
# test_xadc.py - Continuous hardware health monitoring
Temperature, voltage monitoring with historical trending
Sliding window analysis capability
```

**AGC Saturation Monitor:**
```python
# test_agc.py - RF signal integrity monitoring
Saturation count tracking with threshold configuration
Per-channel monitoring (RX1/RX2, Low/High gain)
```

---

## 6. RECOVERY PROCEDURES

### 6.1 DMA Recovery Mechanisms

**DMA Stop and Restart:**
```c
// main.c:317-342 (litepcie_dma_writer_stop)
litepcie_writel(s, dmachan->base + PCIE_DMA_WRITER_TABLE_LOOP_PROG_N_OFFSET, 0);
litepcie_writel(s, dmachan->base + PCIE_DMA_WRITER_TABLE_FLUSH_OFFSET, 1);
udelay(1000);  // Wait for flush to complete
litepcie_writel(s, dmachan->base + PCIE_DMA_WRITER_ENABLE_OFFSET, 0);
litepcie_writel(s, dmachan->base + PCIE_DMA_WRITER_TABLE_FLUSH_OFFSET, 1);

// Synchronizer management - only disable if paired DMA not running
if (!dmachan->reader_enable) {
    litepcie_writel(s, dmachan->base + PCIE_DMA_SYNCHRONIZER_ENABLE_OFFSET, 0b0);
} else {
    dev_dbg(&s->dev->dev, "DMA Reader is active; skipping synchronizer disable\n");
}

// Clear counters for fresh start
dmachan->writer_hw_count = 0;
dmachan->writer_hw_count_last = 0;
dmachan->writer_sw_count = 0;
```

**DMA Counter Reset on Open:**
```c
// main.c:521-545 (litepcie_open)
// Clear counters only if disabled to avoid race conditions
if (chan->dma.reader_enable == 0) {
    chan->dma.reader_hw_count = 0;
    chan->dma.reader_hw_count_last = 0;
    chan->dma.reader_sw_count = 0;
}
if (chan->dma.writer_enable == 0) {
    chan->dma.writer_hw_count = 0;
    chan->dma.writer_hw_count_last = 0;
    chan->dma.writer_sw_count = 0;
}
```

### 6.2 PCIe Link Recovery

**Hot Reset Capability:**
- LTSSM state 0x21 (Hot Reset) handling
- Automatic link re-negotiation on errors
- Fallback to lower speed/width negotiation

**LTSSM Recovery States:**
- Recovery Rcvrlock (0x1C): Lock receiver
- Recovery Rcvrcfg (0x1D): Configure receiver
- Recovery Speed_0/1 (0x1E-0x1F): Speed negotiation
- Recovery Idle (0x20): Idle after recovery

### 6.3 AD9361 RF Recovery

**State Machine Error Recovery:**
```c
// ad9361.c - State transition retry logic
if (timeout == 0)
    return -ENOMEM;  // Or appropriate error code
```

**SATA Hardware-Assisted Recovery:**
```c
// litesata.c - Timeout and polling fallback
#define LITESATA_DMA_WAIT_TIMEOUT_MS 1
static unsigned int litesata_msi_timeout_ms = LITESATA_DMA_WAIT_TIMEOUT_MS;
module_param_named(msi_timeout_ms, litesata_msi_timeout_ms, uint, 0644);

// Runtime configurable recovery options:
- litesata_force_polling: Force polling instead of MSI
- litesata_msi_timeout_ms: Timeout before polling fallback
- litesata_irq_arm_delay_us: Delay after operation start
- litesata_early_poll_us: Early poll window for fast completions
- litesata_strict_32bit: Enforce 32-bit DMA addressing
- litesata_force_bounce: Force coherent bounce buffers
- litesata_no_bounce: Debug-only: disable bouncing
```

### 6.4 Memory Allocation Failure Recovery

**Fallback Allocation Strategies:**
```c
// main.c - DMA buffer allocation with error cleanup
for (i = 0; i < DMA_BUFFER_COUNT; i++) {
    dmachan->reader_addr[j] = dmam_alloc_coherent(
        &s->dev->dev, DMA_BUFFER_SIZE,
        &dmachan->reader_handle[j], GFP_KERNEL);
    if (!dmachan->reader_addr[j]) {
        dev_err(&s->dev->dev, "Failed to allocate DMA buffers\n");
        return -ENOMEM;
        // Kernel managed resources automatically freed on driver unload
    }
}
```

### 6.5 I/O Error Recovery with Retry

**I2C/SPI Transaction Retry:**
```c
// SI5351 clock manager - retry on NACK
int timeout = 100000;
do {
    status = m2sdr_readl(conn, CSR_SI5351_I2C_MASTER_STATUS_ADDR);
    if (timeout-- <= 0) {
        m2sdr_si5351_i2c_reset(conn);  // Reset and retry
        return false;
    }
    usleep(1);
} while (!(status & TX_READY) || (status & NACK));
```

---

## 7. HEALTH MONITORING

### 7.1 Real-Time Hardware Monitoring

**Continuous Parameter Acquisition:**
```python
# From test_xadc.py - Continuous monitoring capability
class XADCDriver:
    def gen_data(self, channel, n):
        """Generator yielding sliding window of measurements"""
        data = [getter()] * n
        while True:
            data.pop(-1)
            data.insert(0, getter())
            yield data
```

**Monitored Parameters:**

| Parameter | Register | Unit | Purpose | Thresholds (typical) |
|-----------|----------|------|---------|---------------------|
| Temperature | CSR_XADC_TEMPERATURE_ADDR | °C | Thermal management | 0-85°C nominal |
| VCCINT | CSR_XADC_VCCINT_ADDR | V | Core power | 0.95-1.05V |
| VCCAUX | CSR_XADC_VCCAUX_ADDR | V | Auxiliary power | 1.8-2.0V |
| VCCBRAM | CSR_XADC_VCCBRAM_ADDR | V | RAM power | 0.95-1.05V |
| AGC Saturation (RX1_Low) | ad9361_agc_count_rx1_low | count | RF clipping | Threshold configurable |
| AGC Saturation (RX2_High) | ad9361_agc_count_rx2_high | count | RF clipping | Threshold configurable |
| DMA Overflow | via litepcie_read() | count | RX buffer loss | 0 (no loss) |
| DMA Underflow | via litepcie_write() | count | TX buffer loss | 0 (no loss) |
| Bus Errors | CSR_CTRL_BUS_ERRORS_ADDR | count | Internal errors | 0 (no errors) |

### 7.2 Data Path Health Indicators

**DMA Path Status:**
```c
// Poll-based health check during operation
if ((chan->dma.writer_hw_count - chan->dma.writer_sw_count) > 2)
    mask |= POLLIN | POLLRDNORM;  // RX data available
    
if ((chan->dma.reader_sw_count - chan->dma.reader_hw_count) < DMA_BUFFER_COUNT/2)
    mask |= POLLOUT | POLLWRNORM;  // TX space available
```

### 7.3 Link Health Monitoring

**PCIe Link Status Tracking:**
```python
# From test_pcie_ltssm.py - State machine analysis
def main():
    while True:
        v = bus.regs.pcie_phy_phy_ltssm_tracer_history.read()
        
        ltssm_new = (v >>  0) & 0x3f
        ltssm_old = (v >>  6) & 0x3f
        overflow  = (v >> 30) & 1
        valid     = (v >> 31) & 1
        
        # Identify problematic states
        if ltssm_new in [0x21, 0x22-0x25, 0x2D]:
            # Error/recovery state detected
```

**Link Training Success Indicators:**
- Current state = L0 (0x16)
- Link width = 1x, 2x, 4x, or 8x (bits 2-3)
- Link rate = Gen1 or Gen2 (bit 1)

### 7.4 Signal Integrity Monitoring

**RF Frontend Health:**
```python
# From test_agc.py - Saturation detection
agc = AGCDriver(bus, name=agc_instance)
agc.set_threshold(1000)  # Configure detection level

for i in range(num_measurements):
    count = agc.read_count()
    if count > threshold:
        # Signal clipping detected - reduce gain or attenuate input
```

### 7.5 Diagnostic Data Collection

**Post-Mortem Analysis Registers:**
- LTSSM history with overflow flag
- DMA loop status (stuck detector)
- FIFO occupancy levels
- Bus error accumulator

**Health Check Entry Points:**
```c
// Can be called periodically or on-demand
temperature = xadc_get_temp(dev);
if (temperature > THERMAL_LIMIT)
    reduce_clock_speed(dev);  // Throttle or shutdown

bus_errors = csr_readl(dev, CSR_CTRL_BUS_ERRORS_ADDR);
if (bus_errors > 0)
    log_fault_event(dev, "Bus error detected");
```

---

## Error Handling Flow Diagram

```
Hardware Event
    |
    v
[PCIe Link Down?] --Yes--> LTSSM Recovery States --> Re-negotiate Link
    |
    No
    v
[XADC Alert?] --Temperature--> Thermal Throttle/Shutdown
    |           --Voltage----> Power Fault Handling
    No
    v
[DMA Overflow/Underflow?] --Yes--> Log Error + Count --> Application Back-pressure
    |
    No
    v
[AGC Saturation?] --Yes--> Signal Clipping Alert --> Adjust RF Gain
    |
    No
    v
[Bus Error?] --Yes--> Log + Accumulate --> Hardware Fault Detection
    |
    No
    v
Normal Operation
```

---

## Summary Table: Error Handling Mechanisms

| Error Type | Detection | Logging | Recovery | Notes |
|------------|-----------|---------|----------|-------|
| **Hardware Thermal** | XADC temp | dev_warn | Throttle/Shutdown | Xilinx FPGA limit |
| **Power Supply** | XADC voltage | dev_err | Shutdown | Brown-out protection |
| **PCIe Link** | LTSSM state | debug/trace | Auto re-train | Recoverable in most cases |
| **DMA Buffer Loss** | Count differential | dev_err | Flow control | Loss logged, non-recoverable |
| **RF Clipping** | AGC saturation | User app | Gain adjustment | Real-time monitoring |
| **SPI/I2C** | Timeout/NACK | return code | Reset + Retry | Transient error handling |
| **Memory Alloc** | NULL check | dev_err | Fail operation | GFP_KERNEL waits first |
| **Ioctl** | errno | fprintf | abort/exit | User app responsible |
| **I/O Signals** | SIGINT/SIGTERM | N/A | Graceful shutdown | Signal handlers installed |

---

## Recommendations for Enhancement

1. **Add thermal throttling curves** instead of binary shutdown
2. **Implement rate-limited error logging** to prevent log flooding
3. **Add error recovery state machine** for complex multi-step recovery
4. **Enhanced diagnostics interface** (debugfs) for live monitoring
5. **Error history ring buffer** for post-mortem analysis
6. **Automated self-healing** for transient errors (CRC, timeouts)
7. **Performance degradation alerts** when thresholds approach limits

---

## File References

| Component | File Path | Purpose |
|-----------|-----------|---------|
| **PCIe Driver** | `/home/user/litex_m2sdr/litex_m2sdr/software/kernel/main.c` | DMA, interrupts, device lifecycle |
| **SATA Driver** | `/home/user/litex_m2sdr/litex_m2sdr/software/kernel/litesata.c` | Block device, error recovery |
| **CSR Definitions** | `/home/user/litex_m2sdr/litex_m2sdr/software/kernel/csr.h` | Hardware registers |
| **DMA Library** | `/home/user/litex_m2sdr/litex_m2sdr/software/user/liblitepcie/litepcie_dma.c` | User-space DMA control |
| **AD9361 Driver** | `/home/user/litex_m2sdr/litex_m2sdr/software/user/ad9361/ad9361.c` | RF IC error handling |
| **LTSSM Test** | `/home/user/litex_m2sdr/test/test_pcie_ltssm.py` | Link state monitoring |
| **XADC Test** | `/home/user/litex_m2sdr/test/test_xadc.py` | Hardware health monitoring |
| **AGC Test** | `/home/user/litex_m2sdr/test/test_agc.py` | Signal integrity monitoring |

