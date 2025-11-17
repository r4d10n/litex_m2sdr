# LiteX M2SDR Project - Complete Dependency Analysis

## Executive Summary

The LiteX M2SDR is a comprehensive FPGA-based SDR platform built on the **Xilinx Artix-7 XC7A200T** FPGA with **ADI AD9361** RFIC. The project uses a layered dependency architecture:

- **FPGA Layer**: HDL design using LiteX framework + Vivado synthesis
- **Software Layer**: C/C++ kernel drivers and user-space libraries
- **Application Layer**: Python-based SoapySDR integration for compatibility
- **Deployment**: Cross-platform Linux support (x86, ARM)

The project's dependency management is **source-based and modular** rather than pip/npm style, with each component using its native build system (Make, CMake, Vivado TCL).

---

## 1. Framework Dependencies (Python HDL Stack)

### Primary Framework Components

| Component | Version | Purpose | License |
|-----------|---------|---------|---------|
| **litex** | Current | HDL/SoC framework | BSD-2-Clause |
| **migen** | Current | Python HDL generation | BSD-2-Clause |
| **litepcie** | Current | PCIe PHY & DMA | BSD-2-Clause |
| **liteeth** | Current | Ethernet PHY & stack | BSD-2-Clause |
| **litesata** | Current | SATA PHY | BSD-2-Clause |
| **litescope** | Current | Logic analyzer | BSD-2-Clause |

### Python Runtime Requirements
- **Python 3.7+** (specified in setup.py)
- Standard library: argparse, subprocess, os, time, threading
- No external Python packages in setup.py (setuptools implicit)

### Key Framework Modules Used

```python
# HDL Generation
from migen import *
from litex.gen import *
from litex.build.xilinx import Xilinx7SeriesPlatform

# System Integration
from litex.soc.integration.soc_core import *
from litex.soc.integration.builder import *
from litex.soc.interconnect.csr import *
from litex.soc.interconnect import stream

# Specialized Cores
from litex.soc.cores.clock import S7PLL, S7IDELAYCTRL, S7MMCM
from litex.soc.cores.led import LedChaser
from litex.soc.cores.icap import ICAP
from litex.soc.cores.xadc import XADC
from litex.soc.cores.dna import DNA
from litex.soc.cores.gpio import GPIOOut
from litex.soc.cores.spi_flash import S7SPIFlash

# Specialized Components
from litepcie.phy.s7pciephy import S7PCIEPHY
from litepcie.frontend.ptm import PCIePTMSniffer
from litepcie.frontend.wishbone import LitePCIeWishboneSlave
from liteeth.phy.a7_1000basex import A7_1000BASEX, A7_2500BASEX
from litesata.phy import LiteSATAPHY
from litescope import LiteScopeAnalyzer
```

---

## 2. C/C++ Runtime Stack

### Kernel Module Dependencies
**File**: `litex_m2sdr/software/kernel/`

```
m2sdr.ko (Kernel Module)
├─ Linux Kernel 5.15+ (headers & build system)
├─ Device Drivers
│  ├─ PCIe subsystem
│  ├─ IOMMU/DMA support
│  └─ I2C/SPI busses
└─ GCC toolchain (C99 compatible)
   └─ Standard C library (libc)
```

**Key Files**:
- `main.c` - Module initialization
- `liteuart.c` - UART communication
- `litesata.c` - SATA driver integration
- Header files: `litepcie.h`, `config.h`, `csr.h`, `soc.h`

### User-Space Libraries
**Location**: `litex_m2sdr/software/user/`

#### liblitepcie (PCIe Library)
```
liblitepcie.a
├─ litepcie_dma.o - DMA operations
├─ litepcie_helpers.o - Utility functions
└─ Linking: -llitepcie -lm
```

#### libm2sdr (M2SDR Library)
```
libm2sdr.a
├─ m2sdr_si5351_i2c.o - SI5351 clock control
├─ m2sdr_ad9361_spi.o - AD9361 SPI interface
├─ m2sdr_flash.o - Flash memory management
└─ etherbone.o - Etherbone protocol support
```

#### libad9361 (RFIC Driver)
```
libad9361_m2sdr.a (230KB+)
├─ ad9361.c (230KB) - Core RFIC driver
├─ ad9361_api.c - High-level API
├─ ad9361_conv.c - Data conversion utilities
├─ util.c - Utility functions
├─ Headers: ad9361.h, ad9361_api.h
└─ Features:
   ├─ TX/RX configuration
   ├─ AGC control
   ├─ PRBS generation/checking
   ├─ Filter tuning
   └─ Clock synchronization
```

#### libliteeth (Ethernet Library)
```
libliteeth.a
├─ etherbone.c - Etherbone protocol
├─ liteeth_udp.c - UDP communication
└─ Optional when using Ethernet interface
```

