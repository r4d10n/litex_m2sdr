# LiteX M2SDR - Build System Files Reference

## Core Build Configuration Files

### Root Level
| File | Purpose | Type |
|------|---------|------|
| `/home/user/litex_m2sdr/setup.py` | Python package configuration | Python setuptools |
| `/home/user/litex_m2sdr/litex_m2sdr.py` | Gateware build entry point | Python script (1000+ LOC) |
| `/home/user/litex_m2sdr/litex_m2sdr_platform.py` | FPGA platform definition | Python Xilinx7SeriesPlatform |
| `/home/user/litex_m2sdr/release.py` | Release generation script | Python utility |

### Python Package (`litex_m2sdr/`)
| File/Directory | Purpose |
|---|---|
| `__init__.py` | Package initialization, imports Platform |
| `gateware/__init__.py` | Gateware package root |
| `gateware/capability.py` | Device capability register definition |
| `gateware/si5351.py` | SI5351 clock generator control (270 LOC) |
| `gateware/qpll.py` | Shared QPLL for multi-interface support |
| `gateware/time.py` | Time generator module |
| `gateware/pps.py` | Pulse-per-second generator |
| `gateware/header.py` | TX/RX header management |
| `gateware/measurement.py` | Clock measurement infrastructure |
| `gateware/gpio.py` | GPIO interfaces (RX packer, TX unpacker) |
| `gateware/ad9361/` | AD9361 RFIC module subdirectory |
| `software/` | Software build system subdirectory |

### Gateware AD9361 Submodule
| File | Purpose | LOC |
|------|---------|-----|
| `ad9361/__init__.py` | Package initialization | - |
| `ad9361/core.py` | AD9361 RF IC core integration | Large |
| `ad9361/phy.py` | Physical layer (LVDS, data paths) | - |
| `ad9361/spi.py` | SPI control interface | - |
| `ad9361/agc.py` | Automatic Gain Control | - |
| `ad9361/bitmode.py` | Data bit width configuration | - |
| `ad9361/prbs.py` | PRBS test pattern generator | - |

## Software Build System Files

### Kernel Module Build
| File | Purpose | Type |
|---|---|---|
| `/home/user/litex_m2sdr/litex_m2sdr/software/kernel/Makefile` | Kernel module build | GNU Make (43 lines) |
| `kernel/main.c` | Main PCIe driver | C (54KB) |
| `kernel/liteuart.c` | UART layer | C (13KB) |
| `kernel/litesata.c` | SATA support | C (17KB) |
| `kernel/csr.h` | CSR register map (auto-generated) | C header (29KB) |
| `kernel/litepcie.h` | PCIe definitions (auto-generated) | C header (2KB) |
| `kernel/config.h` | Config parameters (auto-generated) | C header |
| `kernel/soc.h` | SoC layout (auto-generated) | C header |
| `kernel/mem.h` | Memory layout (auto-generated) | C header |
| `kernel/litex.h` | LiteX utilities | C header |

### User-Space Utilities Build
| File | Purpose | Type |
|---|---|---|
| `user/Makefile` | User utilities build | GNU Make (133 lines) |
| `user/m2sdr_util.c` | Board management utility | C (54KB) |
| `user/m2sdr_rf.c` | RF configuration tool | C (24KB) |
| `user/m2sdr_gen.c` | Signal generator | C (12KB) |
| `user/m2sdr_play.c` | TX sample player | C (16KB) |
| `user/m2sdr_record.c` | RX sample recorder | C (13KB) |
| `user/m2sdr_gpio.c` | GPIO control | C (7KB) |
| `user/m2sdr_fm_tx.c` | FM transmitter | C (18KB) |
| `user/m2sdr_fm_rx.c` | FM receiver | C (13KB) |
| `user/m2sdr_fm_radio.py` | FM radio application | Python (17KB) |
| `user/tone_gen.py` | Test tone generator | Python (3.3KB) |
| `user/tone_check.py` | Tone verification | Python (3.4KB) |

### Libraries
| Directory | Library | Components |
|---|---|---|
| `user/liblitepcie/` | liblitepcie.a | `litepcie_dma.o`, `litepcie_helpers.o` |
| `user/libliteeth/` | libliteeth.a | `etherbone.o`, `liteeth_udp.o` |
| `user/libm2sdr/` | libm2sdr.a | SI5351, AD9361 SPI, Flash control |
| `user/ad9361/` | libad9361_m2sdr.a | AD9361 driver (4 modules) |

### SoapySDR Driver Build
| File | Purpose | Type |
|---|---|---|
| `soapysdr/CMakeLists.txt` | SoapySDR build configuration | CMake (145 lines) |
| `soapysdr/LiteXM2SDRDevice.cpp` | Main device class | C++ (42KB) |
| `soapysdr/LiteXM2SDRDevice.hpp` | Device header | C++ header (15KB) |
| `soapysdr/LiteXM2SDRStreaming.cpp` | Streaming interface | C++ (41KB) |
| `soapysdr/LiteXM2SDRRegistration.cpp` | SoapySDR registration | C++ (5KB) |
| `soapysdr/test_play.py` | Play test script | Python (6.2KB) |
| `soapysdr/test_record.py` | Record test script | Python (5.4KB) |
| `soapysdr/test_time.py` | Time sync test | Python (2.7KB) |
| `soapysdr/README.md` | SoapySDR documentation | Markdown |
| `soapysdr/.gitignore` | Build directory ignore | Git config |

