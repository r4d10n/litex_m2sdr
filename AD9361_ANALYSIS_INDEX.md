# AD9361 RF Transceiver - Integration Analysis Index
## LiteX-M2SDR Gateware Complete Documentation

**Analysis Date:** November 17, 2025  
**Repository:** `/home/user/litex_m2sdr/`  
**Target Device:** AD9361 Dual Port Full Duplex LVDS RF Frontend  
**FPGA:** Xilinx 7-Series  
**License:** BSD-2-Clause

---

## Documentation Files

### 1. AD9361_COMPREHENSIVE_ANALYSIS.md (1461 lines, 86 KB)
**Complete technical reference for the AD9361 integration architecture**

#### Contents:
1. **AD9361 RF Transceiver Integration Architecture**
   - System overview (2R2T & 1R1T modes)
   - Clock architecture (sys_clk & rfic_clk)
   - System clock relationships

2. **Core Module Responsibilities (core.py)**
   - AD9361RFIC class overview
   - Control and status register map
   - Component instantiation details
   - Optional features (PRBS, AGC)

3. **PHY Interface Implementation (phy.py)**
   - AD9361PHY class overview
   - RX data path architecture (LVDS, IDDR, DDR deserialization)
   - TX data path architecture (ODDR, DDR serialization)
   - Stream endpoints and data flow

4. **SPI Control Interface (spi.py)**
   - AD9361SPIMaster class
   - SPI protocol specifications (CPOL=0, CPHA=1)
   - CSR register map
   - FSM state machine
   - MOSI/MISO data flow
   - Timing characteristics

5. **AGC Implementation (agc.py)**
   - AGCSaturationCount class
   - Saturation counter architecture
   - CSR control interface
   - Functional behavior
   - Integration in core.py (4-counter strategy)

6. **PRBS Testing (prbs.py)**
   - AD9361PRBSGenerator (16-bit LFSR)
   - AD9361PRBSChecker (synchronization)
   - PRBS integration in core.py
   - Testing workflow
   - Synchronization timing

7. **Bit Mode Handling (bitmode.py)**
   - Sample format modes (12-bit vs 8-bit)
   - AD9361TXBitMode converter (64→32-bit)
   - AD9361RXBitMode converter (32→64-bit)
   - Sign extension helper
   - Data width conversion flow

8. **Data Flow and Timing**
   - Complete TX data path timing (28-33 ns latency)
   - Complete RX data path timing (51-54 ns latency)
   - Clock domain crossing (CDC) mechanism
   - Timing characteristics for all domains
   - Data format examples (12-bit & 8-bit modes)
   - PHY timing detailed analysis
   - PRBS test sequence timing

9. **System Integration Summary**
   - Module dependencies
   - Control/status register summary
   - Clock domains overview
   - Data stream interfaces

---

### 2. AD9361_DATA_FLOW_DIAGRAMS.md (820 lines, 64 KB)
**Visual system architecture and signal timing diagrams**

#### Contents:
1. **Complete System Block Diagram**
   - High-level system architecture
   - All subsystems and interconnections
   - Signal flow paths

2. **TX Data Flow - Detailed Timing**
   - Clock-by-clock TX path analysis
   - TX FRAME patterns (1R1T and 2R2T)
   - TX_CLK DDR output timing
   - Total pipeline latency breakdown

3. **RX Data Flow - Detailed Timing**
   - RX sample assembly sequence
   - CDC synchronization timing
   - RX pipeline @ sys_clk
   - Total RX latency breakdown

4. **Clock Domain Crossing Details**
   - CDC architecture (dual-flop synchronizers)
   - Metastability analysis
   - Timing constraints and settling time

5. **SPI Timing Diagram**
   - CPOL=0, CPHA=1 protocol timing
   - Bit timing with clk_divider=8
   - MOSI/MISO setup and sampling
   - 24-bit transfer timing

6. **PHY RX Assembly Timing**
   - Detailed RX data assembly state machine
   - 1R1T and 2R2T mode examples
   - Two's complement sample handling
   - Sample assembly detail

7. **System Frequency Relationships**
   - Clock frequency matrix
   - Frequency ratios and tolerances
   - Data path sample rates
   - Bandwidth utilization (12-bit vs 8-bit)

8. **PRBS Test Sequence Timing**
   - Complete testing timeline
   - Lock acquisition timing
   - Pattern properties (PRBS-15 variant)
   - Lock time calculation