### Compilation Flags
From `user/Makefile`:
```makefile
CFLAGS = -O2 -Wall -g -I../kernel -Ilibliteeth -Iliblitepcie -Ilibm2sdr -Iad9361
CFLAGS += -D$(INTERFACE)  # USE_LITEPCIE or USE_LITEETH
```

### Linking Dependencies
- Standard C math library: `-lm`
- Optional: `-lsndfile -lsamplerate` (for FM radio utilities)
- INTERFACE-dependent libraries

---

## 3. FPGA Synthesis Toolchain

### Vivado Requirement
- **Required**: Xilinx Vivado (free WebPACK for Artix-7)
- **Device**: XC7A200T BGA 484-3
- **Target Speed**: Grade -3 (highest)
- **Platform**: Xilinx7SeriesPlatform (from litex)

### Vivado-Specific Configuration
From `litex_m2sdr_platform.py`:
```python
Xilinx7SeriesPlatform.__init__(self, "xc7a200tsbg484-3", _io, _connectors, toolchain="vivado")

self.toolchain.bitstream_commands = [
    # FPGA configuration commands
]

self.toolchain.additional_commands = [
    # Post-generation commands
]
```

### Build Command Flow
```
litex_m2sdr.py (Python HDL generation)
    ↓
Migen RTL synthesis
    ↓
LiteX core generation (LitePCIe, LiteEth, etc.)
    ↓
Vivado project creation
    ↓
Vivado synthesis & place & route
    ↓
Bitstream generation (.bit/.bin)
    ↓
Load to FPGA
```

### Placement Constraints
```python
# Custom GTP channel placement
platform.toolchain.pre_placement_commands.append(
    "set_property LOC GTPE2_CHANNEL_X0Y4 [get_cells -hierarchical -filter {{NAME=~pcie_s7/*gtp_channel.gtpe2_channel_i}}]"
)
```

---

## 4. SoapySDR Driver Integration

### CMake Build System
**File**: `litex_m2sdr/software/soapysdr/CMakeLists.txt`

**Key Dependencies**:
```cmake
find_package(SoapySDR "0.2.1" REQUIRED)
find_path(LITEPCIE_KERNEL_INCLUDE_DIR litepcie.h REQUIRED)
find_path(LITEPCIE_USER_INCLUDE_DIR liblitepcie.h REQUIRED)
find_path(LITEETH_INCLUDE_DIR etherbone.h REQUIRED)
find_path(USER_INCLUDE_DIR m2sdr_config.h REQUIRED)
find_path(AD9361_INCLUDE_DIR ad9361/ad9361.h REQUIRED)
find_path(LIBM2SDR_INCLUDE_DIR libm2sdr.h REQUIRED)
```

**Output**: SoapyLiteXM2SDR.so

**Linking**:
- libSoapySDR.so
- libm2sdr.a
- liblitepcie.a
- libm (math)

---

## 5. Build System Architecture

### Build Orchestration Scripts

#### setup.py (Package Metadata)
```python
install_requires = ["litex"]
python_requires = "~=3.7"
```

#### build.py (Software Build Orchestrator)
```python
# Supports interface selection
--interface {litepcie|liteeth}

# Build stages:
1. Kernel compilation (PCIe only)
2. User utilities compilation
3. SoapySDR driver compilation
```

#### Makefiles (C Build System)
- `software/kernel/Makefile` - Kernel module
- `software/user/Makefile` - Utilities & libraries
- `software/soapysdr/CMakeLists.txt` - SoapySDR driver

### Compiled Binaries (PCIe Interface)
```
m2sdr_util    - System information and status
m2sdr_rf      - RF parameter configuration
m2sdr_gen     - Tone generator
m2sdr_play    - IQ playback
m2sdr_record  - IQ recording
m2sdr_gpio    - GPIO control
m2sdr_fm_tx   - FM transmitter
m2sdr_fm_rx   - FM receiver
```

### Compiled Binaries (Ethernet Interface)
```
m2sdr_util    - System information
m2sdr_rf      - RF configuration
m2sdr_play    - Etherbone-based playback
m2sdr_record  - Etherbone-based recording
m2sdr_gpio    - GPIO control
```

---

## 6. Runtime Dependencies

### Operating System Support
- **Primary**: Linux (all distributions)
- **Tested on**:
  - Ubuntu 22.04+ (x86_64)
  - Raspberry Pi OS (ARM64)
  - Ubuntu 24.04 on ARM (OrangePI 5 Max)
  - NVIDIA Jetson (ARM64)

### Linux Kernel Features
- **Minimum**: 5.x kernel
- **Tested**: 5.15+ stable versions
- **Required features**:
  - PCIe subsystem with DMA support
  - IOMMU (Intel VT-d, AMD IOMMU, or ARM SMMU)
  - Device passthrough support
  - Kernel module support (CONFIG_MODULES=y)
  - I2C/SPI busses

