# LiteX-M2SDR PCIe Subsystem Analysis

## Executive Summary

The LiteX-M2SDR integrates a comprehensive PCIe subsystem supporting:
- **Interface Generations**: PCIe Gen1 (2.5 GT/s) and Gen2 (5.0 GT/s)
- **Lane Configurations**: x1, x2, x4 (variant/design dependent)
- **Device Class**: Wireless Controller (Class 0D, Sub 10) - RF Controller
- **DMA Architecture**: Single-channel with buffering and zero-copy support
- **Data Width**: 64-bit at SoC level (PHY supports 128-bit for x4)
- **Address Space**: 64-bit addressing with 1 MB BAR0

---

## 1. PCIe Endpoint Configuration

### 1.1 Physical Layer (PHY)

**Hardware Implementation**: Xilinx 7-Series S7PCIEPHY (Scarab)
- **Device**: XC7A200T (Artix-7)
- **Reference Clock**: 100 MHz differential (M2 connector)
- **External QPLL**: Shared with Ethernet/SATA via SharedQPLL infrastructure
- **Clock Domain**: sys (125 MHz system clock)

**PHY Pin Mapping** (M2 Connector):
```
PCIe x1 (M2 Variant):
  TX: D7, C7 (PCIe_TX0_P/N)
  RX: D9, C9 (PCIe_RX0_P/N)
  REF_CLK: F6, E6 (PCIe_REF_CLK_P/N)
  PERST: A15 (PCIe_PERST)

PCIe x2 (M2 Variant):
  TX0: D7, C7 (PCIe_TX0_P/N) | TX1: D5, C5 (PCIe_TX1_P/N)
  RX0: D9, C9 (PCIe_RX0_P/N) | RX1: D11, C11 (PCIe_RX1_P/N)

PCIe x4 (M2 Variant):
  TX0-3: D7, D5, B6, B4 | RX0-3: D9, D11, B10, B8

PCIe x1 (Baseboard Variant):
  TX: D7, C7 (PCIe_TX3_P/N)
  RX: B8, A8 (PCIe_RX3_P/N)
  [Uses different lane assignment due to Acorn Baseboard Mini constraints]
```

### 1.2 Device Class and Vendor Configuration

**Device Identification**:
```
Class Code: 0D (Wireless Controller)
Sub-Class: 10 (RF Controller)
Vendor/Device IDs: Configured via LitePCIe framework
```

**BAR Configuration**:
```
BAR0: 
  - Scale: Megabytes
  - Size: 1 MB (0x10_0000 bytes)
  - Purpose: Control/Status registers + DMA descriptor rings
```

### 1.3 Link Speed Configuration

| Parameter | Gen1 | Gen2 |
|-----------|------|------|
| Speed | 2.5 GT/s | 5.0 GT/s |
| Lane Rate | 250 MB/s (x1) | 500 MB/s (x1) |
| Config Value | 4'h1 | 4'h2 |
| Target Link Speed | 4'h1 | 4'h2 |

**Default Configuration**: Gen2 (5.0 GT/s)

### 1.4 Variant-Specific Constraints

**M2 Variant**:
- Supports x1, x2, x4 lane configurations
- Native placement flexibility for GTP channels

**Baseboard Variant**:
- x1 only (constraint: `assert pcie_lanes == 1`)
- Fixed GTP channel placement (GTPE2_CHANNEL_X0Y4)
- Pre-placement command:
  ```tcl
  reset_property LOC [get_cells -hierarchical -filter {NAME=~pcie_s7/*gtp_channel.gtpe2_channel_i}]
  set_property LOC GTPE2_CHANNEL_X0Y4 [get_cells -hierarchical -filter {NAME=~pcie_s7/*gtp_channel.gtpe2_channel_i}]
  ```

---

## 2. Link Training and Initialization (LTSSM)

### 2.1 LTSSM State Machine

The PCIe Link Training and Status State Machine (LTSSM) implements the full PCIe protocol state transitions. The M2SDR includes comprehensive LTSSM tracing capability.

