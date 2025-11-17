# Error Handling Quick Reference

## 1. Hardware Error Detection

### XADC Monitoring (Xilinx System Monitor)
```
CSR_XADC_TEMPERATURE_ADDR (0x2000)  -> Temperature (0-85°C)
CSR_XADC_VCCINT_ADDR      (0x2004)  -> Core Power (0.95-1.05V)
CSR_XADC_VCCAUX_ADDR      (0x2008)  -> Aux Power (1.8-2.0V)
CSR_XADC_VCCBRAM_ADDR     (0x200c)  -> RAM Power (0.95-1.05V)
CSR_CTRL_BUS_ERRORS_ADDR  (0x0008)  -> Bus Error Counter
```

### AGC Saturation Detection
- RX1 Low/High gain stages
- RX2 Low/High gain stages
- Detects RF signal clipping
- Configurable saturation threshold

---

## 2. Link Error Detection

### PCIe LTSSM State Machine
**Critical States:**
- `0x16`: L0 (Normal operation - data transfer)
- `0x1C-0x20`: Recovery states (correctable errors)
- `0x21`: Hot Reset (link retraining)
- `0x2D`: Timeout To Detect (critical failure)

**Monitoring Register:**
`CSR_PCIE_PHY_PHY_LINK_STATUS_ADDR` (0x5000)
- Bits 0-5: LTSSM state
- Bits 2-3: Link width (1x/2x/4x/8x)
- Bit 1: Link rate (Gen1/Gen2)

**LTSSM Tracer:** Captures state transitions with overflow detection

### AD9361 Errors
- SPI/I2C NACK detection
- Calibration timeouts (20,000 retries max)
- ENSM state machine validation (10 retries)

---

## 3. Data Overflow/Underflow Detection

### DMA Buffer Monitoring
```c
// Read Path Detection
overflow_count = HW_count - SW_count > (DMA_BUFFER_COUNT/2)
// Logged: "Reading too late, %d buffers lost"

// Write Path Detection  
underflow_count = SW_count - HW_count < 0
// Logged: "Writing too late, %d buffers lost"
```

### Counter Wrapping
- Hardware: 16-bit @ (DMA_BUFFER_COUNT-1)
- Detection: `hw_count_last > hw_count`
- Extension: Add `(1 << (ilog2(DMA_BUFFER_COUNT) + 16))`

### DMA FIFO Status
- `CSR_PCIE_DMA*_BUFFERING_READER_FIFO_STATUS`
- `CSR_PCIE_DMA*_BUFFERING_WRITER_FIFO_STATUS`
- `CSR_PCIE_DMA*_LOOP_STATUS` (stall detection)

---

## 4. Software Error Handling

### Error Code Convention (Linux errno)
```
 0         : Success
>0         : Status/byte count
-ENOMEM    : Out of memory
-EFAULT    : Bad user space address
-EAGAIN    : Non-blocking would block
-EINVAL    : Invalid argument
-ENODEV    : Device not found
-EIO       : Hardware I/O error
-ETIMEDOUT : Operation timeout
```

### Logging Levels (204 statements)
```c
dev_err()   // Critical failures
dev_warn()  // Recoverable issues
dev_info()  // Significant events
dev_dbg()   // Debug details (conditional)
```

### Timeout Patterns
- SI5351 I2C: 100,000 retries + usleep(1)
- SPI Flash: 100,000 us timeout
- AD9361 ENSM: 10 retries
- RFDC Cal: 20,000 retries
- DMA Wait: Interruptible wait_event

---

## 5. Logging & Diagnostics

### Kernel Logging
- Driver: `/home/user/litex_m2sdr/litex_m2sdr/software/kernel/main.c`
- Output: `dmesg` or `/var/log/kern.log`
- Debug flags: `DEBUG_CSR, DEBUG_MSI, DEBUG_POLL, DEBUG_READ, DEBUG_WRITE`

### User Space Logging
- Output: stderr via `fprintf()`
- Context: `strerror(errno)` from system calls
- Helper: `_check_ioctl()` for ioctl errors

### Diagnostic Tools
```bash
test_pcie_ltssm.py  -> LTSSM state tracing
test_xadc.py        -> XADC health monitoring
test_agc.py         -> AGC saturation counting
```

---

## 6. Recovery Procedures

### DMA Recovery
```c
// Stop sequence:
1. Disable loop programming
2. Flush table
3. Wait 1ms
4. Disable DMA
5. Clear counters (reader/writer hw/sw counts)

// Restart:
1. Reprogram descriptors
2. Enable DMA
3. Start synchronizer
```