### Critical Kernel Configuration
```
# Intel x86
intel_iommu=on
iommu=pt

# AMD x86
amd_iommu=on

# ARM (Jetson/OrangePI)
arm-smmu configuration via device tree
iommu.passthrough=1

# PCIe optimization
pci=noaer
pcie_aspm=off
```

### System Libraries
```
libc (glibc)      - C runtime
libm              - Math library
libsoapysdr       - SDR abstraction layer
libsndfile        - WAV file I/O
libsamplerate     - Resampling
```

### Hardware I/O Interfaces
- `/sys/bus/pci/` - PCIe device management
- `/sys/kernel/debug/` - Kernel debugging (optional)
- `/dev/m2sdr*` - Device character files (via udev)
- JTAG/FPGA programming (development only)

---

## 7. Optional Dependencies

### SoapySDR Integration
- **Version**: 0.2.1+
- **Enables compatibility with**:
  - GNU Radio (via SoapySDR Soapy blocks)
  - GQRX (universal SDR receiver)
  - CubicSDR (general purpose SDR)
  - Custom SoapySDR applications

### Alternative Communication Interfaces

#### Etherbone (UDP-based Control)
- Remote debugging protocol
- Implemented in libliteeth
- Alternative to PCIe for control path
- UDP port configurable (default: 2345)

#### GNU Radio Integration
- Optional: gnuradio, gnuradio-dev
- SoapySDR Soapy source/sink blocks
- GRC (GNU Radio Companion) GUI

#### GQRX
- Optional: gqrx-sdr package
- Spectrum visualization
- Real-time frequency monitoring

### Test/Development Tools
- git - Version control
- lspci - PCIe device enumeration
- ssh - Remote system access
- python3-numpy - Python numerical computing
- OpenOCD - JTAG debugging
- dearpygui - Optional GUI for test dashboard

---

## 8. Conditional Build Dependencies

### PCIe Communication (Default)
**Build Flag**: `--with-pcie`
**Dependencies**:
- LitePCIe gateware
- PCIe kernel driver
- liblitepcie library
- DMA controller PHY

### Ethernet Communication
**Build Flag**: `--with-eth`
**Dependencies**:
- LiteEth gateware
- SFP cage (Acorn Baseboard only)
- PHY: 1000BaseX or 2500BaseX
- UDP/IP stack
- libliteeth library

### SATA Storage
**Build Flag**: `--with-sata`
**Dependencies**:
- LiteSATA gateware
- SATA PHY in Artix-7
- SATA controller in SoC
- Linux SATA driver support

### White Rabbit Timing
**Build Flag**: `--with-white-rabbit`
**Dependencies**:
- Ethernet PHY integration
- DMTD (Digitally Mixed-Down Tag) MMCM
- WR PTP master clock
- Precision timing infrastructure

### GPIO Support
**Build Flag**: `--with-gpio`
**Dependencies**:
- GPIO IO pads
- DDR I/O buffer control
- Tristate output drivers
- I/O standards: LVCMOS33/LVCMOS25

### PCIe Probe Support
**Build Flag**: `--with-pcie-probe`
**Dependencies**:
- LiteScope logic analyzer
- Debug FIFO buffers
- Signal tap capability

---

## 9. Dependency Management Strategy

### Core Philosophy
- **Modular**: Each component uses native build system
- **Source-based**: Git repos for all core dependencies
- **Flexible**: Feature flags for optional components
- **Cross-platform**: Supports x86 and ARM Linux

### Dependency Resolution
```
1. Python dependencies: setup.py → litex (via pip)
2. LiteX sub-packages: Manual git installation
3. C/C++ dependencies: Native build system discovery
4. Kernel dependencies: Matched to running kernel
5. Optional components: CMake/build flags
```

### Installation Layers

**Layer 1: Build Environment**
- Vivado, GCC/Make/CMake, Kernel headers
- Install once for development

**Layer 2: LiteX Ecosystem**
- litex, litepcie, liteeth, litesata, litescope
- Clone from GitHub, use in-place

**Layer 3: Project Build**
- FPGA bitstream generation
- C/C++ kernel module and libraries
- SoapySDR driver compilation

**Layer 4: Runtime Deployment**
- Kernel module load (DKMS managed)
- User-space binaries
- SoapySDR plugin registration

### Version Management
- **No lock files**: Dependencies tracked at source level
- **No version pinning**: Uses latest from each repo
- **Compatibility layer**: LiteX abstracts vendor tools

---

## 10. Special Considerations

### Vivado License
- **Free**: WebPACK for Artix-7 family
- **Registration**: Required but no cost
- **Limitation**: WebPACK cannot synthesize parts larger than Artix-7

