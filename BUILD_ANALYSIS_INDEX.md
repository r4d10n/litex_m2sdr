# LiteX M2SDR Build System Analysis - Complete Documentation Index

## Documentation Overview

This analysis provides a comprehensive examination of the LiteX M2SDR build system covering all aspects from gateware (FPGA) synthesis through kernel module compilation to user-space SDR tools and SoapySDR integration.

### Three Key Documents Generated

#### 1. **BUILD_SYSTEM_SUMMARY.txt** (START HERE)
- **Length**: Quick reference (500 lines)
- **Best For**: Executive overview, quick lookup, workflow commands
- **Contains**:
  - Project overview
  - Build system architecture
  - 7-step build flow sequence
  - Key configuration files
  - Dependency chain
  - Build time estimates
  - Common workflows
  - Quick troubleshooting

#### 2. **BUILD_SYSTEM_ANALYSIS.md** (COMPREHENSIVE REFERENCE)
- **Length**: Full analysis (862 lines)
- **Best For**: In-depth understanding, developers, customization
- **Contains**:
  - Gateware build flow (Vivado/synthesis) - Section 1
  - Software compilation (C/C++) - Section 2
  - Python package build - Section 3
  - SoapySDR module compilation - Section 4
  - Kernel module build - Section 5
  - Dependencies and toolchain requirements - Section 6
  - Cross-platform support - Section 7
  - Build orchestration - Section 8
  - Build outputs summary - Section 9
  - Feature-dependent build matrix - Section 10
  - Common issues and solutions - Section 11
  - Performance benchmarks - Section 12
  - Detailed code examples and configuration

#### 3. **BUILD_FILES_REFERENCE.md** (FILE INVENTORY)
- **Length**: Reference guide (235 lines)
- **Best For**: Finding specific files, understanding project structure
- **Contains**:
  - Core build configuration files listing
  - Python package structure
  - Software build system files
  - Library components
  - SoapySDR driver files
  - Configuration and documentation
  - Build output locations
  - Dependency files
  - Version requirements summary
  - Project statistics

---

## Quick Navigation Guide

### For Different Use Cases

#### "I want to understand the overall build system"
1. Start: BUILD_SYSTEM_SUMMARY.txt (read Project Overview + Architecture)
2. Then: BUILD_SYSTEM_ANALYSIS.md Section 1 (Gateware Build Flow)
3. Reference: BUILD_FILES_REFERENCE.md (file locations)

#### "I need to build gateware (FPGA bitstream)"
1. Quick steps: BUILD_SYSTEM_SUMMARY.txt (Section: Build Flow Sequence, Steps 1-3)
2. Details: BUILD_SYSTEM_ANALYSIS.md Sections 1-2
3. Platform config: litex_m2sdr_platform.py (local file reference)
4. Entry point: ./litex_m2sdr.py --help

#### "I need to build software (kernel + utilities)"
1. Quick steps: BUILD_SYSTEM_SUMMARY.txt (Section: Build Flow Sequence, Steps 4-6)
2. Kernel details: BUILD_SYSTEM_ANALYSIS.md Section 5
3. User utilities: BUILD_SYSTEM_ANALYSIS.md Section 2
4. Execute: software/build.py --interface=litepcie

#### "I need to build the SoapySDR driver"
1. Overview: BUILD_SYSTEM_SUMMARY.txt (Dependencies section)
2. Details: BUILD_SYSTEM_ANALYSIS.md Section 4
3. Configuration: BUILD_FILES_REFERENCE.md (soapysdr/CMakeLists.txt)
4. Build commands: Section 4.6 in BUILD_SYSTEM_ANALYSIS.md

#### "I need to cross-compile for ARM (Jetson/Pi 5/OrangePi)"
1. Platform info: BUILD_SYSTEM_SUMMARY.txt (Cross-Platform Support section)
2. Details: BUILD_SYSTEM_ANALYSIS.md Section 7 (Cross-platform support)
3. Build command: CROSS_COMPILE=aarch64-linux-gnu- in Makefiles

