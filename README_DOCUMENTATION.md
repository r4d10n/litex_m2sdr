# M2SDR Library Documentation Index

## Overview

Comprehensive analysis of the LiteX-M2SDR software library covering all components, subsystems, and architectural patterns. This documentation includes complete API references, hardware specifications, configuration details, and implementation examples.

---

## Documentation Files

### 1. M2SDR_LIBRARY_ANALYSIS.md (525 lines, 19KB)
**Comprehensive Technical Reference**

Complete deep-dive analysis of every component in the M2SDR library:

**Sections:**
- Overview and project information
- Main library interface (libm2sdr.h)
- SI5351 I2C clock control (header + implementation)
- AD9361 SPI RF transceiver control (header + implementation)
- Flash memory management (header + implementation)
- Configuration management system
- Hardware abstraction layer (HAL)
- Module interaction diagrams
- Summary tables

**Best for:** Understanding architecture, implementation details, protocol specifications

---

### 2. M2SDR_LIBRARY_SUMMARY.txt (367 lines, 15KB)
**High-Level Overview and Design Principles**

Executive summary with visual diagrams and design patterns:

**Sections:**
- File statistics (1,940 lines total)
- Architecture overview with ASCII diagrams
- SI5351 clock generator specifications
- AD9361 RF transceiver specifications
- Flash memory specifications
- Hardware abstraction layer details
- Error handling and timeouts
- Usage example flow
- Key design principles

**Best for:** Quick overview, architectural understanding, design decisions

---

### 3. M2SDR_QUICK_REFERENCE.md (431 lines, 11KB)
**Function Reference and Code Examples**

Quick lookup guide for developers using the library:

**Sections:**
- Core library functions with signatures
- Complete function prototypes
- Usage examples in C code
- Transport layer configuration
- Typical initialization sequence
- Error codes and handling
- Performance characteristics
- Module dependencies
- Important constants table
- Debug features

**Best for:** Quick reference, code examples, function signatures

---

## Source Files (1,940 lines total C code)

```
/home/user/litex_m2sdr/litex_m2sdr/software/user/libm2sdr/
├── libm2sdr.h              (64 lines)  - Main library interface & HAL
├── m2sdr_si5351_i2c.h      (34 lines)  - SI5351 I2C function declarations
├── m2sdr_si5351_i2c.c      (248 lines) - SI5351 I2C implementation
├── m2sdr_ad9361_spi.h      (35 lines)  - AD9361 SPI function declarations
├── m2sdr_ad9361_spi.c      (118 lines) - AD9361 SPI implementation
├── m2sdr_flash.h           (56 lines)  - Flash function declarations
├── m2sdr_flash.c           (348 lines) - Flash implementation
└── m2sdr_config.h          (1037 lines) - Configuration & filters
```

---

## Key Library Components

### 1. Hardware Abstraction Layer (libm2sdr.h)
- Unified register access interface (m2sdr_readl, m2sdr_writel)
- Dual transport support: PCIe (LitePCIe) or Ethernet (Etherbone)
- ICAP constants for FPGA reconfiguration

### 2. SI5351 Clock Control (m2sdr_si5351_i2c.c/h)
- I2C master control for Silicon Labs SI5351
- 4 predefined clock configurations (38.4MHz or 40MHz output)
- PLL lock detection with timeout protection
- NACK error handling

### 3. AD9361 RF Transceiver (m2sdr_ad9361_spi.c/h)
- SPI register read/write for Analog Devices AD9361
- 24-bit SPI transaction protocol
- Dual RX/TX operation (2rx2tx mode)
- Configurable gain control and FIR filters

### 4. Flash Memory Manager (m2sdr_flash.c/h)
- SPI flash control with erase/write/verify
- 64KB sector erase, 256-byte page programming
- Read-back verification with retry logic (up to 16 retries)
- Progress callback support

### 5. Configuration Management (m2sdr_config.h)
- RF frequency ranges (47MHz-6GHz TX, 70MHz-6GHz RX)
- AD9361 initialization parameters
- RX/TX FIR filters (multiple tap sizes and interpolation rates)
- Clock timing delays and system parameters

---

## System Specifications

### RF Performance
| Specification | Value |
|---------------|-------|
| TX Frequency Range | 47MHz - 6GHz |
| RX Frequency Range | 70MHz - 6GHz |
| Default Sample Rate | 30.72MHz |
| Default Bandwidth | 18MHz |
| TX Gain Range | -89dB to 0dB |
| RX Gain Range | 0dB to 76dB |
| Reference Clock | 38.4MHz |

### Clock Outputs (SI5351)
- CLK0: 38.4MHz or 40MHz (AD9361 Reference)
- CLK1: 100MHz (System Clock)
- CLK4: 38.4MHz or 40MHz (Auxiliary)

### Memory Specifications
- Flash sector size: 64KB
- Flash page size: 256 bytes
- Flash erase time: ~1 second per sector
- Flash write time: ~50ms per page

---

## Quick Navigation

### By Task

**I want to...**

