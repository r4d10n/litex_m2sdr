# LiteX-M2SDR System Initialization - Complete Analysis Index

## Overview
This document serves as an index to the comprehensive initialization and startup sequence analysis for the LiteX-M2SDR platform. The analysis covers all aspects of system bring-up, from FPGA power-on through application readiness.

## Quick Reference

### Boot Timeline
- **0ms**: FPGA power-on
- **~10ms**: FPGA configuration complete
- **~100ms**: PLL locked, clocks stable
- **~100ms**: PCIe link training (L0)
- **~500ms**: SI5351 clock generator locked
- **~1-2s**: AD9361 RF IC synthesizer calibration complete
- **~1-2s**: Linux kernel boots and settles
- **<500ms**: Kernel PCIe driver probes device
- **<100ms**: Application opens device and configures RF

**Total: ~2-4 seconds from power-on to application ready**

## Analysis Structure

### 1. Boot Sequence (`Section 1`)
- Hardware boot flow (FPGA → Linux → Application)
- CRG (Clock and Reset Generator) initialization
- Clock domain generation (sys, pcie, eth, sata, wr)
- PLL settling times and stability criteria

### 2. Hardware Enumeration (`Section 2`)
- Complete SoC component hierarchy
- Capability block for feature detection
- API version and configuration registers
- Optional interfaces (Ethernet, SATA, White Rabbit)

### 3. Device Initialization Order (`Section 3`)
Detailed 8-phase initialization breakdown:
- **Phase 1**: Clock domain setup (0-10μs)
- **Phase 2**: Core SoC initialization (10-100μs)
- **Phase 3**: Communication interface setup (100-500μs)
- **Phase 4**: Clock generator (SI5351) setup (1-100ms)
- **Phase 5**: Timing subsystem activation
- **Phase 6**: RF IC (AD9361) initialization (100ms-1s)
- **Phase 7**: Data path synchronization (1-10s)
- **Phase 8**: Optional features (post-boot)

### 4. Configuration Loading (`Section 4`)
- Factory defaults in gateware
- CSR register-based dynamic configuration
- SI5351 register sequence (crystal oscillator → PLL → outputs)
- AD9361 initialization parameters
- Default frequency limits and operating ranges

### 5. Self-Test Procedures (`Section 5`)
- FPGA DNA test (device authenticity)
- XADC monitoring (temperature, voltage)
- ICAP (configuration access)
- Clock measurement unit (frequency validation)
- PCIe LTSSM (link training state machine)
- SI5351 lock verification
- AD9361 BIST (built-in self-test)
- DMA channel validation

### 6. Fault Detection at Startup (`Section 6`)
- Hardware fault types (PCIe, clock, RF IC, DMA)
- Recovery mechanisms and retry logic
- Software-level fault detection
- Kernel driver error handling
- Fault reporting via syslog and CSR registers

### 7. Ready State Determination (`Section 7`)
- System readiness criteria (12-point checklist)
- Hardware readiness timeline
- Software readiness timeline
- Application readiness workflow
- Timeout recommendations for each subsystem

### 8. Implementation References (`Section 8`)
- Source code file mapping
- Gateware files (Migen/Python)
- Kernel driver files (C)
- User software libraries (C)

---

## Key Hardware Interfaces

### Clock Generation (SI5351)
- **I2C Address**: 0x60
- **Reference Frequency**: 25 MHz crystal or 10 MHz external input
- **PLLB VCO Frequency**: 844.8 MHz
- **Output Frequencies**:
  - CLK0: 38.4 MHz (AD9361 reference clock)
  - CLK1: 100 MHz (Time generator reference)
  - CLK4: 38.4 MHz (optional external output)
  - CLK2,3,5,6,7: Disabled

### RF IC (AD9361)
- **SPI Interface**: 3-wire or 4-wire mode
- **Data Rate**: 30.72 MSPS (default) or 61.44 MSPS (oversampling)
- **TX Frequency Range**: 47 MHz to 6 GHz
- **RX Frequency Range**: 70 MHz to 6 GHz
- **Dual Mode**: 2T2R (2 TX + 2 RX simultaneously)
- **Gain Control**: Automatic (AGC) or manual (MGC)

### Communication Interfaces
- **PCIe**: Gen1 (2.5 GT/s) or Gen2 (5 GT/s), x1/x2/x4 lanes
- **Ethernet** (optional): 1000Base-X or 2500Base-X
- **SATA** (optional): Gen1/Gen2/Gen3
- **White Rabbit** (optional): Grandmaster capable

### System Clocks
- **System Clock (sys_clk)**: 125 MHz
- **IDELAY Reference**: 200 MHz
- **PCIe Reference**: 100 MHz
- **Time Reference**: 100 MHz (from SI5351 CLK1)

---

## Critical Timing Points

### During Gateware Initialization
| Event | Expected Time | Tolerance |
|-------|---------------|-----------|
| FPGA Config | 10ms | - |
| S7PLL Lock | 100ms | 50-200ms |
| IDELAYCTRL Ready | 50ms | 10-100ms |
| PCIe LTSSM → IDLE | 100ms | 20-150ms |
| SI5351 I2C Ready | 10ms | <50ms |
| SI5351 PLLB Lock | 50ms | 20-100ms |
| AD9361 Reset Release | 1ms | 0.5-2ms |
| AD9361 Device ID Ready | 10ms | 5-50ms |
| AD9361 Synth Calibration | 1000ms | 500-2000ms |

