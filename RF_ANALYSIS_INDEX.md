# RF Signal Chain Analysis - Complete Index

**Created:** November 17, 2025  
**Project:** LiteX-M2SDR RF Signal Chain Documentation

---

## Overview

This documentation provides a comprehensive analysis of the LiteX-M2SDR RF signal chain, covering all aspects from antenna to digital samples (RX) and digital samples to antenna (TX), including gain control, filtering, frequency synthesis, calibration, and performance metrics.

---

## Documentation Files

### Primary Analysis Documents

#### 1. RF_SIGNAL_CHAIN_ANALYSIS.md (1439 lines)
**Comprehensive Technical Reference**

The primary detailed analysis document covering:
- Complete RX signal path architecture
- Complete TX signal path architecture
- Gain control and AGC configuration
- Filtering and decimation/interpolation
- Frequency tuning and LO generation
- Calibration procedures
- Dynamic range and noise figure analysis

**Sections:**
- Section 1: RX Path (10 pages) - LNA, mixer, VGA, ADC, decimation, PHY
- Section 2: TX Path (8 pages) - DAC, interpolation, mixer, power stage
- Section 3: Gain & AGC (12 pages) - Full AGC parameter documentation
- Section 4: Filtering (8 pages) - FIR coefficients, bandwidth details
- Section 5: Frequency & LO (8 pages) - SI5351, PLL, VCXO
- Section 6: Calibration (6 pages) - All calibration types
- Section 7: Dynamic Range (6 pages) - NF, dynamic range, linearity
- Section 8: Advanced Topics (6 pages) - FPGA integration, BIST

**Use This For:** Detailed specifications, design decisions, performance analysis

---

#### 2. RF_SIGNAL_CHAIN_QUICK_SUMMARY.md (350 lines)
**Fast Reference Guide**

Quick lookup guide with key parameters organized by topic:
- System overview and clock domains
- RX path summary with specifications
- TX path summary with specifications
- Gain control quick reference
- Filtering strategy overview
- Frequency tuning parameters
- Calibration summary
- Dynamic range tables
- FPGA physical layer overview
- Key design features and considerations
- File locations and cross-references

**Use This For:** Quick lookups, parameter verification, design reviews

---

### Related Existing Documents

#### 3. AD9361_COMPREHENSIVE_ANALYSIS.md
Detailed architecture analysis of AD9361 RF IC:
- Core module responsibilities
- Control/status register map
- Component instantiation details
- PHY interface implementation
- RX/TX data paths
- AGC hardware integration
- Clock domain architecture

**Reference:** Cross-linked for AD9361-specific details

---

#### 4. SI5351_ANALYSIS.md & SI5351_TECHNICAL_REFERENCE.md
Programmable clock generator documentation:
- Clock generator integration
- I2C control interface
- Initialization sequences
- Output frequency configuration
- PLLB/PLLA architecture
- VCXO tuning implementation

**Reference:** Clock synthesis and reference clock generation

---

#### 5. CLOCK_ARCHITECTURE_ANALYSIS.md & CLOCK_ARCHITECTURE_QUICK_REFERENCE.md
System clocking and timing:
- Clock tree architecture
- Clock domain definitions
- Phase alignment procedures
- Timing constraints
- Jitter specifications

**Reference:** System-level timing analysis

---

#### 6. AD9361_DATA_FLOW_DIAGRAMS.md
Signal flow visualizations:
- Data path block diagrams
- Stream endpoint connections
- Clock domain crossing details
- Sample format transformations

**Reference:** Visual representations of data flow

---

### Hardware/Software Implementation Files

#### Source Files Referenced in Analysis

**Gateware (FPGA):**
- `/litex_m2sdr/gateware/ad9361/core.py` - Main RF IC controller
- `/litex_m2sdr/gateware/ad9361/phy.py` - LVDS PHY interface (366 lines)
- `/litex_m2sdr/gateware/ad9361/agc.py` - AGC saturation counter
- `/litex_m2sdr/gateware/si5351.py` - Clock generator interface