### Kernel Version Compatibility
- DKMS auto-rebuilds module on kernel updates
- Manual rebuild: `make -C /lib/modules/$(uname -r)/build M=$(pwd)`
- Tested with recent stable kernels (5.15+)

### IOMMU/DMA Configuration
- **Critical for stability**: Proper passthrough mode selection
- **x86 Intel**: `iommu=pt` or `intel_iommu=off`
- **x86 AMD**: `amd_iommu=on`
- **ARM**: Device tree SMMU configuration
- **Verification**: `dmesg | grep -i iommu`

### Cross-Compilation
```bash
# Set for ARM builds
export CROSS_COMPILE=aarch64-linux-gnu-
export ARCH=arm64

# Build command
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- clean all
```

### Hardware Requirements
- **Minimum**: x86_64 or ARM64 Linux system
- **M.2 Slot**: PCIe Gen2+ capable
- **RAM**: 8GB+ (for Vivado), 2GB+ for runtime
- **Disk**: 50GB+ for Vivado + project
- **Power**: Adequate for FPGA+RFIC (typically 5-10W)

---

## 11. Dependency Statistics

| Category | Count |
|----------|-------|
| LiteX Sub-packages | 5 (litepcie, liteeth, litesata, litescope, migen) |
| Internal C Libraries | 3 (liblitepcie, libliteeth, libm2sdr) |
| AD9361 Driver Files | 9 (4C, 5H) |
| Build Systems | 4 (setup.py, Makefile, CMakeLists.txt, Vivado TCL) |
| Supported Interfaces | 2 primary (PCIe, Eth), 2 optional (SATA, WR) |
| Platform Variants | 3 (M.2 direct, Acorn, Ethernet-only) |
| Host Platforms Tested | 4+ (x86, RPi, OrangePI, Jetson) |
| External Tools Required | 3+ (Vivado, GCC, CMake) |

---

## 12. Quick Dependency Checklist

### For SDR Use (Pre-built)
- [ ] Linux (x86_64 or ARM64)
- [ ] PCIe M.2 slot
- [ ] build-essential, cmake
- [ ] libsoapysdr-dev, libsndfile1-dev, libsamplerate0-dev
- [ ] Linux kernel headers
- [ ] Optional: gnuradio, gqrx

### For Software Development
- All above, plus:
- [ ] LiteX installed (from github.com/enjoy-digital/litex)
- [ ] git
- [ ] python3-dev
- [ ] Optional: dearpygui for GUI tests

### For FPGA Development
- All above, plus:
- [ ] Vivado WebPACK (for Artix-7)
- [ ] JTAG programmer (for development)
- [ ] Optional: OpenOCD for debugging

---

## 13. Reference Documentation

### Key Files in Repository
- `setup.py` - Python package metadata
- `litex_m2sdr.py` - FPGA SoC definition
- `litex_m2sdr_platform.py` - Hardware platform
- `litex_m2sdr/software/build.py` - Build script
- `litex_m2sdr/software/user/Makefile` - C build
- `litex_m2sdr/software/soapysdr/CMakeLists.txt` - SoapySDR build
- `README.md` - Quick start guide
- `doc/hosts/` - Platform-specific instructions

### External Resources
- LiteX Wiki: https://github.com/enjoy-digital/litex/wiki
- LitePCIe: https://github.com/enjoy-digital/litepcie
- Vivado: https://www.xilinx.com/products/design-tools/vivado.html
- SoapySDR: https://github.com/pothosware/SoapySDR

# LiteX M2SDR - Dependency Matrix & Installation Guide

## Quick Reference: Installation Commands

### SDR Enthusiasts (Pre-built Binaries)
```bash
# Ubuntu/Debian
sudo apt install build-essential cmake libsoapysdr-dev libsndfile1-dev libsamplerate0-dev
sudo apt install git cmake gnuradio gnuradio-dev soapysdr-tools libsoapysdr0.8 libsoapysdr-dev
sudo apt install gqrx-sdr libgnuradio-soapy3.10.9t64

# ARM (OrangePI 5 Max)
sudo apt install cmake soapysdr-tools libsoapysdr0.8 libsoapysdr-dev python3-numpy
```

### FPGA Developers (Full Toolchain)
1. Install LiteX: Follow https://github.com/enjoy-digital/litex/wiki/Installation
2. Install Vivado: Download from Xilinx (WebPACK free for Artix-7)
3. Install build tools: See SDR enthusiasts section above

## Dependency Matrix by Use Case

