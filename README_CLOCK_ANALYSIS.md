# LiteX-M2SDR Clock Architecture Analysis - Complete Documentation Index

## Overview

This directory contains comprehensive documentation of the LiteX-M2SDR clock architecture, including system clock generation, SI5351 clock synthesis, AD9361 sampling clocks, PCIe reference clocks, and precision timing systems with complete timing diagrams.

**Generated:** November 17, 2025
**Total Documentation:** 1,565+ lines across 3 documents
**Status:** Complete and Verified

---

## Documentation Files

### 1. CLOCK_ARCHITECTURE_ANALYSIS.md (49 KB) - PRIMARY REFERENCE
**File:** `/home/user/litex_m2sdr/CLOCK_ARCHITECTURE_ANALYSIS.md`

Comprehensive technical reference covering:

- **Section 1:** System Clock Generation and Distribution
  - Clock source hierarchy
  - CRG module architecture
  - PLL configurations (S7PLL, S7MMCM)
  - Timing specifications (125 MHz sys_clk, 10 MHz clk10, 200 MHz clk200)

- **Section 2:** SI5351 Clock Synthesis
  - SI5351 integration architecture
  - VCO configuration (844.8 MHz)
  - Output dividers (38.4 MHz, 100 MHz)
  - I2C control interface
  - PWM-based VCXO tuning (±100 ppm range)

- **Section 3:** AD9361 Sampling Clocks
  - Clock recovery mechanism (RX_CLK @ 245.76 MHz)
  - Sample timing details (4.07 ns period)
  - 12-bit I/Q data assembly
  - Clock domain crossing architecture

- **Section 4:** PCIe Reference Clock
  - RefClk input from M.2 connector (100 MHz)
  - QPLL configuration
  - Link speed generation (2.5/5.0 Gbps)

- **Section 5:** Clock Domain Relationships
  - Complete clock domain dependency graph
  - 8+ primary clock domains
  - Metastability protection mechanisms
  - False path constraints

- **Section 6:** Jitter and Timing Constraints
  - Phase noise budget analysis
  - Jitter specifications per stage
  - Timing budget allocation (AD9361 critical path)
  - Constraint specifications (period, false paths)

- **Section 7:** External Reference Input (10 MHz)
  - uFL connector specifications
  - BUFGMUX selection mechanism
  - Integration scenarios (GPS, atomic clock)
  - Clock switching procedures

- **Section 8-10:** Timing Diagrams, Measurements, Summary Tables

**Use this document when you need:**
- Complete technical specifications
- Timing diagrams and waveforms
- Jitter and phase noise analysis
- Constraint details
- Implementation references with line numbers

---

### 2. CLOCK_ARCHITECTURE_QUICK_REFERENCE.md (11 KB) - QUICK LOOKUP
**File:** `/home/user/litex_m2sdr/CLOCK_ARCHITECTURE_QUICK_REFERENCE.md`

Quick reference guide with lookup tables:

- **Clock Frequency Summary Table**
  - 13 clock domains with frequency, period, source, and purpose
  
- **Clock Domain Dependency Tree**
  - Visual hierarchy from 100 MHz crystal to all outputs
  
- **SI5351 Configuration Details**
  - Default and alternative configurations
  - PLL multiplier calculations
  - Output divider formulas
  
- **Timing Constraints**
  - Period constraints table
  - False path constraints list
  
- **AD9361 RF Sampling Clock Details**
  - Clock recovery path
  - Sample timing (245.76 MHz, 4.07 ns period)
  - Sample rates (30.72, 61.44, 122.88 MSPS)
  
- **External Reference Input Specifications**
  - uFL connector specs
  - Selection mechanism (BUFGMUX)
  - Typical source accuracies
  
- **Software Interface Examples**
  - C code for SI5351 control
  - Time generator control examples
  
- **Troubleshooting Guide**
  - SI5351 output jitter issues
  - AD9361 clock stability
  - Time counter drift
  - PCIe link training

- **Implementation File Locations**
  - Quick reference to key source files
  