### During Kernel Boot
| Event | Expected Time | Tolerance |
|-------|---------------|-----------|
| Kernel Load | 1-2s | varies |
| Root FS Mount | 1-2s | varies |
| Module Auto-load | 100ms | 50-500ms |
| PCI Device Probe | 100ms | 50-200ms |
| DMA Buffer Alloc | 50ms | 10-100ms |
| Char Device Create | 10ms | 1-50ms |
| PTP Clock Register | 50ms | 10-100ms |

---

## Configuration Parameters

### System Defaults (m2sdr_config.h)
```c
Reference Clock Frequency:  38.4 MHz (SI5351 CLK0)
Sample Rate:                30.72 MSPS
RF Bandwidth:               56 MHz
TX Frequency:               2.4 GHz
RX Frequency:               2.4 GHz
TX Gain:                    -20 dB (attenuation)
RX Gain:                    0 dB (no gain)
AGC Mode:                   Enabled by default
Loopback:                   Disabled by default
```

### Frequency Limits
```c
TX: 47 MHz to 6 GHz
RX: 70 MHz to 6 GHz
Sample Rate: 2.5 to 122.88 MSPS
```

### Data Path Delays (clock cycles)
```c
TX Clock Delay:  0 cycles
TX Data Delay:   5 cycles
RX Clock Delay:  2 cycles
RX Data Delay:   3 cycles
```

---

## Fault Recovery Procedures

### PCIe Link Failure
1. Check LTSSM state (should be IDLE)
2. Verify link training not stuck in DETECT/POLLING/CONFIG states
3. Retry link training (up to 3 times)
4. Fall back to Gen1 if Gen2 fails
5. If persistent: FPGA power cycle required

### Clock Failure
1. Check SI5351 LOL_A and LOL_B bits
2. Verify reference input frequency (25 MHz ±100ppm or 10 MHz ±100ppm)
3. Check XADC temperature (<85°C nominal)
4. Monitor clock measurement unit for out-of-spec frequencies
5. If persistent: FPGA power cycle required

### AD9361 Failure
1. Verify SPI communication (try multiple times with delays)
2. Check reference clock frequency (38.4 MHz ±0.1%)
3. Read device ID (should be 0x8)
4. Attempt soft reset via ENABLE pin toggle
5. If persistent: Full FPGA reconfiguration needed

### DMA Issues
1. Verify DMA buffer allocation (sufficient system memory)
2. Check MSI interrupt delivery
3. Monitor for buffer overflow/underflow
4. Validate DMA descriptor table initialization
5. If timeout: Application restart may be needed

---

## Software Interface

### Device Files
- `/dev/m2sdr0` - Primary PCIe DMA channel
- `/dev/m2sdr1` - Secondary PCIe DMA channel (if available)
- `/dev/ptp0` - PTP clock (if enabled)

### CSR Base Addresses (from kernel/csr.h)
- `CSR_CTRL_BASE`: System control (reset, etc.)
- `CSR_PCIE_PHY_BASE`: PCIe PHY status
- `CSR_PCIE_DMA0_BASE`: DMA channel 0
- `CSR_SI5351_BASE`: SI5351 clock generator
- `CSR_AD9361_BASE`: AD9361 RF IC
- `CSR_TIME_GEN_BASE`: Time generator
- `CSR_CLK_MEASUREMENT_BASE`: Clock frequency measurement
- `CSR_XADC_BASE`: FPGA temperature/voltage monitoring
- `CSR_DNA_BASE`: FPGA device ID
- `CSR_CAPABILITY_BASE`: Hardware feature reporting

---

## Testing Checklist

### Pre-Production Validation
- [ ] PCIe link establishes within 100ms
- [ ] SI5351 clocks measured to ±0.1% accuracy
- [ ] AD9361 device ID reads correctly
- [ ] Synthesizer calibration completes without errors
- [ ] DMA buffer allocation succeeds
- [ ] MSI interrupts deliver correctly
- [ ] Clock measurement shows all clocks stable
- [ ] XADC temperature reading valid
- [ ] ICAP reload capability functional
- [ ] PTP clock syncs to host system (if enabled)

### System Ready Indicators
- [ ] LTSSM state = IDLE (PCIe ready)
- [ ] Clock measurement all within spec
- [ ] AD9361 ENABLE pin high
- [ ] DMA reader/writer enabled
- [ ] No MSI interrupts pending unexpectedly
- [ ] Kernel driver loaded successfully
- [ ] Device nodes exist and accessible
- [ ] First DMA transfer completes
- [ ] PRBS loopback test passes (if applicable)

---

## Reference Documents

The complete analysis is available in:
**`/home/user/litex_m2sdr/INITIALIZATION_SEQUENCE_ANALYSIS.md`**

This document (980 lines) contains:
- Detailed initialization flow diagrams
- Complete CSR register mapping
- SPI/I2C command sequences
- Timeout recommendations
- Fault recovery flowcharts
- Code examples for readiness checking
- Implementation file cross-references

---

## Document History

- **Created**: 2025-11-17
- **Based on**: LiteX-M2SDR commit 00f331e
- **Scope**: Complete system initialization from power-on through application ready state
- **Status**: Ready for production reference

---

## See Also

Related analysis documents in repository:
- `AD9361_COMPREHENSIVE_ANALYSIS.md` - RF IC detailed analysis
- `CLOCK_ARCHITECTURE_ANALYSIS.md` - Clock generation system
- `BUILD_SYSTEM_ANALYSIS.md` - Build and compilation process
- `KERNEL_DRIVER_ANALYSIS.md` - Linux kernel driver details
- `PCIE_SUBSYSTEM_ANALYSIS.md` - PCIe interface details