**State Categories**:

**Detect Phase** (0x00-0x03):
```
- Detect Quiet: Initial state, wait for stable electrical signals
- Detect Active: Transmit TS1/TS2 ordered sets for lane detection
```

**Polling Phase** (0x04-0x0A):
```
- Polling Active: Transmit ordered sets, wait for receiver response
- Polling Configuration: Establish link speed/width
- Polling Compliance: Compliance pattern transmission (pre/post EIOS timeout)
```

**Configuration Phase** (0x0B-0x15):
```
- Configuration Linkwidth (0x0B-0x0E): Determine active lanes
- Configuration Lanenum (0x0F-0x10): Establish lane ordering
- Configuration Complete: Set for achieved width (x1/x2/x4/x8)
- Configuration Idle: Wait for stable link
```

**L0 States** (0x16-0x25):
```
- L0: Active operation (fully trained)
- L1 Entry/Exit: Power-saving transitions
- L1 Idle: Low-power state
- Recovery: Speed/width renegotiation
- Hot Reset: Reset sequence
- Disabled: Disabled state
```

**Root Port States** (0x26-0x2C):
```
- Root Port Configuration: Host-side link configuration
```

**Special States** (0x2D-0x33):
```
- Timeout to Detect: Timeout-triggered recovery
- Loopback: Testing mode
- Loopback Master: Test pattern generation
```

### 2.2 LTSSM Tracer Hardware

**Function**: Real-time capture of LTSSM state transitions
**CSR Register**: `pcie_phy_phy_ltssm_tracer_history`
**Captured Data**:
```
Bits[5:0]   - New LTSSM state
Bits[11:6]  - Previous LTSSM state
Bit[30]     - Overflow flag (possible intermediate states missed)
Bit[31]     - Valid flag
```

**Runtime Access**: Via test/test_pcie_ltssm.py script
- Connects via RemoteClient (port 1234)
- Reads CSR register and decodes state names
- Useful for debugging link training failures

### 2.3 Initialization Sequence

**Reset Phase**:
1. PCIe PERST# assertion (external, active-low)
2. Platform resets PCIe PHY and core
3. Reference clock stabilization (100 MHz)

**Clocking Phase**:
1. QPLL lock acquisition
2. GTX/GTP transceiver clock recovery
3. Clock domain crossing synchronization

**Training Phase**:
1. Detect → Polling → Configuration sequence
2. LTSSM tracks transitions through 50+ possible states
3. Timeout mechanisms prevent hanging (if not Gen-Compliance testing)

**Stabilization**:
1. L0 state entry
2. Link width/speed confirmation in status register

---

## 3. BAR (Base Address Register) Layout

### 3.1 BAR0 Overview

**Configuration**:
```python
# From litex_m2sdr.py
bar0_size  = 0x10_0000  # 1 MB in bytes
Bar0_Scale = "Megabytes"
Bar0_Size  = 1
```

**Total Address Space**: 1 MB (0x00000000 - 0x000FFFFF)

### 3.2 BAR0 Memory Map

The BAR0 space is divided into regions for control registers and descriptor tables:

| Region | Address Range | Size | Purpose |
|--------|---------------|------|---------|
| CSR (Control/Status) | 0x00000000 - 0x0003FFFF | ~256 KB | PCIe PHY status, DMA control, MSI registers |
| DMA TX Descriptors | 0x00040000 - 0x0007FFFF | ~256 KB | TX descriptor ring (host→device) |
| DMA RX Descriptors | 0x00080000 - 0x000BFFFF | ~256 KB | RX descriptor ring (device→host) |
| Reserved/Future | 0x000C0000 - 0x000FFFFF | ~256 KB | Reserved for future expansion |

### 3.3 CSR Register Map (Address Map Index 11)