### Software Build Orchestration
| File | Purpose | Type |
|---|---|---|
| `software/build.py` | Main build orchestrator | Python (59 lines) |
| `software/__init__.py` | Software module (LitePCIe generation) | Python (45 lines) |
| `software/flash.py` | Bitstream flash utility | Python |
| `software/rescan.py` | PCIe bus rescan | Python |
| `software/autotest.py` | Automated testing | Python (220 LOC) |
| `software/gnuradio/` | GNU Radio test flows | Directory |

## Configuration and Documentation

### Build Configuration
| File | Purpose |
|---|---|
| `.gitignore` (root) | Git exclusions |
| `soapysdr/.gitignore` | SoapySDR build ignores |

### Documentation
| File | Purpose |
|---|---|
| `README.md` | Main project documentation (19KB) |
| `CHANGELOG.md` | Version history |
| `litex_m2sdr/software/user/README.md` | User utilities documentation (9KB) |
| `litex_m2sdr/software/kernel/README.md` | Kernel module documentation (3KB) |
| `litex_m2sdr/software/soapysdr/README.md` | SoapySDR documentation (4KB) |
| `doc/hosts/` | Platform-specific tutorials |

## Build Output Locations

### Gateware Outputs
```
build/litex_m2sdr_<variant>_<features>/
├── gateware/
│   ├── litex_m2sdr.v           (synthesized Verilog)
│   ├── litex_m2sdr.bit         (FPGA bitstream)
│   ├── litex_m2sdr.bin         (SPI Flash image)
│   ├── litex_m2sdr_operational.bin  (multiboot operational)
│   ├── litex_m2sdr_fallback.bin     (multiboot fallback)
│   └── litex_m2sdr_operational.bit
├── software/
│   └── kernel/
│       ├── csr.h           (auto-generated register map)
│       ├── soc.h           (auto-generated SoC config)
│       └── mem.h           (auto-generated memory layout)
└── build.log
```

### Software Outputs
```
software/
├── kernel/
│   └── m2sdr.ko            (compiled kernel module)
├── user/
│   ├── m2sdr_util          (compiled binary)
│   ├── m2sdr_rf            (compiled binary)
│   ├── m2sdr_gen           (compiled binary)
│   ├── m2sdr_play          (compiled binary)
│   ├── m2sdr_record        (compiled binary)
│   ├── m2sdr_gpio          (compiled binary)
│   ├── m2sdr_fm_tx         (compiled binary)
│   ├── m2sdr_fm_rx         (compiled binary)
│   ├── liblitepcie/liblitepcie.a
│   ├── libm2sdr/libm2sdr.a
│   └── ad9361/libad9361_m2sdr.a
├── soapysdr/build/
│   └── libSoapyLiteXM2SDR.so (SoapySDR plugin)
└── install directories (depends on PREFIX)
```

## Dependency Files

### Generated Headers (from Gateware)
These are automatically generated during gateware build and used by kernel/software:
```
software/kernel/
├── csr.h              (Control/Status Registers - 29KB)
├── soc.h              (SoC configuration)
├── mem.h              (Memory layout)
├── config.h           (Configuration parameters)
└── litepcie.h         (PCIe interface definitions)
```

### Library Header Locations
```
software/user/
├── libm2sdr/libm2sdr.h            (main library header)
├── libm2sdr/m2sdr_config.h         (board configuration - 42KB)
├── libm2sdr/m2sdr_si5351_i2c.h     (clock generator)
├── libm2sdr/m2sdr_ad9361_spi.h     (RF IC SPI)
├── libm2sdr/m2sdr_flash.h          (flash operations)
├── liblitepcie/liblitepcie.h
├── libliteeth/etherbone.h
└── ad9361/ad9361.h                 (RF IC driver header)
```

## Version Requirements Summary

### Python Requirements
```
python_requires = "~=3.7"  # From setup.py
Required packages:
  - litex            (core framework)
  - migen            (HDL generation)
  - litepcie         (PCIe cores)
  - liteeth          (Ethernet cores)
  - litesata         (SATA cores)
  - litescope        (Logic analyzer)
  - litex_wr_nic     (White Rabbit - optional)
```

### C/C++ Build Requirements
```
GCC Version:      >= 7.0
CMake Version:    >= 3.16
Make:             GNU Make 4.0+
C Standard:       C99
C++ Standard:     C++17 (for SoapySDR module)
Linux Kernel:     >= 4.0 (for PCIe/DMA)
```

### FPGA Toolchain
```
Vivado:           >= 2019.2
Device:           Xilinx Artix-7 XC7A200TSBG484-3
License:          WebPACK (free) or paid
Target Interfaces:
  - PCIe 2.0/3.0
  - LVDS (for AD9361 data paths)
  - I2C, SPI (for control)
```

## Total Project Statistics
- **Total Files**: ~100+ source files
- **Total Lines of Code**: 
  - Python: ~2000 LOC (gateware)
  - C: ~200KB source (~50,000 LOC)
  - C++: ~80KB (SoapySDR module)
- **Header Files**: ~7061 total lines (including generated)
- **Build Scripts**: ~5 orchestration scripts
- **Documentation**: 10+ comprehensive guides