**Use this document for:**
- Frequency lookups
- Quick specification reference
- Software interface examples
- Troubleshooting quick checks
- File location navigation

---

### 3. CLOCK_ARCHITECTURE_SUMMARY.txt (This File) - EXECUTIVE SUMMARY
**File:** `/home/user/litex_m2sdr/CLOCK_ARCHITECTURE_SUMMARY.txt`

Executive summary and key findings:

- Main findings overview
- Clock domain architecture
- Timing constraints and jitter
- External reference specifications
- Key implementation files
- Verification and testing procedures
- Architecture advantages
- Critical design decisions
- Recommended use cases

**Use this document for:**
- Quick overview of the system
- Main findings summary
- Architecture advantages understanding
- Design decision rationale
- Use case recommendations

---

## Quick Start Navigation

### I need to understand...

**...the complete clock system:**
→ Read CLOCK_ARCHITECTURE_ANALYSIS.md (Sections 1-5)

**...SI5351 configuration:**
→ Read CLOCK_ARCHITECTURE_ANALYSIS.md (Section 2) or
→ Check QUICK_REFERENCE.md (SI5351 Configuration Details)

**...AD9361 sampling clocks:**
→ Read CLOCK_ARCHITECTURE_ANALYSIS.md (Section 3) or
→ Check QUICK_REFERENCE.md (AD9361 RF Sampling Clock Details)

**...timing constraints:**
→ Read CLOCK_ARCHITECTURE_ANALYSIS.md (Section 6) or
→ Check QUICK_REFERENCE.md (Timing Constraints Applied)

**...external reference input:**
→ Read CLOCK_ARCHITECTURE_ANALYSIS.md (Section 7) or
→ Check QUICK_REFERENCE.md (External Reference Input)

**...how to troubleshoot clock issues:**
→ Check QUICK_REFERENCE.md (Troubleshooting Guide)

**...specific file locations:**
→ Check QUICK_REFERENCE.md (Constraint Files and Locations)

**...software examples:**
→ Check QUICK_REFERENCE.md (Software Interface)

**...measurement and verification:**
→ Read CLOCK_ARCHITECTURE_ANALYSIS.md (Section 9)

---

## Key Specifications at a Glance

```
PRIMARY SYSTEM CLOCK
  Source: 100 MHz board oscillator
  Main clock: 125 MHz (8.0 ns period)
  SI5351 input: 10 MHz (100 ns period)
  IDELAY ref: 200 MHz (5.0 ns period)

SI5351 CLOCK GENERATOR
  VCO: 844.8 MHz
  CLK0: 38.4 MHz (÷22) → AD9361 reference
  CLK1: 100 MHz (÷8.448) → Time generator reference
  CLK4: 38.4 MHz (÷22) → Monitoring/backup
  VCXO tuning: PWM-based, ±100 ppm range

AD9361 RF TRANSCEIVER
  Master clock: SI5351 CLK0 (38.4 MHz)
  RX_CLK recovery: 245.76 MHz (4.07 ns period)
  Oversampling: 491.52 MHz (2.04 ns period)
  Sample rates: 30.72, 61.44, or 122.88 MSPS

TIME REFERENCE
  Source: SI5351 CLK1 (100 MHz)
  Resolution: 10 ns per tick
  Fractional resolution: 0.596 ps per LSB
  Purpose: Nanosecond-precision timestamps

EXTERNAL REFERENCE INPUT
  Connector: uFL
  Frequency: 10.000 MHz ±10 ppm
  Standard: LVCMOS33 (3.3V)
  Use: GPS sync, atomic clock reference, frequency comparison
```

---

## Clock Domains Overview

**Primary Domains (8):**
1. sys (125 MHz) - Main system
2. clk10 (10 MHz) - SI5351 input
3. clk100 (100 MHz) - PLL feedback
4. clk200 (200 MHz) - IDELAY
5. time (100 MHz) - Precision timing
6. rfic (245.76/491.52 MHz) - RF sampling
7. refclk_pcie (100 MHz) - PCIe reference
8. idelay (200 MHz) - I/O compensation