**PCIe Subsystem CSRs**:
```
pcie_phy (Index 10):
  - Link status register
  - LTSSM tracer history
  - Speed/width encoding
  - Interrupt status

pcie_msi (Index 11):
  - MSI message address
  - MSI message data
  - MSI mask/enable registers

pcie_dma0 (Index 12):
  - DMA reader enable/status
  - DMA writer enable/status
  - Reader/writer hardware counters
  - Reader/writer software counters
```

### 3.4 SATA Interrupt Mapping (with SATA Option)

When SATA is enabled, interrupt sources map to MSI vectors:
```python
pcie_msis = {
    "SATA_SECTOR2MEM": Signal(),  # SATA sector read completion
    "SATA_MEM2SECTOR": Signal(),  # SATA sector write completion
}
```

**Host-Side Mapping**: Via Wishbone slave bridge for SATA command/status access
```python
self.pcie_slave = LitePCIeWishboneSlave(
    address_width=32,
    data_width=32,
    addressing="byte"
)
# Maps host PCIe transactions to SATA internal Wishbone bus
```

---

## 4. DMA Engine Architecture

### 4.1 DMA Core Configuration

**Parameters**:
```python
self.add_pcie(
    phy=self.pcie_phy,
    address_width=64,          # Host address width
    ndmas=1,                   # Single DMA engine
    data_width=64,             # SoC data width (bus width)
    with_dma_buffering=True,
    dma_buffering_depth=8192,
    with_dma_loopback=True,
    with_dma_synchronizer=True,
    with_msi=True,
    with_ptm=with_pcie_ptm
)
```

### 4.2 DMA Channel Architecture

**Single Channel Design**:
- **DMA Reader**: Host→Device (upload)
- **DMA Writer**: Device→Host (download)
- **Data Width**: 64-bit at SoC interface
- **PHY Width**: 
  - x1: 64-bit (2 transfers per cycle)
  - x2: 64-bit (2 transfers per cycle)
  - x4: 128-bit (1 transfer per cycle)

### 4.3 DMA Buffering Mechanism

**FIFO Buffering**:
```
Depth: 8192 elements
Data Width: 64-bit
Purpose: Bridge speed/latency differences between:
  1. PCIe interface (packet bursts, variable latency)
  2. SoC interconnect (stream-based, deterministic latency)
```

**Buffering Benefits**:
- Absorb PCIe burst traffic
- Provide smooth streaming to/from RFIC
- Enable sustained high throughput
- Reduce pause-on-overflow events

### 4.4 Zero-Copy Support

**Kernel Driver (Linux)**: Memory-mapped DMA buffers
```c
// From litepcie_dma.c
mmap(..., PROT_READ | PROT_WRITE, MAP_SHARED, fd, offset)
// Allows userspace to directly access DMA descriptors and data buffers
```

**User-Space Library**: Dual-mode operation
```python
# Two operational modes:
1. Zero-copy: mmap kernel buffers to userspace
   - Eliminates memcpy() overhead
   - Direct ring buffer access
   
2. Buffered: Kernel allocates/copies on behalf of userspace
   - Higher CPU overhead but simpler application code
```

### 4.5 DMA Counter Management

**Hardware Counters**:
```
Reader Counter (DMA Reader):
  - Counts transfers sent from device to host
  - Used to manage TX descriptor ring

Writer Counter (DMA Writer):
  - Counts transfers received from host
  - Used to manage RX descriptor ring
```

**Software Counters** (kernel driver):
- Track which buffers have been consumed by userspace
- Enable ring buffer wrap-around management
- Allow flow control between driver and application

### 4.6 Synchronization and Clock Domains

**DMA Synchronizer**:
```python
self.pcie_dma0.synchronizer.pps.eq(self.pps_gen.pps_pulse)
self.pcie_dma0.synchronizer.synced  # Indicates PCIe clock domain sync status
```

**Purpose**: 
- Synchronize DMA operations with PPS (Pulse Per Second) for timestamping
- Track PCIe clock vs system clock relationship
- Enable deterministic latency measurements