```
┌─────────────────────┬────────────┬────────────┬──────────────┐
│ Dependency          │ Enthusiast │ Developer  │ Maintenance  │
├─────────────────────┼────────────┼────────────┼──────────────┤
│ LiteX Framework     │     N      │     Y      │      Y       │
│ Vivado              │     N      │     Y      │      Y       │
│ GNU/Make/CMake      │     Y      │     Y      │      Y       │
│ Linux Headers       │     Y      │     Y      │      Y       │
│ SoapySDR            │     Y      │     Y      │      Y       │
│ GNU Radio           │     O      │     O      │      O       │
│ GQRX                │     O      │     O      │      O       │
│ JTAG/Debugging      │     N      │     O      │      Y       │
│ Git/Version Control │     N      │     Y      │      Y       │
│ Python 3.7+         │     Y      │     Y      │      Y       │
│ Kernel modules      │     Y      │     Y      │      Y       │
│ DMA drivers         │     Y      │     Y      │      Y       │

Legend: Y=Required, N=Not needed, O=Optional
```

## Component Dependencies

### Python Runtime Stack
```
litex_m2sdr (Python 3.7+)
├─ litex (HDL framework)
│  ├─ migen (HDL generation)
│  ├─ litepcie (PCIe)
│  ├─ liteeth (Ethernet)
│  ├─ litesata (SATA)
│  └─ litescope (Debug)
├─ setuptools (packaging)
└─ Standard library (argparse, subprocess, os, time, threading)
```

### C/C++ Runtime Stack
```
m2sdr.ko (Kernel Module)
├─ Linux Kernel (5.x+)
├─ Device drivers
│  ├─ PCIe subsystem
│  ├─ IOMMU/DMA
│  └─ I2C/SPI busses
└─ Standard C library (libc)

libm2sdr.a (User-space Library)
├─ liblitepcie.a (PCIe DMA)
├─ libad9361.a (RFIC driver)
├─ libliteeth.a (Ethernet)
└─ Standard C library (libc, libm)

SoapyLiteXM2SDR.so (SoapySDR Driver)
├─ libSoapySDR.so (v0.2.1+)
├─ libm2sdr.a
├─ liblitepcie.a
└─ libad9361.a
```

### FPGA Build Stack
```
Bitstream (.bin)
├─ Vivado (Xilinx)
│  ├─ FPGA Design Tools
│  ├─ Timing Analysis
│  └─ Netlist Generation
├─ LiteX HDL Generation
│  ├─ Migen (RTL synthesis)
│  ├─ LitePCIe (PCIe core)
│  ├─ LiteEth (Ethernet core)
│  └─ Custom cores
└─ Design Constraints
   ├─ Pin mappings
   ├─ Timing constraints
   └─ Device specifications
```

## Build Time vs. Runtime Dependencies

### Build Time Only
- Vivado (FPGA synthesis)
- Xilinx device libraries
- GCC with optimization flags
- CMake
- Make
- LiteX installation

### Runtime Only
- PCIe kernel driver (m2sdr.ko)
- Device firmware (FPGA bitstream)
- SoapySDR plugins
- GNU Radio/GQRX (for applications)

### Both Build & Runtime
- Python 3.7+
- GCC/libc
- Kernel headers
- libsoapysdr
- libm/libsndfile/libsamplerate

## Version Constraints

| Component | Minimum | Tested | Recommended |
|-----------|---------|--------|-------------|
| Python | 3.7 | 3.8+ | 3.10+ |
| Kernel | 5.x | 5.15+ | Recent stable |
| Vivado | 2020.x | 2022.1+ | Latest |
| GCC | 5.x | 7+ | 11+ |
| CMake | 3.16 | 3.20+ | 3.24+ |
| SoapySDR | 0.2.1 | - | Latest |
| LiteX | - | Current | Current |
| Migen | - | Current | Current |

## Hardware/OS Requirements

### Minimum PC/Server
- x86_64 architecture
- PCIe M.2 slot (Gen2+)
- 8GB RAM (for Vivado)
- 50GB disk (for Vivado + project)
- Linux kernel 5.15+

### ARM Systems Tested
- Raspberry Pi 5 (with M.2 hat)
  - PCIe 1x support via GPIO controller
  - Requires DTB overlay configuration
  
- OrangePI 5 Max
  - Native M.2 slot
  - Rockchip platform (Ubuntu 24.04)
  
- NVIDIA Jetson
  - Native PCIe support
  - Requires IOMMU tuning

## System Configuration

### Essential Kernel Parameters
```
# For x86/Intel
iommu=pt  # PCIe Passthrough IOMMU
intel_iommu=on

# For x86/AMD
amd_iommu=on

# For ARM (Jetson)
arm-smmu configuration via DTB
iommu.passthrough=1

# PCIe optimization
pci=noaer  # Disable PCIe error reporting
```

### Udev Rules
```
# Created by installer
/etc/udev/rules.d/99-m2sdr.rules
KERNEL=="m2sdr*", MODE="0666"
```

### DKMS Configuration
```
# Automatic kernel module rebuild on updates
/etc/dkms/dkms.conf
```

## Special Dependencies by Feature