**Software (Device Drivers):**
- `/litex_m2sdr/software/user/ad9361/ad9361.c` - AD9361 driver (7522 lines)
- `/litex_m2sdr/software/user/ad9361/ad9361_api.c` - API implementation (2185 lines)
- `/litex_m2sdr/software/user/ad9361/ad9361_api.h` - API definitions
- `/litex_m2sdr/software/user/libm2sdr/m2sdr_config.h` - System configuration

---

## Key Topics and Quick Links

### 1. RX Signal Chain
**File:** RF_SIGNAL_CHAIN_ANALYSIS.md - Section 1
- LNA (0-30 dB gain)
- Mixer and down-conversion
- VGA (0-46 dB gain)
- ADC (12-bit, 245.76 MSPS)
- Decimation filters (HB1/2/3)
- FIR filter (64/128-tap)
- LVDS/DDR interface to FPGA
- 64-bit DMA stream output

### 2. TX Signal Chain
**File:** RF_SIGNAL_CHAIN_ANALYSIS.md - Section 2
- 64-bit DMA stream input
- LVDS/DDR interface from FPGA
- Interpolation filters (HB1/2/3)
- DAC (12-bit, 245.76 MSPS)
- FIR filter (64/128-tap)
- Mixer and up-conversion
- TX LPF (200 kHz - 56 MHz)
- Power amplifier driver stage

### 3. Gain Control & AGC
**File:** RF_SIGNAL_CHAIN_ANALYSIS.md - Section 3
- RX Gain Architecture (0-76 dB)
- AGC Modes (Manual, Fast Attack, Slow)
- Overload Thresholds (ADC, LMT)
- Inner/Outer Thresholds
- Fast AGC Configuration
- FPGA AGC Saturation Counters
- TX Attenuation Control (-89 to 0 dB)

**Quick Ref:** RF_SIGNAL_CHAIN_QUICK_SUMMARY.md - Section 3

### 4. Filtering & Decimation/Interpolation
**File:** RF_SIGNAL_CHAIN_ANALYSIS.md - Section 4
- RX Decimation Architecture
- RX FIR Filter Design (64/128-tap)
- TX Interpolation Architecture
- TX FIR Design
- Programmable Bandwidth Filter
- Path Clock Frequencies

**Quick Ref:** RF_SIGNAL_CHAIN_QUICK_SUMMARY.md - Section 4

### 5. Frequency Tuning & LO
**File:** RF_SIGNAL_CHAIN_ANALYSIS.md - Section 5
- SI5351 Clock Generator Architecture
- AD9361 RF PLL Architecture
- Frequency Synthesis Details
- Reference Clock Configuration
- VCXO Tuning via PWM
- Fast Lock Capability
- Phase Continuity

**Quick Ref:** RF_SIGNAL_CHAIN_QUICK_SUMMARY.md - Section 5

### 6. Calibration Procedures
**File:** RF_SIGNAL_CHAIN_ANALYSIS.md - Section 6
- Automatic Calibrations:
  - TX BB Filter Calibration
  - RX Quad Calibration
  - TX Quad Calibration
  - RSSI Gain Step Calibration
- DC Offset Correction
- Timing Calibration (LVDS Delay)
- Gain Table Calibration
- LO Leakage & Quadrature Correction

**Quick Ref:** RF_SIGNAL_CHAIN_QUICK_SUMMARY.md - Section 6

### 7. Dynamic Range & Noise Figure
**File:** RF_SIGNAL_CHAIN_ANALYSIS.md - Section 7
- RX Dynamic Range Analysis
- Noise Figure (7-12 dB depending on frequency/gain)
- 1dB Compression Point (-10 dBm)
- IP3 (0 dBm typical)
- Blocking and Desensitization
- TX Dynamic Range and Linearity
- ACLR (-40 dBc @ ±5 MHz)
- EVM (1-2% RMS)
- Noise Figure vs. Frequency
- SFDR (Spurious-Free Dynamic Range)
- Power Consumption and Temperature Effects

**Quick Ref:** RF_SIGNAL_CHAIN_QUICK_SUMMARY.md - Section 7