**Usage in Data Path**:
```python
# TX header reset synchronized to DMA status
If(self.crossbar.mux.sel == 0,
    self.header.tx.reset.eq(~self.pcie_dma0.synchronizer.synced)
)
```

### 4.7 Loopback Mode

**Purpose**: Self-test capability
```c
void litepcie_dma_set_loopback(int fd, uint8_t loopback_enable)
// Enables internal loopback: DMA Reader output → DMA Writer input
```

**Use Cases**:
- Hardware verification
- Performance benchmarking
- Link stability testing without RF signals

---

## 5. MSI/MSI-X Interrupt Architecture

### 5.1 Interrupt Support

**Configuration**:
```python
with_msi=True,
msis=pcie_msis  # Dictionary of interrupt sources
```

**Implemented Interrupts** (when SATA enabled):
```python
pcie_msis = {
    "SATA_SECTOR2MEM": Signal(),    # Interrupt 0
    "SATA_MEM2SECTOR": Signal(),    # Interrupt 1
}
```

### 5.2 MSI Message Format

**Standard PCIe MSI**:
- Address: Host-assigned MSI address (typically high memory)
- Data: 16-bit message with vector information
- Delivery: Posted write transaction (no completion required)

**Hardware Mapping**:
```python
# Gateware connects SATA IRQ signals to MSI vectors
self.comb += [
    pcie_msis["SATA_SECTOR2MEM"].eq(self.sata_sector2mem.irq),
    pcie_msis["SATA_MEM2SECTOR"].eq(self.sata_mem2sector.irq),
]
```

### 5.3 Host Driver Support

**Linux Driver Integration**:
- MSI vectors configured during PCIe enumeration
- Kernel allocates host address/data
- Driver registered with standard Linux IRQ subsystem

**User-Space**: Interrupts accessible via:
- Poll-based event notification (litepcie_dma_process)
- File descriptor poll()/select()

### 5.4 Future Extensions

**MSI-X Support**: 
- Code structure allows future migration to MSI-X
- MSI-X would enable per-vector masking and multiple addresses
- Useful for future multi-channel DMA designs

---

## 6. Performance Optimization

### 6.1 Data Width Optimization

**PHY Data Width Scaling**:
```python
data_width = {
    1: 64,    # x1: 64-bit PHY interface
    2: 64,    # x2: 64-bit PHY interface (2 beats per cycle)
    4: 128    # x4: 128-bit PHY interface
}[pcie_lanes]
```

**Effective Throughput** (PCIe Gen2):
| Configuration | PHY Width | Cycles/Payload | GB/s |
|---------------|-----------|---|---|
| x1 | 64-bit | 2 | 0.5 |
| x2 | 64-bit | 1 | 1.0 |
| x4 | 128-bit | 0.5 | 2.0 |

### 6.2 Large FIFO Depth

**DMA Buffering Depth**: 8192 elements (65 KB @ 64-bit)
- Reduces underrun/overflow conditions
- Absorbs PCIe request/completion latencies
- Enables sustained streaming to/from RF IC

**Example**: RF IC (AD9361) producing 61.44 MS/s I/Q
- 64-bit words @ 125 MHz = 125 M words/s
- Headroom: 2x RF data rate
- 65 KB buffer ≈ 520 µs of data

### 6.3 Clock Domain Crossing Optimization

**Shared QPLL**:
```python
self.qpll = SharedQPLL(
    with_pcie=True,
    with_eth=True,      # PCIe and Ethernet share QPLL
    with_sata=True      # SATA uses separate PLL
)
self.pcie_phy.use_external_qpll(qpll_channel=self.qpll.get_channel("pcie"))
```

**Benefits**:
- Single QPLL powers multiple high-speed interfaces
- Reduces area and complexity
- Improves power efficiency
- Enables synchronized clock metrics

### 6.4 Timing Constraint Optimization