- Understand the overall architecture → Read **M2SDR_LIBRARY_SUMMARY.txt**
- Get function signatures and examples → Read **M2SDR_QUICK_REFERENCE.md**
- Deep dive into implementation → Read **M2SDR_LIBRARY_ANALYSIS.md**
- Configure SI5351 clock → See QUICK_REFERENCE Section 2, or ANALYSIS Section 2
- Control AD9361 RF → See QUICK_REFERENCE Section 3, or ANALYSIS Section 3
- Manage flash memory → See QUICK_REFERENCE Section 4, or ANALYSIS Section 4
- Understand error handling → See QUICK_REFERENCE Error Handling section
- See code examples → See QUICK_REFERENCE Sections 2-4 and Initialization Sequence

### By Component

- **libm2sdr.h (Main Interface):**
  - ANALYSIS: Section 1
  - SUMMARY: Architecture Overview
  - QUICK_REFERENCE: Section 1

- **SI5351 I2C Control:**
  - ANALYSIS: Section 2 (most detailed)
  - SUMMARY: "CLOCK GENERATOR CONTROL" section
  - QUICK_REFERENCE: Section 2

- **AD9361 SPI Control:**
  - ANALYSIS: Section 3 (most detailed)
  - SUMMARY: "RF TRANSCEIVER CONTROL" section
  - QUICK_REFERENCE: Section 3

- **Flash Memory:**
  - ANALYSIS: Section 4 (most detailed)
  - SUMMARY: "FLASH MEMORY MANAGEMENT" section
  - QUICK_REFERENCE: Section 4

- **Configuration:**
  - ANALYSIS: Section 5 (most detailed)
  - SUMMARY: Various sections with parameters
  - QUICK_REFERENCE: Section 5

---

## Design Highlights

### 1. Transport Agnostic
Single unified API works with both:
- PCIe (direct, low-latency): `USE_LITEPCIE`
- Ethernet (remote, via Etherbone): `USE_LITEETH`

### 2. Robust Error Handling
- I2C NACK detection
- Timeout protection (100ms per operation)
- Flash write verification with retry logic (16 attempts)
- Status register polling

### 3. Modular Architecture
- Independent subsystem modules
- Clear function interfaces
- Minimal interdependencies
- Configurable debug output

### 4. Performance Optimized
- Direct register access (no overhead)
- Efficient SPI streaming (64-bit transactions)
- Flash DMA-capable operations
- Minimal data copying

### 5. Flexible Configuration
- 4 SI5351 clock configurations
- 7 AD9361 FIR filter variants
- Configurable gain control
- Progress callbacks for long operations

---

## Implementation Statistics

| Metric | Value |
|--------|-------|
| Total Library Size | 1,940 lines |
| Configuration Data | 1,037 lines (53%) |
| Implementation | 714 lines (37%) |
| Interfaces | 163 lines (8%) |
| Number of Files | 8 |
| Public Functions | 15 |
| Internal Functions | 20+ |
| SI5351 Configs | 4 variants |
| AD9361 Filters | 7 variants |

---

## Compile Configuration

### Build Flags
```bash
# PCIe Configuration
gcc -DUSE_LITEPCIE -I/path/to/liblitepcie app.c libm2sdr.a -o app

# Ethernet Configuration
gcc -DUSE_LITEETH -I/path/to/etherbone app.c libm2sdr.a -o app
```

### Library Build
```bash
gcc -c m2sdr_si5351_i2c.c -o m2sdr_si5351_i2c.o
gcc -c m2sdr_ad9361_spi.c -o m2sdr_ad9361_spi.o
gcc -c m2sdr_flash.c -DCSR_FLASH_BASE -o m2sdr_flash.o
ar rcs libm2sdr.a *.o
```

---

## Getting Started Checklist

- [ ] Review **M2SDR_LIBRARY_SUMMARY.txt** for overview (5 min)
- [ ] Read **M2SDR_QUICK_REFERENCE.md** for API overview (10 min)
- [ ] Study initialization sequence in QUICK_REFERENCE (5 min)
- [ ] Review SI5351 configuration options (5 min)
- [ ] Review AD9361 specifications (5 min)
- [ ] Consult **M2SDR_LIBRARY_ANALYSIS.md** for implementation details (ongoing)

---

## Related Documentation

- **Hardware:** SI5351 datasheet, AD9361 datasheet, FPGA datasheets
- **Transport:** LitePCIe documentation, Etherbone protocol specification
- **LiteX:** LiteX SoC framework, CSR definition format
- **Project:** LiteX-M2SDR main documentation and examples

---

## Version Information

- **Library Version:** 2024-2025
- **License:** BSD-2-Clause
- **Copyright:** Enjoy-Digital
- **Documentation Date:** November 17, 2024
- **Library Location:** `/home/user/litex_m2sdr/litex_m2sdr/software/user/libm2sdr/`

---

## Document Status

All documentation is current and synchronized with:
- libm2sdr.h (64 lines)
- m2sdr_si5351_i2c.h/c (282 lines)
- m2sdr_ad9361_spi.h/c (153 lines)
- m2sdr_flash.h/c (404 lines)
- m2sdr_config.h (1,037 lines)

Total analyzed: **1,940 lines of C code**

---

## Questions or Issues?

Refer to the appropriate document:
1. **General understanding** → SUMMARY
2. **Function reference** → QUICK_REFERENCE
3. **Implementation details** → ANALYSIS

