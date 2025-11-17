# LiteX M2SDR - Comprehensive Build System Analysis

## Executive Summary
The LiteX M2SDR project implements a multi-layer build system spanning gateware (FPGA), kernel drivers, user-space utilities, and Python package management. The system uses Vivado for synthesis, Make for C compilation, CMake for SoapySDR driver, and Python orchestration for the complete build pipeline.

---

## 1. GATEWARE BUILD FLOW (Vivado/Synthesis)

### 1.1 Overview
- **Platform**: Xilinx 7-Series (Artix-7 XC7A200T FPGA)
- **HDL Language**: Python-based (Migen/LiteX) - generates Verilog/VHDL
- **Synthesis Tool**: Vivado (proprietary Xilinx toolchain)
- **Entry Point**: `./litex_m2sdr.py`

### 1.2 Build Process Flow
```
litex_m2sdr.py
├── Arguments Parsing (--build, --variant, features)
├── BaseSoC Instantiation
│   ├── Platform Configuration (Xilinx7SeriesPlatform)
│   ├── CRG (Clock & Reset Generation)
│   ├── PCIe Core (LitePCIeWishboneSlave)
│   ├── Ethernet (LiteEth - optional)
│   ├── SATA (LiteSATA - optional)
│   ├── Specialized Modules
│   │   ├── SI5351 Clock Generator
│   │   ├── AD9361 RFIC Core
│   │   ├── Time Generator
│   │   ├── PPS Generator
│   │   └── GPIO/Header
│   └── LiteScope Analyzer (optional probes)
├── Builder Instantiation
│   └── builder.build(run=args.build)
└── Output Generation
    ├── .bit (FPGA Bitstream)
    ├── .bin (SPI Flash Binary)
    ├── .v (Verilog - intermediate)
    └── CSR Headers (csr.h, soc.h, mem.h)
```

### 1.3 Platform Definition
**File**: `litex_m2sdr_platform.py`

Key configuration:
```python
class Platform(Xilinx7SeriesPlatform):
    device = "xc7a200tsbg484-3"
    toolchain = "vivado"
    image_size = 0x00800000  # 8MB
    
    bitstream_commands = [
        # Vivado configuration commands
        "set_property BITSTREAM.CONFIG.UNUSEDPIN Pulldown [current_design]"
        "set_property BITSTREAM.CONFIG.SPI_BUSWIDTH 4 [current_design]"
        "set_property BITSTREAM.CONFIG.CONFIGRATE 33 [current_design]"
        "set_property BITSTREAM.GENERAL.COMPRESS TRUE [current_design]"
        # ... more configuration
    ]
    
    additional_commands = [
        # Generate .bin for SPI Flash
        "write_cfgmem -force -format bin -interface spix4 ..."
        # Multiboot images
        "write_bitstream -force {build_name}_operational.bit"
        "write_bitstream -force {build_name}_fallback.bit"
    ]
```