### PCIe Communication (Default)
- `litepcie` kernel driver
- DMA-capable PCIe controller
- liblitepcie (user-space)
- IOMMU passthrough mode

### Ethernet Communication
- `liteeth` gateware integration
- SFP cage on Acorn Baseboard
- 1000BaseX or 2500BaseX PHY
- UDP/IP network stack

### SATA Storage
- `litesata` gateware integration
- SATA PHY in Artix-7
- SATA controller in SoC
- Linux SATA driver support

### White Rabbit Timing
- Ethernet PHY (SFP)
- WR PTP master clock
- DMTD (Digitally Mixed-Down Tag) MMCM
- Precision timing calibration

### GPIO Support
- GPIO IO pads
- DDR I/O buffer control
- I/O standard matching (LVCMOS33/25)

## License Considerations

| Software | License | Cost | Required |
|----------|---------|------|----------|
| LiteX | BSD-2-Clause | Free | Y |
| Migen | BSD-2-Clause | Free | Y |
| LitePCIe | BSD-2-Clause | Free | Y |
| LiteEth | BSD-2-Clause | Free | O |
| Vivado | Xilinx (WebPACK free) | $0 for Artix-7 | Y |
| GCC | GPL-3 | Free | Y |
| SoapySDR | Boost 1.0 | Free | O |
| GNU Radio | GPL-3 | Free | O |
| GQRX | GPL-3 | Free | O |

## Troubleshooting Common Dependency Issues

### Missing Vivado Tools
- Install Vivado WebPACK for Artix-7
- Set PATH to vivado/bin
- Verify with: `vivado -version`

### Kernel Module Compilation Fails
- Install linux-headers: `sudo apt install linux-headers-$(uname -r)`
- Ensure kernel development files match running kernel
- Check gcc version compatibility

### IOMMU/DMA Issues on x86
- Add `iommu=pt` to GRUB_CMDLINE_LINUX
- Reboot and verify: `dmesg | grep -i iommu`
- Or use `intel_iommu=off` if stability issues

### SoapySDR Not Found
- Install libsoapysdr-dev
- Rebuild CMake cache: `rm -rf build && mkdir build`
- Verify: `SoapySDRUtil --info`

### Cross-Compilation for ARM
- Set CROSS_COMPILE=aarch64-linux-gnu-
- Install ARM toolchain: `sudo apt install gcc-aarch64-linux-gnu`
- Build with: `make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-`

## Dependency File Locations

```
/home/user/litex_m2sdr/
├─ setup.py (Python metadata, install_requires="litex")
├─ litex_m2sdr.py (Main build script, imports LiteX)
├─ litex_m2sdr_platform.py (Platform definition)
├─ litex_m2sdr/software/
│  ├─ build.py (Build orchestration script)
│  ├─ user/
│  │  ├─ Makefile (C compiler flags, link libraries)
│  │  ├─ ad9361/ (AD9361 driver source)
│  │  ├─ liblitepcie/ (PCIe library)
│  │  ├─ libm2sdr/ (M2SDR library)
│  │  └─ libliteeth/ (Ethernet library)
│  ├─ kernel/
│  │  └─ Makefile (Kernel module build)
│  └─ soapysdr/
│     ├─ CMakeLists.txt (SoapySDR driver build)
│     └─ test_*.py (Optional test utilities)
└─ doc/
   ├─ hosts/ (Platform-specific instructions)
   └─ */ (Schematic PDFs, reference docs)
```

# LiteX M2SDR Project - Comprehensive Dependency Analysis

## 1. LiteX Framework Dependencies

### Core LiteX Components
The project depends on several interconnected LiteX modules:

**Primary Framework:**
- `litex` - Main HDL/SoC framework for FPGA development
  - `litex.gen` - HDL generation layer
  - `litex.build.*` - Build system for FPGA synthesis
  - `litex.soc.integration.*` - SoC integration components
  - `litex.soc.interconnect.*` - Bus interconnects (CSR, Stream)
  - `litex.soc.cores.*` - Reusable cores (Clock, LED, ICAP, XADC, DNA, GPIO, SPI Flash)

**Specialized LiteX Modules:**
- `litepcie` - PCIe communication framework
  - PHY, DMA, Wishbone frontend
  - PTM (Precision Time Measurement) support
  
- `liteeth` - Ethernet communication framework
  - 1000BaseX/2500BaseX PHY support
  - UDP/IP hardware stack
  
- `litesata` - SATA storage framework
  - SATA PHY support (Gen1/2/3)
  
- `litescope` - Logic analyzer framework
  - For debugging and analysis

**Base Dependency:**
- `migen` - Python-based HDL framework (underlying LiteX)

## 2. Python Package Requirements