### PCIe Link Recovery
- LTSSM auto-negotiates link parameters
- Falls back to lower speed/width if needed
- Hot Reset (0x21) for full retraining
- Recoverable in most cases

### I/O Retry Pattern
```c
// SI5351 Reset + Retry
timeout = 100000;
do {
    status = read_status();
    if (timeout-- <= 0) {
        i2c_reset();
        return false;
    }
    usleep(1);
} while (!(status & TX_READY));

if (status & NACK)
    return false;
```

### Memory Allocation
- Uses `dmam_alloc_coherent()` (kernel managed)
- Automatic cleanup on driver unload
- GFP_KERNEL waits if necessary
- Returns -ENOMEM on failure

---

## 7. Health Monitoring

### Real-Time Parameters
| Parameter | Register | Unit | Normal Range |
|-----------|----------|------|--------------|
| Temp | XADC_TEMP | °C | 0-85 |
| VCCINT | XADC_VCCINT | V | 0.95-1.05 |
| VCCAUX | XADC_VCCAUX | V | 1.8-2.0 |
| VCCBRAM | XADC_VCCBRAM | V | 0.95-1.05 |
| Bus Errors | CTRL_BUS_ERRORS | count | 0 |
| DMA RX Loss | litepcie_read() | count | 0 |
| DMA TX Loss | litepcie_write() | count | 0 |
| AGC Saturation | ad9361_agc_count | count | < threshold |

### Health Check Entry Points
```python
# Continuous monitoring (gen_data)
for reading in xadc.gen_data('temp', n=10):
    if reading[0] > THERMAL_LIMIT:
        # Throttle/shutdown

# Saturation detection
agc.set_threshold(1000)
for count in read_agc():
    if count > 0:
        # Signal clipping detected
```

### Poll-Based Status
```c
// DMA Available flags
POLLIN  | POLLRDNORM  -> RX data ready (hw_count - sw_count > 2)
POLLOUT | POLLWRNORM  -> TX space free (sw_count - hw_count < BUFFER_COUNT/2)
```

---

## Signal Handling

**Graceful Shutdown Pattern:**
```c
sig_atomic_t keep_running = 1;

void intHandler(int dummy) {
    keep_running = 0;  // SIGINT/SIGTERM
}

// Main loop cleanup
for (;;) {
    if (!keep_running)
        break;
}
```

---

## Key Files

| File | Purpose |
|------|---------|
| main.c | PCIe driver, DMA, interrupts (1800+ lines) |
| litesata.c | SATA driver, recovery modes |
| csr.h | Hardware register definitions |
| litepcie_dma.c | User-space DMA library |
| ad9361.c | RF IC driver (460+ error patterns) |
| m2sdr_si5351_i2c.c | Clock manager with retries |
| test_pcie_ltssm.py | Link state tracing |
| test_xadc.py | Health monitoring |
| test_agc.py | Signal integrity |

---

## Error Handling Flow

```
Hardware Event
    |
    +---> LTSSM Error? ---> Auto Recovery (Re-negotiate)
    |
    +---> XADC Alert? ---> Thermal: Throttle
    |                  ---> Voltage: Shutdown
    |
    +---> DMA Overflow? ---> Log Count + Back-pressure
    |
    +---> AGC Saturation? ---> RF Gain Adjustment
    |
    +---> Bus Error? ---> Accumulate + Alert
    |
    v
 Normal Operation
```

---

## Testing & Validation

**Build Configuration:**
```bash
# With debug logging
gcc -DDEBUG_CSR -DDEBUG_MSI ... main.c

# With recovery modes (SATA)
insmod litesata.ko force_polling=1 msi_timeout_ms=5
```

**Monitoring Commands:**
```bash
# Monitor error logs
watch -n 1 'dmesg | tail -20'

# Check LTSSM transitions
python test_pcie_ltssm.py --port 1234

# Monitor hardware health
python test_xadc.py --port 1234

# Check saturation events
python test_agc.py --threshold 500 --num 100
```

---

## Performance Impact

- **DMA Overhead:** Minimal (interrupt-driven, not polled)
- **Logging Cost:** ~5-10% with dev_dbg disabled
- **XADC Reads:** Non-blocking, 16-bit ADC conversions
- **PCIe Link:** Recovers automatically in background
- **I/O Timeouts:** Configurable per operation (1-20k retries)

