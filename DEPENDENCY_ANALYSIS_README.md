# LiteX M2SDR Dependency Analysis - Documentation

This directory contains comprehensive dependency analysis for the LiteX M2SDR project, covering all frameworks, libraries, toolchains, and runtime requirements.

## Documentation Files Created

### 1. COMPREHENSIVE_DEPENDENCY_ANALYSIS.md (1160+ lines)
**Complete Reference Document**

This is the main comprehensive analysis combining all sections:

- **Section 1**: Framework Dependencies (LiteX ecosystem)
- **Section 2**: C/C++ Runtime Stack (kernel module, libraries)
- **Section 3**: FPGA Synthesis Toolchain (Vivado, constraints)
- **Section 4**: SoapySDR Driver Integration (CMake, linking)
- **Section 5**: Build System Architecture (setup.py, Makefiles, CMakeLists)
- **Section 6**: Runtime Dependencies (OS, kernel, hardware)
- **Section 7**: Optional Dependencies (SoapySDR, tools, debugging)
- **Section 8**: Conditional Build Dependencies (feature flags)
- **Section 9**: Dependency Management Strategy (philosophy, resolution)
- **Section 10**: Special Considerations (licenses, IOMMU, cross-compilation)
- **Section 11**: Dependency Statistics (counts, metrics)
- **Section 12**: Quick Dependency Checklist (by role)
- **Section 13**: Reference Documentation (key files, external resources)

### 2. DEPENDENCY_QUICK_REFERENCE.txt
**Quick Reference Card**

Condensed single-page reference covering:
- Project overview
- Key frameworks
- Toolchain requirements
- C/C++ libraries
- Build systems
- Compilation flags
- Runtime dependencies
- Optional dependencies
- Build targets
- Conditional features
- Platform variants
- Installation commands
- Kernel configuration
- File structure
- Dependency counts
- Version constraints
- Special considerations
- Troubleshooting guide

**Use this for**: Quick lookup, setup checklists, fast reference during development

### 3. COMPREHENSIVE_DEPENDENCY_ANALYSIS.md (Section 8)
**Dependency Management Strategy**

Detailed section covering:
- Package management approach
- Build system orchestration
- Installation layers
- Conditional dependencies
- Interface selection (PCIe vs Ethernet)
- Platform support
- Development vs Production
- Dependency relationships

### 4. COMPREHENSIVE_DEPENDENCY_ANALYSIS.md (Appendix sections)
**Supplementary Analysis**

- Dependency matrix by use case (enthusiast, developer, maintenance)
- Component dependency trees (Python, C/C++, FPGA)
- Build time vs runtime dependencies
- Version constraints table
- Hardware/OS requirements by platform
- System configuration requirements
- License considerations
- Troubleshooting guide

## Key Findings Summary

### Framework Stack
- **Primary**: LiteX (5 sub-packages: litepcie, liteeth, litesata, litescope, migen)
- **Python**: 3.7+ required
- **No external pip dependencies** (besides litex)

### Toolchain
- **FPGA**: Xilinx Vivado (free WebPACK for Artix-7)
- **Build**: GCC/Make/CMake
- **Kernel**: Linux 5.15+ with IOMMU support

### Core Libraries
- **Internal**: 3 main libraries (liblitepcie, libliteeth, libm2sdr)
- **AD9361 Driver**: 230KB+ of Analog Devices RFIC driver code
- **System**: Standard libc/libm plus libsoapysdr, libsndfile, libsamplerate

### Build Systems
1. Python setup.py (package metadata)
2. Makefile (C compilation)
3. CMakeLists.txt (SoapySDR driver)
4. Vivado TCL (FPGA synthesis)

### Runtime Architecture
- **Default**: PCIe DMA-based communication
- **Optional**: Ethernet (Etherbone) alternative
- **Module**: m2sdr.ko kernel driver
- **Interface**: SoapySDR for application compatibility

### Platform Support
- **x86_64**: Ubuntu 22.04+, Fedora, etc.
- **ARM64**: Raspberry Pi 5, OrangePI 5 Max, NVIDIA Jetson
- **Cross-compilation**: Full ARM64 support with CROSS_COMPILE

## Quick Start by Role

### SDR Enthusiasts (Using Pre-built)
1. Install Linux on x86/ARM
2. Install: `build-essential cmake libsoapysdr-dev libsndfile1-dev libsamplerate0-dev`
3. Clone repo and run: `./software/build.py`
4. Load kernel driver: `sudo make -C software/kernel install`

### Software Developers
All above, plus:
1. Install LiteX (from github.com/enjoy-digital/litex)
2. Install full build environment
3. Run FPGA tests and Python utilities

### FPGA/Gateware Developers
All above, plus:
1. Install Vivado WebPACK
2. Modify HDL and rebuild bitstream
3. Flash and test on hardware

## Dependency Relationships

```
Application Layer (GNU Radio, GQRX, Custom)
    ↓
SoapySDR (0.2.1+)
    ↓
SoapyLiteXM2SDR.so (CMake built)
    ├─ libm2sdr.a
    ├─ liblitepcie.a
    └─ libad9361.a
        ↓
Kernel Module (m2sdr.ko)
    ├─ Linux Kernel (5.15+)
    ├─ IOMMU (VT-d/SMMU/etc)
    └─ PCIe Subsystem
```