### 8. Advanced Topics
**File:** RF_SIGNAL_CHAIN_ANALYSIS.md - Section 8
- FPGA Integration Points
- Clock Domain Crossing
- Bit Mode Conversion (12-bit/8-bit)
- Built-In Self-Test (BIST/PRBS)
- AGC Saturation Monitoring

---

## System Specifications Summary

| Parameter | Value | Notes |
|-----------|-------|-------|
| **RF Transceiver** | AD9361 | Dual-channel |
| **Clock Gen** | SI5351 | Programmable |
| **FPGA Interface** | Xilinx 7-series | LVDS/DDR |
| **Frequency (RX)** | 70 MHz - 6 GHz | Independent tuning |
| **Frequency (TX)** | 47 MHz - 6 GHz | Independent tuning |
| **Sample Rate** | 30.72 MSPS | Configurable |
| **Data Format** | 12-bit I/Q | 8-bit mode available |
| **RX Gain** | 0 to 76 dB | Automatic/manual |
| **TX Gain** | -89 to 0 dB | 0.25 dB steps |
| **Bandwidth** | 200 kHz - 56 MHz | Programmable |
| **AGC Attack** | < 1 μs | Fast attack mode |
| **Noise Figure** | 7-12 dB | Frequency/gain dependent |
| **IIP3** | 0 dBm | Typical |
| **Phase Noise** | -105 dBc/Hz @ 1 kHz | TX @ 2.4 GHz |
| **Temperature** | -40°C to +85°C | Operating range |

---

## Configuration Parameters

### Default Values
```c
Reference Clock Frequency: 38.4 MHz (SI5351 CLK0)
Sample Rate: 30.72 MSPS
RF RX Bandwidth: 18 MHz
RF TX Bandwidth: 18 MHz
RX Frequency: 2400 MHz (2.4 GHz)
TX Frequency: 2400 MHz (2.4 GHz)
RX Gain: 0 dB (min)
TX Attenuation: 10 dB
AGC Mode: Fast Attack (Mode 2)
AGC Update Rate: 1000 μs
FIR Filter: 64-tap, decimate-by-1
```

### Timing Parameters
```c
RX_CLK_DELAY: 2 taps
RX_DAT_DELAY: 3 taps
TX_CLK_DELAY: 0 taps
TX_DAT_DELAY: 5 taps
```

---

## Design Considerations

### Strengths
1. Full-duplex independent TX/RX frequency synthesis
2. Excellent fast AGC response (< 1 μs)
3. Wide frequency tuning range (47 MHz - 6 GHz)
4. Flexible sample rates and bandwidth selection
5. Low phase noise (-105 dBc/Hz @ 1 kHz)
6. Programmable FIR filtering (64/128 taps)
7. Clock recovery eliminates external oscillator requirement
8. Continuous DC offset correction
9. Comprehensive calibration procedures
10. FPGA-based AGC monitoring

### Limitations
1. TX output power limited to ~+8 dBm without external PA
2. ADC noise floor ~71 dB (12-bit resolution)
3. Reference clock accuracy ±100 ppm (crystal-dependent)
4. PLL lock time ~5-10 ms (FDD switching)
5. AGC settling ~1 ms
6. Jitter-sensitive designs may require careful layout

---

## Calibration Workflow

1. **Power On & Initialization**
   - Reset AD9361
   - Load SI5351 clock configuration
   - Enable system clocks

2. **Frequency Tuning**
   - Set RX/TX center frequencies
   - Wait for PLL lock (~5-10 ms)

3. **Gain Setup**
   - Enable AGC or set manual gain
   - AGC settles in ~1 ms

4. **Automatic Calibrations** (parallel)
   - TX BB Filter Calib (~100 ms)
   - RX Quad Calib (~100 ms)
   - TX Quad Calib (~100 ms)

5. **RSSI Calibration** (optional)
   - Requires known reference signal
   - ~13-20 seconds total time
   - Improves RSSI measurement accuracy

6. **DC Offset Tracking**
   - Automatic continuous correction
   - Updates every symbol/8 symbols

---

## Performance Measurement Tips