#### "I'm having build issues"
1. Quick reference: BUILD_SYSTEM_SUMMARY.txt (Troubleshooting section)
2. Detailed solutions: BUILD_SYSTEM_ANALYSIS.md Section 11 (Common Issues)
3. Dependencies check: Section 6 (Dependencies and Toolchain Requirements)

#### "I want to customize the build (different features)"
1. Feature matrix: BUILD_SYSTEM_SUMMARY.txt (Feature Build Matrix)
2. Details: BUILD_SYSTEM_ANALYSIS.md Section 10 (Feature Matrix)
3. Command reference: ./litex_m2sdr.py --help

---

## Build System Component Reference

### Layer 1: Gateware (FPGA) Build
**Files**: litex_m2sdr.py, litex_m2sdr_platform.py
**Tool**: Vivado 2019.2+
**Output**: .bit, .bin, .v files
**See**: BUILD_SYSTEM_ANALYSIS.md Section 1

### Layer 2: Kernel Module Build
**Files**: software/kernel/Makefile
**Tool**: Linux Kbuild
**Output**: m2sdr.ko
**See**: BUILD_SYSTEM_ANALYSIS.md Section 5

### Layer 3: User-Space Tools & Libraries
**Files**: software/user/Makefile
**Tool**: GNU Make + GCC
**Output**: 8 binaries + 3 libraries
**See**: BUILD_SYSTEM_ANALYSIS.md Section 2

### Layer 4: SoapySDR Driver
**Files**: software/soapysdr/CMakeLists.txt
**Tool**: CMake 3.16+
**Output**: libSoapyLiteXM2SDR.so
**See**: BUILD_SYSTEM_ANALYSIS.md Section 4

### Layer 5: Python Package
**Files**: setup.py
**Tool**: setuptools
**Output**: Python package
**See**: BUILD_SYSTEM_ANALYSIS.md Section 3

---

## Complete Build Command Reference

### Build Everything (from scratch)
```bash
# Gateware
./litex_m2sdr.py --variant=m2 --with-pcie --pcie-lanes=4 --build

# Load to FPGA (JTAG)
./litex_m2sdr.py --load

# Or flash to SPI (permanent)
./litex_m2sdr.py --flash

# Software
cd software && ./build.py --interface=litepcie

# Kernel module install
sudo make -C software/kernel install

# Load module
sudo insmod software/kernel/m2sdr.ko
```

### Verify Installation
```bash
SoapySDRUtil --probe="driver=LiteXM2SDR"
m2sdr_util info
```

See BUILD_SYSTEM_SUMMARY.txt for more commands

---

## Dependencies Quick Checklist

### For Gateware Build
- [ ] Python 3.7+
- [ ] litex, migen, litepcie, liteeth, litesata packages
- [ ] Vivado Design Suite 2019.2+
- [ ] 8GB+ RAM
- [ ] 50GB+ free disk space

### For Software Build
- [ ] build-essential (gcc, make)
- [ ] linux-headers (matching kernel)
- [ ] cmake 3.16+
- [ ] libsoapysdr-dev
- [ ] libsndfile1-dev (for audio tools)
- [ ] libsamplerate0-dev (for audio tools)

### For Runtime
- [ ] Linux Kernel 4.0+
- [ ] PCIe support with IOMMU (if x86)

See BUILD_SYSTEM_ANALYSIS.md Section 6 for complete details

---

## File Location Quick Reference

### Main Build Entry Points
```
/home/user/litex_m2sdr/
├── litex_m2sdr.py           # Gateware build
├── litex_m2sdr_platform.py   # FPGA platform config
└── software/
    ├── build.py              # Software build orchestrator
    ├── kernel/Makefile       # Kernel module build
    ├── user/Makefile         # User tools build
    └── soapysdr/CMakeLists.txt # SoapySDR build
```

### Output Directories
```
/home/user/litex_m2sdr/
├── build/                    # Gateware outputs
├── software/kernel/m2sdr.ko  # Kernel module
├── software/user/m2sdr_*     # Utility binaries
└── software/soapysdr/build/  # SoapySDR build dir
```