9. **Complete End-to-End Data Flow**
   - Full system integration diagram
   - Signal paths from DMA to RF
   - CSR control hierarchy
   - Hardware abstraction layers

---

## Source Files Analyzed

```
/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/
├── __init__.py            (56 bytes)    - Module exports
├── core.py                (15403 bytes)  - Main AD9361RFIC controller
├── phy.py                 (13638 bytes)  - Physical layer (RX/TX)
├── spi.py                 (4294 bytes)   - SPI master control
├── agc.py                 (2163 bytes)   - AGC saturation monitoring
├── prbs.py                (1758 bytes)   - PRBS test patterns
└── bitmode.py             (2500 bytes)   - 12-bit/8-bit conversion

Total: ~40 KB source code, ~1000 lines
```

---

## Key Architecture Highlights

### Clock Architecture
- **sys_clk:** ~200 MHz (system reference)
- **rfic_clk:** ~153.6 MHz (recovered from AD9361 RX_CLK)
- **CDC:** Dual-flop synchronizers (metastability protected)
- **SPI:** 12.5 MHz (derived from sys_clk with divider=8)

### Data Flow
- **TX Path:** 64-bit DMA → BitMode → CDC → PHY (28-33 ns)
- **RX Path:** PHY → CDC → BitMode → 64-bit DMA (51-54 ns)
- **Format:** 12-bit I/Q samples (or 8-bit with conversion)
- **Interleaving:** 4-way (1R1T) or 8-way (2R2T)

### PHY Implementation
- **RX:** DDR deserialization (6-bit I, 6-bit Q → 12-bit pairs)
- **TX:** DDR serialization (12-bit pairs → 6-bit I, 6-bit Q)
- **Clock Recovery:** IBUFDS + BUFG from AD9361 RX_CLK
- **Loopback:** Optional TX→RX loopback for testing

### Control Interface
- **SPI Master:** 4-wire (clk/mosi/miso/cs_n), CPOL=0, CPHA=1
- **CSRs:** 24-bit register access (~1.25 µs per transfer)
- **Optional:** PRBS testing (synced in ~7 µs), AGC monitoring (4 counters)

### Signal Timing
- **TX Ready:** Once every 4 rfic_clk cycles
- **RX Valid:** Once every 4 rfic_clk cycles
- **PRBS Lock:** 1024-cycle acquisition window (~6.7 µs)
- **SPI Transfer:** ~1.25 µs per 24-bit register access

---

## File Cross-References

### core.py Dependencies
- **phy.py:** `AD9361PHY` class (lines 18, 152)
- **spi.py:** `AD9361SPIMaster` class (lines 19, 136)
- **bitmode.py:** `AD9361TXBitMode`, `AD9361RXBitMode` (lines 20-21, 178-179)
- **prbs.py:** `AD9361PRBSGenerator`, `AD9361PRBSChecker` (lines 22, 239, 257)
- **agc.py:** `AGCSaturationCount` class (lines 23, 270)

### Data Layout Constants
- **phy_layout():** 4×12-bit (ia, qa, ib, qb) - phy.py line 44
- **dma_layout():** 64-bit stream - core.py line 89, bitmode.py line 27
- **_sign_extend():** 12-bit sign extension helper - core.py line 21, bitmode.py line 20

---

## Design Patterns Used

### 1. Stream-Based Architecture
```
Source → Stream Endpoint
         (valid/ready handshake)
         → Sink
```
All data flows use LiteX stream module with:
- Valid flag (source has data)
- Ready flag (sink can accept)
- Combinational or pipelined latency

### 2. Clock Domain Isolation
- Separate sys_clk and rfic_clk domains
- CDC modules with dual-flop synchronizers
- No combinational paths across clock domains
- Asynchronous handshake protocols

### 3. Layered Architecture
```
Software CSR Interface
    ↓
Hardware Abstraction (GPIO Packer/Unpacker)
    ↓
Clock Domain Isolation (CDC)
    ↓
Format Conversion (BitMode)
    ↓
Physical Layer Interface (PHY)
    ↓
RF Frontend (AD9361)
```

### 4. Configurable Modes
- **1R1T vs 2R2T:** Mode bits in PHY.control CSR
- **12-bit vs 8-bit:** Mode bits in core._bitmode CSR
- **PRBS:** Optional add_prbs() method
- **AGC:** Optional add_agc() method
- **Loopback:** Mode bit in PHY.control CSR

---

## Timing Specifications