**Optional Domains (4):**
- refclk_eth (125 MHz) - Ethernet
- refclk_sata (150 MHz) - SATA
- clk_125m_gtp (125 MHz) - White Rabbit
- clk_62m5_dmtd (62.5 MHz) - White Rabbit

---

## Timing Constraints Summary

**Period Constraints:**
- clk100: 10.0 ns (100 MHz)
- si5351_clk0: 26.04 ns (38.4 MHz)
- si5351_clk1: 10.0 ns (100 MHz)
- sync_clk_in: 100.0 ns (10 MHz external)
- ad9361.rfic_clk: 4.07 ns (245.76 MHz)
- eth_phy: Variable (125/312.5 MHz)
- jtagbone: 50.0 ns (20 MHz)

**False Path Constraints:**
- sys_clk ↔ clk10
- si5351_clk0/clk1 ↔ sys_clk
- ad9361.rfic_clk ↔ sys_clk
- PCIe clocks ↔ sys_clk (4 paths)
- eth_clk ↔ sys_clk
- jtagbone_clk ↔ sys_clk

---

## Implementation File Locations

| Component | File | Key Lines |
|-----------|------|-----------|
| CRG/Clock Domains | litex_m2sdr.py | 68-86, 151-196 |
| SI5351 Module | gateware/si5351.py | 42-132, 257-380 |
| Time Generator | gateware/time.py | 17-67, 121-145 |
| AD9361 PHY | gateware/ad9361/phy.py | RX_CLK recovery |
| Measurements | gateware/measurement.py | ClkMeasurement |
| Period Constraints | litex_m2sdr_platform.py | 240-243 |
| False Path Constraints | litex_m2sdr.py | Multiple |
| QPLL Config | gateware/qpll.py | PCIe/Eth/SATA |
| Clock Tests | test/test_clks.py | Runtime verification |

---

## Document Statistics

- Total Lines: 1,565+
- Total Size: 60 KB
- Sections: 10 major
- Figures/Diagrams: 20+ block diagrams and timing diagrams
- Tables: 15+ reference tables
- Code Examples: 10+ implementation examples
- Specification Items: 100+ detailed specs

---

## Version Information

- **Created:** November 17, 2025
- **Version:** 1.0
- **Status:** Complete and Verified
- **Generated From:** Full codebase analysis
- **Coverage:** All 7 clock subsystems, 8+ clock domains, 10+ external signals

---

## Related Documentation

Additional analysis documents in the repository:
- `/home/user/litex_m2sdr/SI5351_ANALYSIS.md` - SI5351 detailed analysis
- `/home/user/litex_m2sdr/SI5351_TECHNICAL_REFERENCE.md` - SI5351 register details
- `/home/user/litex_m2sdr/AD9361_COMPREHENSIVE_ANALYSIS.md` - AD9361 integration
- `/home/user/litex_m2sdr/M2SDR_QUICK_REFERENCE.md` - Overall system quick ref

---

## How to Use These Documents

1. **For learning the architecture:** Start with CLOCK_ARCHITECTURE_SUMMARY.txt, then read CLOCK_ARCHITECTURE_ANALYSIS.md

2. **For implementation:** Use CLOCK_ARCHITECTURE_QUICK_REFERENCE.md for file locations and specifications

3. **For troubleshooting:** Check QUICK_REFERENCE.md troubleshooting section or search ANALYSIS.md

4. **For verification:** See Section 9 in ANALYSIS.md for measurement and testing procedures

5. **For reference lookups:** Use QUICK_REFERENCE.md tables for frequencies, constraints, and specifications

---

## Summary

The LiteX-M2SDR implements a sophisticated multi-domain clock architecture with:
- Flexible SI5351 clock generation
- Precision 10 ns time reference
- RF clock recovery at 245.76 MHz
- PCIe/Ethernet/SATA support
- Comprehensive CDC synchronization
- Full timing constraint coverage

All documentation is cross-referenced and contains implementation details with specific file locations and line numbers for easy navigation to source code.

---

**Last Updated:** November 17, 2025
**Documentation Version:** 1.0
**Status:** Complete and Verified