**PCIe Clock Domain Isolation**:
```python
false_paths = [
    ("{{*s7pciephy_clkout0}}", "{{*crg_*clkout0}}"),
    ("{{*s7pciephy_clkout1}}", "{{*crg_*clkout0}}"),
    ("{{*s7pciephy_clkout3}}", "{{*crg_*clkout0}}"),
    ("{{*s7pciephy_clkout0}}", "{{*s7pciephy_clkout1}}")
]
# Declared as false paths → no timing constraints between domains
# Safer than relaxed constraints for async CDC
```

**Purpose**: 
- PCIe reference clock (100 MHz) independent of system clock (125 MHz)
- GTX/GTP transceivers generate own recovered clocks
- Proper CDC synchronizers handle clock domain crossing

### 6.5 Zero-Copy DMA

**Mechanism**: Memory-mapped DMA buffers in user-space
```c
// Eliminates memcpy() between kernel and userspace
// Direct ring buffer manipulation by application
dma->buf_rd = mmap(NULL, DMA_BUFFER_TOTAL_SIZE, 
                   PROT_READ | PROT_WRITE, MAP_SHARED, fd, offset);
```

**Performance Benefit**:
- Reduces CPU utilization for DMA operations
- Enables real-time streaming without context switches
- Critical for high-rate RF data (> 100 MB/s)

### 6.6 DMA Loopback for Benchmarking

**Built-in Performance Test**:
```c
void litepcie_dma_set_loopback(int fd, uint8_t loopback_enable)
// Internal loop: Writer output → Reader input
// Measures max sustainable DMA throughput
```

---

## 7. Error Handling and Recovery

### 7.1 PCIe Link Recovery

**Automatic Recovery Mechanisms**:

**Speed Renegotiation** (Recovery Speed states 0x1E-0x1F):
- Host can request lower speed if errors detected
- Device retrains at negotiated speed
- LTSSM returns to L0

**Width Renegotiation**:
- Disabled lane recovery for x4→x2→x1
- LTSSM forces retrain cycle
- Timeout prevents infinite retry loops

**Hot Reset** (LTSSM state 0x21):
- Full reset sequence without power cycling
- PERST# assertion → deassertion
- Returns to L0 with fresh training

### 7.2 DMA Error Conditions

**Synchronization Loss**:
```python
# Signal indicates when DMA loses sync with PCIe clock domain
self.pcie_dma0.synchronizer.synced  # Boolean status
```

**Application Response**:
- Monitor synchronizer status in DMA thread
- Pause DMA operations if synced=0
- Allow system to recover

**Header Reset Mechanism**:
```python
# When DMA loses sync, reset TX/RX headers to known state
If(self.crossbar.demux.sel == 0,
    self.header.rx.reset.eq(~self.pcie_dma0.synchronizer.synced)
)
```

### 7.3 Host-Side Error Handling

**Kernel Driver**: Standard PCIe error reporting
- AER (Advanced Error Reporting) support
- Correctable/fatal error detection
- Automatic retry and recovery

**User-Space**: Poll-based monitoring
```c
poll(&dma->fds, 1, timeout_ms)
// Returns 0 on timeout (potential stall)
// Negative error if device removed
```

### 7.4 SATA/PCIe Bridge (When Enabled)

**Wishbone Slave Bridge**:
```python
self.pcie_slave = LitePCIeWishboneSlave(
    address_width=32,
    data_width=32,
    addressing="byte"
)
```

**Error Handling**:
- Timeout on unresponsive SATA slaves
- Wishbone protocol ACK/RTY handling
- SATA errors propagated as PCIe unsupported requests

### 7.5 Recovery Testing

**LTSSM Tracer for Diagnosis**:
```bash
python3 test/test_pcie_ltssm.py --csr-csv test/csr.csv
# Displays all LTSSM transitions
# Identifies where link training fails
# Detects unexpected state transitions
```

**Loopback Test**:
```c
// Enable loopback, run DMA, measure error rate
// Validates physical layer integrity
// Determines max stable frequency/voltage
```

---

## 8. Integration with SoC Architecture

### 8.1 PCIe-to-Wishbone Bridge