## File Locations (Repository)

```
/home/user/litex_m2sdr/
├── COMPREHENSIVE_DEPENDENCY_ANALYSIS.md  (This document, 1160+ lines)
├── DEPENDENCY_QUICK_REFERENCE.txt        (Quick lookup card)
├── DEPENDENCY_ANALYSIS_README.md          (This file, directory guide)
├── setup.py                               (Python metadata)
├── litex_m2sdr.py                         (FPGA HDL definition)
├── litex_m2sdr_platform.py                (Hardware platform)
├── README.md                              (Main documentation)
└── litex_m2sdr/
    ├── software/
    │   ├── build.py                       (Build orchestration)
    │   ├── kernel/
    │   │   └── Makefile                   (Kernel module)
    │   ├── user/
    │   │   ├── Makefile                   (C utilities/libraries)
    │   │   ├── ad9361/                    (RFIC driver)
    │   │   ├── liblitepcie/               (PCIe library)
    │   │   ├── libm2sdr/                  (M2SDR library)
    │   │   └── libliteeth/                (Ethernet library)
    │   └── soapysdr/
    │       └── CMakeLists.txt             (SoapySDR driver build)
    └── gateware/
        ├── ad9361/                        (RFIC gateware)
        ├── si5351.py                      (Clock generator)
        └── [other cores]
```

## Version Specifications

| Component | Minimum | Tested | Recommended |
|-----------|---------|--------|-------------|
| Python | 3.7 | 3.8+ | 3.10+ |
| Linux Kernel | 5.x | 5.15+ | Latest LTS |
| Vivado | 2020.x | 2022.1+ | Latest |
| GCC | 5.x | 7+ | 11+ |
| CMake | 3.16 | 3.20+ | 3.24+ |
| SoapySDR | 0.2.1 | - | Latest |
| LiteX | - | Current | Current |

## Special Requirements

### IOMMU Configuration (Critical)
- **Intel x86**: `intel_iommu=on iommu=pt`
- **AMD x86**: `amd_iommu=on`
- **ARM**: SMMU configuration via device tree

### Hardware Minimum
- **Processor**: x86_64 or ARM64
- **RAM**: 8GB (Vivado), 2GB (runtime)
- **Disk**: 50GB (Vivado + project)
- **M.2 Slot**: PCIe Gen2+
- **Kernel**: 5.15+

### Vivado License
- Free WebPACK for Artix-7
- Registration required (no cost)
- Limited to Artix-7 and smaller devices

## Build Statistics

- **LiteX Sub-packages**: 5
- **Internal C Libraries**: 3
- **AD9361 Driver**: 9 files (230KB+)
- **Build Systems**: 4 different types
- **Platform Variants**: 3
- **Tested Host Platforms**: 4+ (x86, RPi5, OrangePI5, Jetson)
- **Communication Interfaces**: 4 (2 primary + 2 optional)
- **Build Features**: 8+ conditional build flags

## Troubleshooting References

See **COMPREHENSIVE_DEPENDENCY_ANALYSIS.md** section 10 for detailed troubleshooting of:
- Vivado tool discovery
- Kernel module compilation
- IOMMU/DMA issues
- SoapySDR detection
- Cross-compilation setup

See **DEPENDENCY_QUICK_REFERENCE.txt** for quick troubleshooting tips.

## External Documentation

- **LiteX Wiki**: https://github.com/enjoy-digital/litex/wiki/Installation
- **LitePCIe**: https://github.com/enjoy-digital/litepcie
- **Vivado**: https://www.xilinx.com/products/design-tools/vivado.html
- **SoapySDR**: https://github.com/pothosware/SoapySDR
- **Platform Guides**: 
  - Raspberry Pi 5: `doc/hosts/raspberry-pi-5.md`
  - OrangePI 5 Max: `doc/hosts/orangepi-5-max.md`

## Document Usage Tips

1. **For Overview**: Start with this README
2. **For Setup**: Use DEPENDENCY_QUICK_REFERENCE.txt
3. **For Details**: Consult COMPREHENSIVE_DEPENDENCY_ANALYSIS.md
4. **For Troubleshooting**: Check quick reference or comprehensive guide sections 10-11

## Analysis Methodology

This analysis was created by:
1. Scanning project structure and file types
2. Analyzing setup.py and configuration files
3. Reading build scripts (Makefile, CMakeLists.txt, build.py)
4. Examining source code imports and dependencies
5. Reviewing documentation (README, tutorials, platform guides)
6. Extracting build targets and compilation flags
7. Identifying frameworks, libraries, and toolchains
8. Documenting optional and conditional dependencies
9. Cross-referencing with system requirements
10. Creating comprehensive reference materials

## Updates and Maintenance

These documents should be updated when:
- New LiteX sub-packages are added/removed
- Minimum version requirements change
- New platform support is added
- Build system changes
- Build targets are added/modified

Last Updated: 2025-11-17
Project: LiteX M2SDR
Version: Current (from git)

---

For questions or corrections, refer to the main project repository:
https://github.com/enjoy-digital/litex_m2sdr