### Noise Figure Measurement
- Use noise source calibrator
- Measure at multiple frequencies (100 MHz to 6 GHz)
- Use same RF bandwidth for all measurements
- Measure at different gain levels (0, 30, 76 dB)
- Account for cable/connector losses

### IP3 Measurement
- Two-tone test (spacing >= 1 MHz)
- Sweep input power from -60 dBm to near compression
- Plot IM3 power vs. fundamental power
- Extrapolate to intercept point

### SFDR Measurement
- Single-tone swept across bandwidth
- Monitor for harmonic and IM spurs
- Ratio of fundamental to largest spur = SFDR
- Frequency-dependent (typically 70-100 dB)

### Phase Noise Measurement
- Vector signal analyzer (e.g., NXE Series)
- Measure at multiple offset frequencies
- Plot in dBc/Hz vs. offset frequency
- Validate against specified envelope

---

## Testing & Validation

### Built-In Self-Test (BIST)
1. Enable PRBS TX generator
2. Configure internal/external loopback
3. Monitor PRBS RX sync status
4. Check bit error rate (should be zero)
5. Sweep RX timing delays to verify eye pattern

### AGC Testing
1. Generate test signal at fixed level
2. Monitor AGC gain index
3. Observe gain settling time (~1 ms)
4. Verify gain stabilizes within target

### Frequency Tuning
1. Generate test signal at known frequency
2. Measure LO frequency offset
3. Verify frequency accuracy < 1 Hz
4. Check settling time (should be < 10 ms)

---

## Cross-References to Source Code

### Gateware Components
- **AD9361RFIC Class** → `core.py` lines 83-286
- **AD9361PHY Class** → `phy.py` lines 53-366
- **AGCSaturationCount Class** → `agc.py` lines 23-61
- **SI5351 Clock Generator** → `si5351.py` lines 42-196

### Software Configuration
- **Default Parameters** → `m2sdr_config.h` lines 21-50
- **RX FIR Filter** → `m2sdr_config.h` lines 675-737
- **TX FIR Filter** → `m2sdr_config.h` lines 800-850
- **AGC Parameters** → `m2sdr_config.h` lines 502-555
- **Timing Delays** → `m2sdr_config.h` lines 40-43

---

## Document Maintenance

**Last Updated:** November 17, 2025  
**Version:** 1.0  
**Status:** Complete (Comprehensive + Quick Reference)

**Related Commits:**
- 00f331e: Don't drive PWM pads from PWM core in SI5351
- 836bfff: Use Slow slewrate and 4mA drive on SI5351
- 9798fd7: Update SI5351B-C Default Config
- 63e0cf2: Use PLLB for all configs
- a2f2f63: Cleanup SI5351 configs and fix 10MHz

---

## How to Use This Documentation

### For Hardware Designers
1. Start with **RF_SIGNAL_CHAIN_ANALYSIS.md**
2. Reference datasheet links for detailed specifications
3. Review **CLOCK_ARCHITECTURE_ANALYSIS.md** for timing
4. Check **SI5351_TECHNICAL_REFERENCE.md** for clock setup

### For Software Developers
1. Read **RF_SIGNAL_CHAIN_QUICK_SUMMARY.md** for overview
2. Reference **m2sdr_config.h** for parameter locations
3. Review **AD9361_COMPREHENSIVE_ANALYSIS.md** for APIs
4. Check source files for implementation details

### For RF Engineers
1. Focus on **Section 7: Dynamic Range & Noise Figure**
2. Review **Calibration Procedures** (Section 6)
3. Check **AGC Parameters** (Section 3)
4. Reference **Filtering** details (Section 4)

### For FPGA Designers
1. Read **FPGA Integration Points** (Section 8)
2. Review **PHY Interface** (Section 1.5 & 2.4)
3. Check **Clock Domain Crossing** details
4. Reference **gateware** source files

---

**End of Index**

For questions or clarifications, refer to the source code:
- `/litex_m2sdr/gateware/ad9361/` - FPGA implementation
- `/litex_m2sdr/software/user/ad9361/` - Software driver
- `/litex_m2sdr/software/user/libm2sdr/m2sdr_config.h` - Configuration