**Purpose**: Enable host access to SoC resources via PCIe
```python
# When SATA present: Create DMA bus connected to PCIe
self.dma_bus = SoCBusHandler(
    standard="wishbone",
    data_width=32,
    address_width=32,
    bursting=False
)

self.pcie_slave = LitePCIeWishboneSlave(
    self.pcie_endpoint,
    address_width=32,
    data_width=32,
    addressing="byte"
)
```

**Address Map**:
```
PCIe Host View: 0x00000000 - 0x1_0000_0000 (256 GB)
SATA Slave Maps To: 0x00000000 - 0x1_0000_0000
Wishbone SATA Ops: Control/status/error handling
```

### 8.2 DMA-to-RF IC Data Path

**Streaming Architecture**:
```
PCIe DMA → Crossbar (3-input mux) → TX Header → AD9361 RF IC
           ↓
         Ethernet
           ↓
        SATA (future)

AD9361 RF IC → RX Header → Crossbar (3-output demux) → PCIe DMA
                                  ↓
                             Ethernet
                                  ↓
                              SATA (future)
```

**Crossbar Function**:
```python
self.crossbar = stream.Crossbar(layout=dma_layout(64), n=3, with_csr=True)
# Multiplexes 3 sources (PCIe/Eth/SATA) to single RF IC TX path
# Demultiplexes RF IC RX to 3 destinations (PCIe/Eth/SATA)
```

### 8.3 Timing Metadata Sync

**PPS Integration**:
```python
# Synchronize DMA operations with 1 PPS pulse
self.comb += self.pcie_dma0.synchronizer.pps.eq(self.pps_gen.pps_pulse)
```

**Timestamps in Data**:
```python
# TX/RX headers carry timestamps for latency measurement
self.header.rx.timestamp.eq(self.time_gen.time)
```

---

## 9. Debug and Analysis Capabilities

### 9.1 LiteScopeAnalyzer Integration

**PCIe Probe Options**:

**PCIe PHY Probe** (--with-pcie-probe):
```python
analyzer_signals = [
    self.pcie_phy.pcie_rst_n,           # Reset status
    self.pcie_phy.pcie_refclk,          # Reference clock
    self.pcie_phy._link_status.fields.rate,  # Current speed
    self.pcie_phy._link_status.fields.width, # Current width
    self.pcie_phy._link_status.fields.ltssm  # LTSSM state
]
# 4096 sample capture depth at sys clock rate
```

**DMA Probe** (--with-pcie-dma-probe):
```python
analyzer_signals = [
    self.pps_gen.pps,                    # PPS pulse
    self.pcie_dma0.sink,                 # RX stream
    self.pcie_dma0.source,               # TX stream
    self.pcie_dma0.synchronizer.synced,  # Sync status
    self.header.rx.reset,
    self.header.tx.reset
]
# 1024 sample capture depth (DMA streams)
```

**Runtime Access**: Via Ethernet/JTAG to host

### 9.2 LTSSM Tracer Tool

**Script**: test/test_pcie_ltssm.py
```bash
python3 test/test_pcie_ltssm.py --csr-csv test/csr.csv --port 1234
```

**Output Example**:
```
[0x00] Detect Quiet                   -> [0x02] Detect Active
[0x02] Detect Active                  -> [0x04] Polling Active
[0x04] Polling Active                 -> [0x05] Polling Configuration
[0x05] Polling Configuration          -> [0x0F] Configuration Lanenum Wait
[0x0F] Configuration Lanenum Wait     -> [0x11] Configuration Complete x1
[0x11] Configuration Complete x1      -> [0x15] Configuration Idle
[0x15] Configuration Idle             -> [0x16] L0
```

### 9.3 CSR Monitoring

**Key Registers**:
```
pcie_phy_phy_ltssm_tracer_history
  └─ Real-time state transitions with overflow detection

pcie_dma0_writer_enable/status
  └─ DMA reader (→host) control and status

pcie_dma0_reader_enable/status
  └─ DMA writer (←host) control and status
```

---

## 10. Configuration Variants and Performance Profiles