### 1.4 Gateware Components
Located in `litex_m2sdr/gateware/`:
- **capability.py**: Device capability register
- **si5351.py**: Clock generator control
- **ad9361/core.py**: RF IC integration
- **qpll.py**: Shared QPLL for PCIe/Ethernet/SATA
- **time.py**: Time generator
- **pps.py**: Pulse-per-second generator
- **header.py**: TX/RX header management
- **measurement.py**: Clock measurement
- **gpio.py**: GPIO handling
- **ad9361/**: Submodule for AD9361 PHY layer

### 1.5 Build Variants
Controlled by command-line arguments:
```bash
./litex_m2sdr.py --variant m2|baseboard \
                  --with-pcie [--pcie-lanes=1|2|4] [--pcie-gen=1|2] \
                  --with-eth [--eth-phy=1000basex|2500basex] \
                  --with-sata [--sata-gen=1|2|3] \
                  --with-white-rabbit [--wr-sfp=0|1] \
                  --with-gpio \
                  --build
```

### 1.6 Output Directory Structure
```
build/litex_m2sdr_<variant>_<features>/
├── gateware/
│   ├── litex_m2sdr.v (synthesized Verilog)
│   ├── litex_m2sdr.bit (FPGA bitstream)
│   ├── litex_m2sdr.bin (SPI Flash image)
│   ├── litex_m2sdr_operational.bit (multiboot)
│   ├── litex_m2sdr_operational.bin
│   ├── litex_m2sdr_fallback.bit
│   └── litex_m2sdr_fallback.bin
├── software/
│   └── kernel/
│       ├── csr.h (CSR register definitions)
│       ├── soc.h (SoC configuration)
│       └── mem.h (Memory layout)
└── build.log (build transcript)
```

### 1.7 Gateware Dependencies
- **Python 3.7+**
- **Migen**: HDL generation framework
- **LiteX**: SoC integration framework
- **LitePCIe**: PCIe core
- **LiteEth**: Ethernet core
- **LiteSATA**: SATA core
- **LiteScope**: Logic analyzer
- **Vivado 2019.2+**: (proprietary Xilinx toolchain)

---

## 2. SOFTWARE COMPILATION (C/C++)

### 2.1 Overall Build Architecture
```
litex_m2sdr/software/
├── build.py (main orchestrator)
├── kernel/ (Linux kernel module - Make)
├── user/ (user-space utilities - Make)
└── soapysdr/ (SoapySDR driver - CMake)
```

### 2.2 Kernel Module Build

**File**: `software/kernel/Makefile`

```makefile
KERNEL_VERSION := $(shell uname -r)
KERNEL_PATH ?= /lib/modules/$(KERNEL_VERSION)/build

obj-m = m2sdr.o
m2sdr-objs = main.o liteuart.o litesata.o

# Build command
make -C $(KERNEL_PATH) M=$(shell pwd) modules

# Installation
sudo make modules_install
```

**Kernel Module Components**:
- **main.c** (54KB): Main driver logic
  - PCIe device initialization
  - DMA management
  - Memory mapping
  - File operations
- **liteuart.c** (13KB): UART communication layer
- **litesata.c** (17KB): SATA support
- **Configuration Headers**:
  - `csr.h`: Control/Status Register map
  - `litepcie.h`: PCIe definitions
  - `soc.h`, `mem.h`: Device layout

**Build Flags**:
```makefile
LITESATA_FORCE_POLLING ?= 1
ccflags-y += -DLITESATA_FORCE_POLLING
```

**Installation Steps**:
```bash
make -C kernel clean all
sudo make -C kernel install
# Auto-load on boot
echo m2sdr | sudo tee /etc/modules-load.d/m2sdr.conf
# udev permissions
echo 'KERNEL=="m2sdr*", MODE="0666"' | sudo tee /etc/udev/rules.d/99-m2sdr.rules
```

### 2.3 User-Space Utilities Build

**File**: `software/user/Makefile`

**Compiler Setup**:
```makefile
PREFIX ?= /usr/local
CC = $(CROSS_COMPILE)gcc
AR = ar
CFLAGS = -O2 -Wall -g -I../kernel -Ilibliteeth -Iliblitepcie -Ilibm2sdr -Iad9361 -MMD -fPIC
CFLAGS += -D$(INTERFACE)
```

**Interface Selection**:
```makefile
INTERFACE ?= USE_LITEPCIE  # or USE_LITEETH

# PCIe interface (default)
ifeq ($(INTERFACE),USE_LITEPCIE)
  BINARIES := m2sdr_util m2sdr_rf m2sdr_gen m2sdr_play m2sdr_record m2sdr_gpio m2sdr_fm_tx m2sdr_fm_rx
endif

# Ethernet interface
ifeq ($(INTERFACE),USE_LITEETH)
  BINARIES := m2sdr_util m2sdr_rf m2sdr_gpio m2sdr_play m2sdr_record
endif
```

**Libraries Built**:
```makefile
# Static library compilation
liblitepcie/liblitepcie.a: liblitepcie/litepcie_dma.o liblitepcie/litepcie_helpers.o
	$(AR) rcs $@ $+
	ranlib $@

libm2sdr/libm2sdr.a: libm2sdr/m2sdr_si5351_i2c.o libm2sdr/m2sdr_ad9361_spi.o libm2sdr/m2sdr_flash.o
	$(AR) rcs $@ $+
	ranlib $@

ad9361/libad9361_m2sdr.a: ad9361/ad9361_api.o ad9361/ad9361_conv.o ad9361/ad9361.o ad9361/util.o
	$(AR) rcs $@ $+
	ranlib $@
```

**Utilities Built**:
1. **m2sdr_util**: Board management (info, DMA test, clock test, flash ops)
2. **m2sdr_rf**: RF configuration (AD9361 setup)
3. **m2sdr_gen**: Signal generation (PCIe only)
4. **m2sdr_play**: Transmit samples from file (both interfaces)
5. **m2sdr_record**: Receive samples to file (both interfaces)
6. **m2sdr_gpio**: GPIO control
7. **m2sdr_fm_tx**: FM transmitter (PCIe only, requires libsndfile)
8. **m2sdr_fm_rx**: FM receiver (PCIe only, requires libsndfile)

**Library Components**:
- **liblitepcie/**: LitePCIe DMA and helper functions
- **libliteeth/**: Etherbone and UDP support
- **libm2sdr/**: 
  - `m2sdr_si5351_i2c.c`: I2C control for SI5351 clock generator
  - `m2sdr_ad9361_spi.c`: SPI control for AD9361
  - `m2sdr_flash.c`: SPI Flash operations
- **ad9361/**: Analog Devices AD9361 driver adaptation
  - `ad9361_api.c`: High-level API
  - `ad9361_conv.c`: Conversion functions
  - `ad9361.c`: Low-level register control
  - `util.c`: Utility functions

**Build Rules**:
```makefile
%.o: %.c
	$(CC) -c $(CFLAGS) -o $@ $<

m2sdr_util: liblitepcie/liblitepcie.a libm2sdr/libm2sdr.a m2sdr_util.o
	$(CC) $(LDFLAGS) -o $@ $^ -Lliblitepcie -Llibm2sdr -llitepcie -lm2sdr -lm
```

### 2.4 Build Dependencies (C/C++)
- **build-essential**: GCC, make, binutils
- **linux-headers**: Kernel development files
- **libsndfile1-dev**: Audio file I/O (for m2sdr_fm_*)
- **libsamplerate0-dev**: Audio resampling (for m2sdr_fm_*)
- **CROSS_COMPILE** support: For ARM systems

### 2.5 Installation
```bash
# User utilities
make -C user PREFIX=/usr/local install

# Development headers and libraries
make -C user PREFIX=/usr/local install_dev
# Installs to:
# /usr/local/bin/m2sdr_*
# /usr/local/lib/lib*.a
# /usr/local/include/litex_m2sdr/
```

---

## 3. PYTHON PACKAGE BUILD

### 3.1 Setup Configuration
**File**: `setup.py`

```python
setup(
    name = "litex_m2sdr",
    description = "LiteX M2 SDR",
    author = "Enjoy-Digital",
    url = "http://enjoy-digital.fr",
    download_url = "https://github.com/enjoy-digital/litex_m2sdr",
    license = "BSD",
    python_requires = "~=3.7",
    install_requires = ["litex"],
    packages = find_packages(exclude=['test*']),
    py_modules = ['litex_m2sdr_platform'],
)
```

### 3.2 Package Structure
```
litex_m2sdr/
├── __init__.py (imports Platform)
├── gateware/
│   ├── __init__.py
│   ├── capability.py
│   ├── si5351.py
│   ├── qpll.py
│   ├── time.py
│   ├── pps.py
│   ├── header.py
│   ├── measurement.py
│   ├── gpio.py
│   └── ad9361/
│       ├── __init__.py
│       ├── core.py
│       ├── phy.py
│       ├── spi.py
│       ├── agc.py
│       ├── bitmode.py
│       ├── prbs.py
│       └── ... (other modules)
└── software/
    ├── __init__.py
    ├── build.py
    ├── flash.py
    ├── rescan.py
    ├── autotest.py
    ├── kernel/
    ├── user/
    ├── soapysdr/
    └── gnuradio/
```

### 3.3 Installation Methods
```bash
# Via pip
pip install .

# Development mode
pip install -e .

# From PyPI (when published)
pip install litex_m2sdr
```

### 3.4 Dependencies
- **LiteX**: Core HDL/SoC framework
- **Migen**: Hardware description
- **LitePCIe**: PCIe support
- **LiteEth**: Ethernet support
- **LiteSATA**: SATA support (optional)
- **litex_wr_nic**: White Rabbit support (optional)

---

## 4. SOAPYSDR MODULE COMPILATION

### 4.1 Build System
**File**: `software/soapysdr/CMakeLists.txt`

Uses **CMake 3.16+** for building

### 4.2 CMake Configuration
```cmake
cmake_minimum_required(VERSION 3.16)
project(SoapySDRLiteXM2SDR CXX C)
set(CMAKE_CXX_STANDARD 17)

# Feature toggles
option(USE_LITEETH "Uses Ethernet interface for control and streaming" OFF)
```

### 4.3 Dependency Discovery
CMake finds and validates:
1. **LitePCIe Headers** (kernel and user):
   - `litepcie.h`
   - `liblitepcie.h`
   - Library: `liblitepcie`

2. **LiteEth Headers**:
   - `etherbone.h`

3. **User Library**:
   - `m2sdr_config.h`
   - Library: `libm2sdr`

4. **AD9361 Headers**:
   - `ad9361/ad9361.h`

5. **SoapySDR**:
   - Version 0.2.1+
   - Provides `SOAPY_SDR_MODULE_UTIL` macro

### 4.4 Source Files Compiled
```cmake
LITEXM2SDR_SOURCE
├── C++ Files
│   ├── LiteXM2SDRDevice.cpp (42KB - main device implementation)
│   ├── LiteXM2SDRStreaming.cpp (41KB - streaming interface)
│   └── LiteXM2SDRRegistration.cpp (registration with SoapySDR)
├── C Files (AD9361 driver)
│   ├── ad9361/ad9361_api.c
│   ├── ad9361/ad9361.c
│   ├── ad9361/ad9361_conv.c
│   └── ad9361/util.c
└── C Files (Ethernet support)
    ├── libliteeth/etherbone.c
    └── libliteeth/liteeth_udp.c
```

### 4.5 Module Compilation
```cmake
SOAPY_SDR_MODULE_UTIL(
    TARGET SoapyLiteXM2SDR
    SOURCES LiteXM2SDRDevice.cpp LiteXM2SDRStreaming.cpp LiteXM2SDRRegistration.cpp
    LIBRARIES ${LIBM2SDR_LIBRARY} ${LITEPCIE_LIBRARY} m
)

# Compiler warnings suppression
target_compile_options(SoapyLiteXM2SDR PRIVATE
    -Wno-sign-compare
    -Wno-implicit-fallthrough
    -Wno-maybe-uninitialized
    -Wno-unused-parameter
)
```

### 4.6 Build & Install
```bash
cd software/soapysdr
mkdir build
cd build
cmake ../ -DCMAKE_INSTALL_PREFIX=/usr -DUSE_LITEETH=OFF
make clean all
sudo make install
```

Output: `/usr/lib/x86_64-linux-gnu/SoapySDR/modules/libSoapyLiteXM2SDR.so`

### 4.7 Interface Selection at Build Time
```cmake
if(USE_LITEETH)
    add_definitions(-DUSE_LITEPCIE=0 -DUSE_LITEETH=1)
else()
    add_definitions(-DUSE_LITEPCIE=1 -DUSE_LITEETH=0)
endif()
```

---

## 5. KERNEL MODULE BUILD

### 5.1 Architecture
The kernel module is built using the Linux kernel build system (Kbuild).

**Module Name**: `m2sdr.ko`

### 5.2 Build Configuration
```makefile
KERNEL_VERSION := $(shell uname -r)
KERNEL_PATH ?= /lib/modules/$(KERNEL_VERSION)/build

# Module definition
obj-m = m2sdr.o
m2sdr-objs = main.o liteuart.o litesata.o

# Optional feature flags
LITESATA_FORCE_POLLING ?= 1
ifneq ($(strip $(LITESATA_FORCE_POLLING)),0)
    ccflags-y += -DLITESATA_FORCE_POLLING
endif
```

### 5.3 Source Files
- **main.c** (54KB): 
  - PCIe device driver core
  - DMA initialization and management
  - MMAP memory regions
  - IRQ handling
  - Character device interface
  
- **liteuart.c** (13KB):
  - UART communication protocol
  - Packet serialization

- **litesata.c** (17KB):
  - SATA PHY interface
  - Block device abstraction

### 5.4 Dependencies
Include files (auto-generated from gateware):
- `csr.h`: Register definitions
- `litepcie.h`: PCIe interface definitions
- `config.h`: Configuration parameters
- `soc.h`: SoC memory layout
- `litex.h`: LiteX utilities

### 5.5 Build & Installation
```bash
# Build
make -C kernel clean all
# Output: kernel/m2sdr.ko

# Install
sudo make -C kernel modules_install
# Installed to: /lib/modules/<KERNEL_VERSION>/updates/m2sdr.ko

# Auto-load configuration
echo m2sdr | sudo tee /etc/modules-load.d/m2sdr.conf

# udev permissions
echo 'KERNEL=="m2sdr*", MODE="0666"' | sudo tee /etc/udev/rules.d/99-m2sdr.rules

# Manual load (without reboot)
sudo insmod m2sdr.ko

# Check status
lsmod | grep m2sdr
dmesg | tail -20
```

### 5.6 Device Interface
Device files created: `/dev/m2sdr*`
- Provides mmap() for register/memory access
- Supports ioctl() for device control
- Manages DMA operations
- Handles MSI-X interrupts

---

## 6. DEPENDENCIES AND TOOLCHAIN REQUIREMENTS

### 6.1 Python Dependencies (Gateware Build)
```python
# Core HDL Framework
- migen          # Hardware description (Python-based)
- litex          # SoC integration framework

# Specialized Cores
- litepcie       # PCIe controller
- liteeth        # Ethernet (1G/2.5G)
- litesata       # SATA controller
- litescope      # Logic analyzer
- litex_wr_nic   # White Rabbit support (optional)

# Python Version: >= 3.7
```

### 6.2 C/C++ Build Tools (Linux)
```bash
# Ubuntu/Debian
sudo apt install build-essential cmake gcc g++ make binutils
sudo apt install linux-headers-$(uname -r)

# For audio utilities (m2sdr_fm_*)
sudo apt install libsndfile1-dev libsamplerate0-dev

# For SoapySDR driver
sudo apt install libsoapysdr-dev libsoapysdr0.8

# Optional: cross-compilation
sudo apt install arm-linux-gnueabihf-gcc  # ARM v7
sudo apt install aarch64-linux-gnu-gcc    # ARM v8 (Jetson, Pi 5)
```

### 6.3 FPGA Synthesis Tools
```
Vivado Design Suite 2019.2 or later
├── Vivado HLS (optional)
├── Vivado Simulator
└── Xilinx Platform Cable / JTAG programmer
```

**License Requirements**:
- Vivado WebPACK (free for selected Artix-7 devices including XC7A200T)
- or Vivado Design Suite (paid license)

### 6.4 Programming Hardware
- **JTAG Programmer**: 
  - Digilent HS2 (Digilent Cable)
  - FTDI FT2232 / FT4232 (OpenFPGALoader compatible)
  - Via OpenFPGALoader abstraction

### 6.5 Cross-Compilation Support
```bash
# For ARM targets (Jetson, Raspberry Pi, OrangePi, etc.)
export CROSS_COMPILE=aarch64-linux-gnu-
make -C software/user clean INTERFACE=USE_LITEPCIE all
```

### 6.6 System Requirements
| Component | Requirement |
|-----------|-------------|
| Python | 3.7+ |
| GCC | 7.0+ |
| CMake | 3.16+ |
| Make | GNU Make 4.0+ |
| Linux Kernel | 4.0+ (for PCIe/DMA support) |
| Vivado | 2019.2+ (gateware build only) |
| RAM | 8GB+ (Vivado synthesis) |
| Disk Space | 50GB+ (Vivado + build artifacts) |

---

## 7. CROSS-PLATFORM SUPPORT

### 7.1 Host Platform Support
The project is **Linux-native only** for host systems.

**Tested Platforms**:
- x86_64 (Intel, AMD)
- ARM (NVIDIA Jetson, Raspberry Pi 5, OrangePi 5 Max)
- ARM64 (aarch64)

**Gateware Build**:
- Requires Vivado (Windows/Linux/macOS supported by Xilinx)
- Build tested on: Linux x86_64

**Kernel Module**:
- Linux only (cannot build on Windows/macOS)
- Requires kernel headers matching running kernel
- Supports modular kernel builds

**User-Space Tools**:
- Cross-compilation possible with `CROSS_COMPILE=` variable
- ARM targets supported via GNU cross-toolchain

### 7.2 IOMMU Configuration (Platform-Specific)
```bash
# x86/Intel
Add to /etc/default/grub:
GRUB_CMDLINE_LINUX="iommu=pt"

# x86/AMD (if issues)
GRUB_CMDLINE_LINUX="iommu=pt"

# ARM (Jetson/Orin)
Edit /boot/extlinux/extlinux.conf:
APPEND ... iommu.passthrough=1 arm-smmu.disable=1

# Special case: Intel 11th Gen+
If kernel panic "Corrupted page table":
GRUB_CMDLINE_LINUX="intel_iommu=off"
```

### 7.3 Board Mounting Variants
```
┌─ M.2 Slot (Direct)
├─ PCIe M2 Carrier (with multiple slots)
└─ LiteX Acorn Baseboard Mini
    ├─ PCIe x1 (reduced lanes)
    ├─ Ethernet 1000BaseX/2.5GBaseX
    └─ SATA support
```

**Build variants for each configuration**:
```bash
# M.2 Direct (PCIe only)
./litex_m2sdr.py --variant=m2 --with-pcie --pcie-lanes=4 --build

# Acorn Baseboard (Ethernet)
./litex_m2sdr.py --variant=baseboard --with-eth --with-sata --build
```

### 7.4 Linux Distribution Support
**Primary (Tested)**:
- Ubuntu 20.04 LTS / 22.04 LTS
- Debian Bullseye / Bookworm

**Secondary (Platform-Specific)**:
- Fedora (dnf for packages)
- Arch Linux (pacman for packages)
- Raspberry Pi OS (Debian-based)
- NVIDIA JetPack (Ubuntu-based)
- OrangePi Linux (custom kernel)

### 7.5 Software Compatibility
```
┌─ SoapySDR Devices
├─ GNU Radio Companion (via SoapySDR)
├─ CubicSDR (via SoapySDR)
├─ GQRX (via SoapySDR)
└─ Custom Applications (via libm2sdr C API)
```

---

## 8. BUILD ORCHESTRATION

### 8.1 Main Build Script
**File**: `software/build.py`

```python
#!/usr/bin/env python3

def main():
    parser.add_argument("--interface", choices=["litepcie", "liteeth"])
    
    # Kernel compilation (PCIe only)
    if args.interface == "litepcie":
        run_command("cd kernel && make clean all")
    
    # User utilities compilation
    run_command(f"cd user && make clean INTERFACE={interface} all")
    
    # SoapySDR driver compilation
    build_driver("soapysdr", f"-DCMAKE_INSTALL_PREFIX=/usr {flags}")
```

### 8.2 Complete Build Flow
```bash
# 1. Gateware Build (optional - if FPGA changes)
./litex_m2sdr.py --variant=m2 --with-pcie --build

# 2. Software Build
cd software
./build.py --interface=litepcie

# 3. Load/Flash Gateware
./litex_m2sdr.py --load  # JTAG load (runtime)
./litex_m2sdr.py --flash # Flash to SPI (permanent)

# 4. Load Kernel Module
cd kernel
sudo make install
sudo insmod m2sdr.ko

# 5. Test Installation
SoapySDRUtil --probe="driver=LiteXM2SDR"
m2sdr_util info
```

---

## 9. BUILD OUTPUTS SUMMARY

### 9.1 Gateware Outputs
```
build/litex_m2sdr_*/gateware/
├── litex_m2sdr.bit          (8-16MB, FPGA bitstream)
├── litex_m2sdr.bin          (SPI Flash image)
├── litex_m2sdr_operational.bin
├── litex_m2sdr_fallback.bin (multiboot fallback)
└── litex_m2sdr.v            (synthesized Verilog)
```

### 9.2 Kernel Outputs
```
software/kernel/
├── m2sdr.ko                 (kernel module)
└── (installed to /lib/modules/<KERNEL>/updates/)
```

### 9.3 User-Space Outputs
```
software/user/
├── m2sdr_util               (board management)
├── m2sdr_rf                 (RF configuration)
├── m2sdr_gen                (signal generation)
├── m2sdr_play               (sample transmission)
├── m2sdr_record             (sample reception)
├── m2sdr_gpio               (GPIO control)
├── m2sdr_fm_tx              (FM transmitter)
├── m2sdr_fm_rx              (FM receiver)
├── liblitepcie/liblitepcie.a
├── libm2sdr/libm2sdr.a
└── ad9361/libad9361_m2sdr.a
```

### 9.4 SoapySDR Output
```
/usr/lib/x86_64-linux-gnu/SoapySDR/modules/
└── libSoapyLiteXM2SDR.so    (SoapySDR plugin)
```

### 9.5 Python Package Output
```
dist/
├── litex_m2sdr-<version>.tar.gz (source distribution)
└── litex_m2sdr-<version>-py3-none-any.whl (wheel)
```

---

## 10. FEATURE-DEPENDENT BUILD MATRIX

| Feature | Gateware Impact | Software Impact | Notes |
|---------|-----------------|-----------------|-------|
| PCIe (1x/2x/4x) | Large | Kernel + User | Default, max performance at 4x |
| Ethernet | Medium | User only | Requires Acorn baseboard |
| SATA | Medium | Kernel + User | Experimental |
| White Rabbit | Large | Firmware build | Research feature |
| GPIO | Small | User | Always included |
| LiteScope Probes | Medium | None | Debug feature (7 variants) |

---

## 11. COMMON BUILD ISSUES AND SOLUTIONS

### 11.1 Vivado Synthesis Issues
```
Issue: "Device not found" on JTAG
Solution: Check FTDI driver or use OpenFPGALoader