| Parameter | Value | Notes |
|-----------|-------|-------|
| sys_clk frequency | 200 MHz | FPGA system clock |
| rfic_clk frequency | 153.6 MHz | Recovered from AD9361 |
| TX pipeline latency | 28-33 ns | DMA to PHY output |
| RX pipeline latency | 51-54 ns | PHY input to DMA |
| CDC settling | 15-18 ns | Dual-flop sync time |
| SPI frequency | 12.5 MHz | sys_clk / 16 |
| SPI transfer time | 1.25 µs | 24-bit at 12.5 MHz |
| PRBS lock time | 6.7 µs | 1024 cycles @ 153.6 MHz |
| TX sample rate | 38.4 Msamp/s | 1 sample / 4 rfic_clk |
| RX sample rate | 38.4 Msamp/s | 1 sample / 4 rfic_clk |

---

## Implementation Statistics

### Lines of Code
| File | Lines | Purpose |
|------|-------|---------|
| core.py | ~286 | Main orchestration |
| phy.py | ~366 | Physical layer |
| spi.py | ~148 | SPI master |
| bitmode.py | ~74 | Format conversion |
| agc.py | ~62 | AGC saturation |
| prbs.py | ~64 | PRBS testing |
| **Total** | **~1000** | |

### Documentation
| Document | Lines | Sections |
|----------|-------|----------|
| AD9361_COMPREHENSIVE_ANALYSIS.md | 1461 | 10 major |
| AD9361_DATA_FLOW_DIAGRAMS.md | 820 | 9 diagrams |
| AD9361_ANALYSIS_INDEX.md | This doc | - |

---

## Quick Reference

### Access CSRs from Software
```python
# Reset AD9361
ad9361.config.rst_n.write(0)
ad9361.config.rst_n.write(1)

# Set to RX mode
ad9361.config.txnrx.write(1)

# Enable 8-bit mode
ad9361.bitmode.mode.write(1)

# Start PRBS test
ad9361.prbs_tx.enable.write(1)

# Read PRBS sync status
synced = ad9361.prbs_rx.synced.read()

# Access AGC counters
count_rx1_low = ad9361.agc_count_rx1_low.status.count.read()
```

### SPI Register Access
```python
# Read register at address 0x010
ad9361.spi.mosi.write((0x80 << 16) | (0x010 << 8))  # Read command
ad9361.spi.control.start.write(1)
while not ad9361.spi.status.done.read():
    pass
data = ad9361.spi.miso.read()

# Write register at address 0x010 with value 0x42
ad9361.spi.mosi.write((0x00 << 16) | (0x010 << 8) | 0x42)
ad9361.spi.control.start.write(1)
while not ad9361.spi.status.done.read():
    pass
```

---

## Testing and Validation

### PRBS Testing Workflow
1. Enable loopback: `phy.control.loopback.write(1)`
2. Enable PRBS TX: `prbs_tx.enable.write(1)`
3. Wait 10 µs for lock acquisition
4. Check sync: `status = prbs_rx.synced.read()`
5. If status=1: Data path verified
6. Disable: `prbs_tx.enable.write(0)`, `phy.control.loopback.write(0)`

### AGC Calibration Workflow
1. Set threshold: `agc_count_rx1_low.control.threshold.write(threshold_value)`
2. Enable counting: `agc_count_rx1_low.control.enable.write(1)`
3. Run signal: DMA samples through RX path
4. Read count: `saturations = agc_count_rx1_low.status.count.read()`
5. Calculate: AGC_gain = f(saturations)
6. Update AD9361 gain via SPI registers

---

## References

### AD9361 Documentation
- AD9361 RF Agile Transceiver Datasheet
- AD9361 Reference Manual (register descriptions)
- AD9361 Hardware User Guide (physical interface)

### LiteX Documentation
- LiteX Stream Module (valid/ready handshake)
- LiteX CDC (Clock Domain Crossing)
- Migen HDL Framework

### Xilinx 7-Series Primitives
- IBUFDS (Differential Input Buffer)
- OBUFDS (Differential Output Buffer)
- IDDR/ODDR (DDR Input/Output Registers)
- BUFG (Global Clock Buffer)

---

## Revision History

| Date | Author | Changes |
|------|--------|---------|
| 2025-11-17 | Analysis | Initial comprehensive analysis |
| | | Complete architecture documentation |
| | | Detailed timing diagrams |
| | | Data flow analysis |

---

**Generated:** 2025-11-17  
**Total Documentation:** 2,281 lines across 2 comprehensive documents  
**Repository:** `/home/user/litex_m2sdr/`