### 10.1 Build Configurations

**Release Configurations** (release.py):

| Configuration | Variant | Lanes | Ethernet | Throughput |
|--|--|--|--|--|
| litex_m2sdr_baseboard_pcie_x1_eth | Baseboard | x1 | Yes | 0.5 GB/s |
| litex_m2sdr_m2_pcie_x1 | M2 | x1 | No | 0.5 GB/s |
| litex_m2sdr_m2_pcie_x2 | M2 | x2 | No | 1.0 GB/s |

**Future Possibility**: M2 with PCIe x4 and Gen2 → 2.0 GB/s

### 10.2 System Clock and PCIe Clock Independence

**System Clock**: 125 MHz (configured via PLL)
**PCIe Reference**: 100 MHz (external, fixed)
**Relationship**: Asynchronous via proper CDC

**Implication**: Both clocks can operate independently without constraints

---

## 11. Known Limitations and Future Work

### 11.1 Current Limitations

1. **Single DMA Channel**: No support for concurrent independent transfers
2. **PCIe Gen2 x1 Maximum** (Baseboard): Hardware constraint
3. **No MSI-X**: Only basic MSI interrupts
4. **PTM Only x1/Gen2**: Precision Time Measurement limited
5. **No AER**: Advanced Error Reporting not fully integrated

### 11.2 Future Enhancements

**Documented TODOs**:
- [ ] Test phc2sys host↔board time regulation (with PTM)
- [ ] SATA DMAssistance (planned, marked as TODO)
- [ ] Hardcoded path fixes (litex_wr_nic integration)
- [ ] 10MHz external clock support

**Potential Improvements**:
- [ ] Multi-channel DMA for concurrent streams
- [ ] Full MSI-X support
- [ ] Wider address space support (> 64-bit)
- [ ] Performance optimization for > 2 GB/s throughput

---

## 12. Software Integration Points

### 12.1 Kernel Driver (Linux)

**Location**: litex_m2sdr/software/kernel/
**Interface**: Standard PCIe driver exposed as /dev/litepcie*
**IOCTLs**:
```c
LITEPCIE_IOCTL_DMA              - Enable/disable loopback
LITEPCIE_IOCTL_DMA_WRITER       - Control host→device DMA
LITEPCIE_IOCTL_DMA_READER       - Control device→host DMA
LITEPCIE_IOCTL_MMAP_DMA_INFO    - Get mmap buffer info
LITEPCIE_IOCTL_LOCK             - Request/release DMA channels
LITEPCIE_IOCTL_MMAP_DMA_*_UPDATE- Update software counters
```

### 12.2 User-Space Library (liblitepcie)

**Files**:
- litepcie_dma.h/c - DMA control functions
- litepcie_helpers.h/c - Register read/write + utility
- liblitepcie.h - Main library header

**Key Functions**:
```c
litepcie_dma_init()      - Initialize DMA controller
litepcie_dma_cleanup()   - Cleanup and close
litepcie_dma_process()   - Poll and update buffer status
litepcie_dma_next_read_buffer()  - Get next RX buffer
litepcie_dma_next_write_buffer() - Get next TX buffer
```

### 12.3 Automatic Code Generation

**Script**: generate_litepcie_software()
- Generates CSR headers from SoC design
- Creates mem.h with memory regions
- Enables runtime access to all registers

---

## Conclusion

The LiteX-M2SDR PCIe subsystem is a well-architected integration providing:
- **Flexible Lane/Speed Configuration**: Supports multiple variants and performance levels
- **Efficient DMA with Buffering**: Large FIFO and zero-copy support for high throughput
- **Comprehensive Monitoring**: LTSSM tracer and analyzer probes for debugging
- **Clean Software Integration**: Kernel driver + user-space library for application access
- **RF Controller Class**: Proper identification for specialized PCIe devices

The implementation balances feature richness with resource constraints of the Artix-7 platform, providing an excellent foundation for PCIe-based RF applications like the M2SDR software radio.