### Runtime Python Version
- **Python 3.7+** (specified in setup.py: `python_requires = "~=3.7"`)
  - Tested with Python 3.x (implicit from #!/usr/bin/env python3)

### Python Build Dependencies
From setup.py:
- `setuptools` - Package installation framework
- `find_packages()` - Python package discovery

### Python Runtime Libraries
- `argparse` - Command-line argument parsing (stdlib)
- `subprocess` - Process execution (stdlib)
- `os` - OS operations (stdlib)
- `time` - Time operations (stdlib)
- `threading` - Threading support (stdlib)

### Optional Test/GUI Dependencies
- `dearpygui` - Optional GUI framework for test dashboard
- `numpy` - Optional, for Python tools (mentioned in docs)

## 3. External Libraries and Tools

### AD9361 RFIC Integration
**AD9361 Software Library (Analog Devices):**
- Custom integrated AD9361 driver code in C:
  - `ad9361.c` (230KB) - Core driver implementation
  - `ad9361_api.c` - API layer
  - `ad9361_conv.c` - Conversion utilities
  - `util.c` - Utilities
  - Associated headers (.h files)

**Features Supported:**
- SPI control interface
- TX/RX configuration
- AGC (Automatic Gain Control)
- PRBS (Pseudo-Random Binary Sequence) generation/checking
- Bitmode configuration
- Configuration profiles

### Clock/Timing Components
- **SI5351 Clock Generator** - I2C-based programmable oscillator
  - Dual variants: SI5351B (VCXO) and SI5351C (flexible clocking)
  
### System Libraries
**User-space libraries (C):**
- `liblitepcie` - PCIe communication library
  - DMA operations
  - Helper functions
  
- `libliteeth` - Ethernet library
  - Etherbone protocol implementation
  - UDP communication
  
- `libm2sdr` - M2SDR-specific library
  - SI5351 I2C control
  - AD9361 SPI control
  - Flash management
  
- Standard C library (`libc`, `libm`)
- Standard SDR library (`libsndfile`, `libsamplerate`) - For FM radio utilities

## 4. Toolchain Requirements

### FPGA Synthesis Toolchain
**Xilinx Vivado (Required for FPGA Build)**
- Target: Xilinx Artix-7 XC7A200T FPGA (BGA 484-3)
- Build system uses: Vivado tcl/scripting
- Platform implementation: `litex.build.xilinx.Xilinx7SeriesPlatform`
- Bitstream generation with specific constraints

**LiteX Specific Toolchain Integration:**
- OpenFPGALoader (optional) - For bit-banging FPGA programming
- Custom toolchain commands for Vivado:
  - Pre-placement commands (timing constraints)
  - Additional commands (bitstream generation)

### Linux Build Tools (C/C++)
- `build-essential` - GCC compiler, make, binutils
- `cmake` - C/C++ build system
- `gcc` (with cross-compile support via CROSS_COMPILE variable)
- `ar` (archiver for static libraries)
- Standard make utilities

### Linux Kernel Development
- Kernel headers (`linux-headers-*`)
- Kernel build system (for module compilation)
- DKMS framework (for driver auto-rebuild)

### Optional Synthesis Tools
- `vivadohls` - High-Level Synthesis (if custom IP generation needed)

## 5. Runtime Dependencies

### Operating System
- **Linux** (primary support)
  - Ubuntu 22.04+ or equivalent
  - Raspberry Pi OS (ARM64)
  - Ubuntu on ARM (OrangePI 5 Max, Jetson)
  - Fedora/Arch Linux (with package manager equivalents)

### Linux Kernel Features
- PCIe support with:
  - IOMMU support (Intel/ARM)
  - Proper configuration for device passthrough
  - Dynamic reloading capability

### System Libraries
- glibc (C runtime)
- libm (math library)
- libsndfile (WAV file I/O)
- libsamplerate (sample rate conversion)

### Hardware I/O
- `/sys/bus/pci/` interface for PCIe management
- `/sys/kernel/debug/` for kernel debugging (optional)
- JTAG/FPGA programming interfaces (for development)

### PCIe Driver Stack
- LitePCIe kernel module (`m2sdr.ko`)
- Proper udev rules for device access
- DMA capable hardware (PCIe with DMA support)

## 6. Optional Dependencies

### SDR Software Integration
- **SoapySDR** (v0.2.1+) - Universal SDR abstraction layer
  - Enables compatibility with:
    - GNU Radio
    - GQRX
    - CubicSDR
    - Other SoapySDR-compatible applications

### Communication Interfaces
- **Etherbone** - Remote debugging protocol
  - Optional UDP-based control path
  - Alternative to PCIe for control

### Test/Development Tools
- `git` - Version control
- `lspci` - PCIe device enumeration
- `ssh` - Remote access for embedded boards
- `python3-numpy` - For Python utilities (mentioned in docs)

### GUI/Visualization (Optional)
- `dearpygui` - For dashboard GUI
- `gnuradio` and `gnuradio-dev` - For GNU Radio integration
- `gqrx-sdr` - For spectrum visualization

### Debugging Tools
- LiteX server (`litex_server`)
- OpenOCD - JTAG debugging
- LiteScope - Logic analyzer

## 7. Dependency Management Strategy

### Package Management Approach
1. **Monolithic Repository**: All core dependencies are git-based
   - LiteX ecosystem lives in separate repos
   - No lock files (pip requirements.txt style)
   - No version pinning in setup.py
   
2. **Build System Orchestration**:
   - Makefile-based for C/C++ builds
   - CMake for SoapySDR driver
   - Python build.py script orchestrating build steps
   - Bash shell commands for deployment

3. **Installation Strategy**:
   - Kernel module: via `make install`
   - User utilities: via `make install PREFIX=<path>`
   - SoapySDR driver: via `cmake install`
   - Python packages: pip install litex (external)

### Conditional Dependencies
The project uses feature flags for optional components:
- `--with-pcie` - Enables PCIe communication
- `--with-eth` - Enables Ethernet (with optional 1000BaseX/2500BaseX)
- `--with-sata` - Enables SATA storage
- `--with-gpio` - Enables GPIO support
- `--with-white-rabbit` - Enables White Rabbit timing synchronization
- `--with-pcie-ptm` - Enables PCIe Precision Time Measurement
- `--with-jtagbone` - Enables JTAG debugging

### Interface Selection
The build system supports two control/data paths:
1. `USE_LITEPCIE` (default) - DMA-based via PCIe
2. `USE_LITEETH` - Etherbone over Ethernet

Different binaries are built based on interface choice.

### Platform Support
- Host-agnostic design for ARM/x86 Linux
- Cross-compilation support via `CROSS_COMPILE` variable
- Platform-specific instructions for:
  - x86/PC (Intel IOMMU configuration)
  - ARM (NVIDIA Jetson, OrangePI, Raspberry Pi)
  - Kernel version compatibility handling

### Development vs. Production
- Development: Full toolchain including Vivado, LiteX installation
- User: Pre-built binaries and SoapySDR driver only
- Embedded targets: Kernel driver built locally on ARM systems

## 8. Key Dependency Relationships

### Build Time
```
┌─ Vivado (FPGA synthesis)
│  ├─ Artix-7 device libraries
│  └─ Timing constraint processing
│
├─ LiteX ecosystem
│  ├─ Migen (HDL)
│  ├─ LitePCIe (PCIe PHY/DMA)
│  ├─ LiteEth (Ethernet)
│  ├─ LiteSATA (SATA)
│  └─ LiteScope (Debug)
│
└─ Build utilities (make, cmake, gcc)
```

### Runtime (PCIe)
```
┌─ Linux Kernel
│  ├─ PCIe driver (m2sdr.ko)
│  └─ IOMMU/DMA framework
│
├─ User-space libraries
│  ├─ liblitepcie (DMA control)
│  ├─ libm2sdr (RF control)
│  └─ libad9361 (RFIC driver)
│
├─ SoapySDR (optional)
│  └─ Application layer
│
└─ Application
   ├─ GNU Radio
   ├─ GQRX
   └─ Custom tools
```

### Runtime (Ethernet Alternative)
```
┌─ Linux Kernel (Ethernet stack)
│
├─ User-space libraries
│  ├─ libliteeth (Etherbone)
│  ├─ libm2sdr (RF control)
│  └─ libad9361 (RFIC driver)
│
└─ Network-based applications
```

## 9. Special Considerations

### Vivado License
- Required for FPGA synthesis
- WebPACK license (free for Artix-7) available

### Kernel Version Compatibility
- Tested with recent kernel versions (5.x+)
- DKMS-based auto-recompilation on kernel updates

### DMA/IOMMU Requirements
- Proper IOMMU mode selection crucial for stability
  - x86: `iommu=pt` or `intel_iommu=off`
  - ARM: SMMU configuration

### Hardware Requirements
- M.2 2280 form factor slot (or carrier board)
- PCIe Gen2+ for full bandwidth
- Suitable power supply for FPGA+RFIC

## 10. Summary Statistics

- **Core Python Dependencies**: 1 (litex)
- **LiteX Sub-packages**: 5 (litepcie, liteeth, litesata, litescope, migen)
- **C Libraries Built Internally**: 3 (liblitepcie, libliteeth, libm2sdr)
- **AD9361 Driver Files**: 9 C/H files
- **External Tools Required**: 3+ (Vivado, gcc/make, cmake)
- **Optional SDR Frameworks**: 1+ (SoapySDR)
- **Platform Variants Supported**: 3 (M.2 slot, Acorn Baseboard, Ethernet)
- **Communication Interfaces**: 2 primary (PCIe, Ethernet), 2 optional (SATA, White Rabbit)