Issue: Timing violations
Solution: Try lower sys_clk_freq or relax timing constraints

Issue: Resource overflow
Solution: Disable optional features (probes, White Rabbit)
```

### 11.2 Kernel Module Issues
```
Issue: Module not loading (permission denied)
Solution: sudo make install && sudo depmod -a

Issue: Symbol version mismatch
Solution: Kernel headers don't match running kernel
        sudo apt install linux-headers-$(uname -r)

Issue: PCIe device not detected
Solution: Check IOMMU passthrough enabled (see Section 7.2)
```

### 11.3 CMake/SoapySDR Issues
```
Issue: libsoapysdr not found
Solution: sudo apt install libsoapysdr-dev

Issue: SoapySDR module not loading
Solution: Check /usr/lib/x86_64-linux-gnu/SoapySDR/modules/
         Verify libm2sdr dependencies with ldd
```

---

## 12. PERFORMANCE AND BUILD TIMES

| Component | Build Time | Size | Target Machine |
|-----------|-----------|------|-----------------|
| Gateware (Vivado) | 30-60 min | ~16MB (.bin) | Workstation |
| Kernel Module | 1-2 min | 500KB (.ko) | Ubuntu |
| User Utilities | 1-2 min | 5-10MB (binaries) | Ubuntu |
| SoapySDR Driver | 2-3 min | 2-4MB (.so) | Ubuntu |
| Full Software Stack | 5-10 min | 10-15MB | Ubuntu |

---

## 13. CONCLUSION

The LiteX M2SDR build system is a sophisticated multi-layer architecture:

1. **Gateware**: Python-based HDL generation with Vivado synthesis
2. **Kernel**: Standard Linux kernel module with DKMS integration
3. **User-Space**: Make-based C utilities with multiple interface support
4. **SoapySDR**: CMake-based C++ plugin for SDR compatibility
5. **Orchestration**: Python wrapper for seamless builds

The system is production-ready for Linux platforms and supports cross-compilation to ARM targets. Vivado is required only for gateware development; pre-built bitstreams can be used for evaluation.