See BUILD_FILES_REFERENCE.md for complete file inventory

---

## Build System Statistics

| Metric | Value |
|--------|-------|
| Total Source Files | 100+ |
| Python LOC | 2,000+ |
| C LOC | 50,000+ |
| C++ LOC | 2,000+ |
| Header Files LOC | 7,000+ |
| Gateware Build Time | 30-60 min |
| Software Build Time | 5-10 min |
| Total Build Space | 30MB+ |
| Supported Platforms | Linux x86_64, ARM64 |
| Kernel Module Size | 500KB |
| SoapySDR Plugin Size | 2-4MB |

See BUILD_SYSTEM_ANALYSIS.md Section 12 for detailed benchmarks

---

## Architecture Overview

```
        litex_m2sdr.py (HDL Generation)
                 |
                 v
            Vivado Synthesis
                 |
        +-----------+-----------+
        |           |           |
        v           v           v
      .bit        .bin         .v
   (FPGA)    (SPI Flash)  (Verilog)
        |           |           |
        +-----+-----+-+-----+---+
              |
              v
        CSR Headers Generated
              |
    +---------+---------+---------+
    |         |         |         |
    v         v         v         v
 Kernel   LitePCIe  libm2sdr  SoapySDR
 Module    Drivers   Library    Driver
    |         |         |         |
    v         v         v         v
 m2sdr.ko  m2sdr_*  lib*.a   .so
           binaries          plugin
    |         |         |         |
    +----+----+----+----+----+----+
         |
         v
    Installed System
         |
    +----+----+----+
    |    |    |    |
    v    v    v    v
 GNU Radio, GQRX, CubicSDR, Custom Apps
```

---

## Version Information

**Documentation Generated**: 2025-11-17
**Analysis Scope**: Complete LiteX M2SDR build system
**Coverage**: 
- Gateware (Python/Vivado)
- Kernel module (Linux Kbuild)
- User-space (Make/CMake)
- Integration (orchestration)
- Cross-platform support

**Document Status**: Comprehensive analysis complete

---

## How to Use These Documents

1. **First Time**: Read BUILD_SYSTEM_SUMMARY.txt cover to cover
2. **Reference**: Use BUILD_FILES_REFERENCE.md when looking for specific files
3. **Deep Dive**: Consult BUILD_SYSTEM_ANALYSIS.md for detailed information
4. **Troubleshooting**: Check BUILD_SYSTEM_SUMMARY.txt troubleshooting section first
5. **Customization**: Use Section 10 in BUILD_SYSTEM_ANALYSIS.md for features

---

## Additional Resources in Repository

- **README.md** - Main project documentation
- **CHANGELOG.md** - Version history
- **software/user/README.md** - Utility tools guide
- **software/kernel/README.md** - Kernel module details
- **software/soapysdr/README.md** - SoapySDR integration
- **doc/hosts/** - Platform-specific tutorials (Jetson, Pi 5, OrangePi 5)

---

## Support and Updates

For issues:
1. Check BUILD_SYSTEM_SUMMARY.txt troubleshooting section
2. Review BUILD_SYSTEM_ANALYSIS.md Section 11 (Common Issues)
3. Check official README.md for latest updates
4. Visit: https://github.com/enjoy-digital/litex_m2sdr

---

## Document Navigation Matrix

| Need | Document | Section |
|------|----------|---------|
| Quick overview | SUMMARY | Project Overview |
| Build steps | SUMMARY | Build Flow Sequence |
| File locations | REFERENCE | All sections |
| Gateware details | ANALYSIS | Section 1 |
| Kernel module | ANALYSIS | Section 5 |
| User tools | ANALYSIS | Section 2 |
| SoapySDR driver | ANALYSIS | Section 4 |
| Dependencies | ANALYSIS | Section 6 |
| Cross-platform | ANALYSIS | Section 7 |
| Features | SUMMARY | Feature Matrix |
| Troubleshooting | SUMMARY | Troubleshooting |
| Statistics | REFERENCE | End section |

---

Generated as part of complete LiteX M2SDR build system analysis
