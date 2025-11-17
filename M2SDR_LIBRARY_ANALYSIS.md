# M2SDR Library Analysis

## Overview
LiteX-M2SDR is a complete software library for controlling an M2SDR (Medium-size 2 Software-Defined Radio) device. The library provides abstraction layers for hardware control via PCIe (LitePCIe) or Ethernet (Etherbone) interfaces.

**Copyright:** 2024-2025 Enjoy-Digital
**License:** BSD-2-Clause
**Location:** /home/user/litex_m2sdr/litex_m2sdr/software/user/libm2sdr/

---

## 1. Main Library Interface (libm2sdr.h)

### Purpose
Central header file that aggregates all M2SDR library components and defines the connection abstraction layer.

### Key Components

#### Connection Abstraction (Hardware Interface)
The library supports two connection types:
- **PCIe Interface** (USE_LITEPCIE): Uses LitePCIe library for direct PCIe communication
- **Ethernet Interface** (USE_LITEETH): Uses Etherbone protocol for network-based access

#### Connection Macros
```c
#ifdef USE_LITEPCIE
#define m2sdr_conn_type int
#define m2sdr_writel(conn, addr, val) litepcie_writel(m2sdr_conn_cast(conn), addr, val)
#define m2sdr_readl(conn, addr) litepcie_readl(m2sdr_conn_cast(conn), addr)
#endif

#ifdef USE_LITEETH
#define m2sdr_conn_type struct eb_connection *
#define m2sdr_writel(conn, addr, val) eb_write32(m2sdr_conn_cast(conn), val, addr)
#define m2sdr_readl(conn, addr) eb_read32(m2sdr_conn_cast(conn), addr)
#endif
```

#### ICAP (Internal Configuration Access Port) Constants
Used for FPGA reconfiguration:
- ICAP_CMD_REG (0b00100): Command register
- ICAP_CMD_IPROG (0b01111): Partial reconfiguration command
- ICAP_IDCODE_REG (0b01100): FPGA identification code register
- ICAP_BOOTSTS_REG (0b10110): Boot status register

#### Included Submodules
1. m2sdr_si5351_i2c.h - SI5351 clock management
2. m2sdr_ad9361_spi.h - AD9361 RF transceiver control
3. m2sdr_flash.h - Flash memory management

---

## 2. SI5351 I2C Control Module (m2sdr_si5351_i2c)

### Purpose
Controls the Silicon Labs SI5351 programmable clock generator via I2C interface. The SI5351 provides multiple programmable clock outputs for RF components.

### Header Interface (m2sdr_si5351_i2c.h)

#### I2C Address Conversion Macros
```c
#define SI5351_I2C_ADDR_WR(addr) ((addr) << 1)      // Write address
#define SI5351_I2C_ADDR_RD(addr) (((addr) << 1) | 1u) // Read address
```

#### Core Functions

**m2sdr_si5351_i2c_reset(void *conn)**
- Resets I2C master and flushes RX FIFO
- Clears active and settings registers
- Called before each transaction

**m2sdr_si5351_i2c_write(void *conn, uint8_t slave_addr, uint8_t addr, const uint8_t *data, uint32_t len)**
- Writes single register (len must be 1)
- Sends: slave address + register address + data byte
- Waits for TX ready and checks NACK status
- Timeout: 100ms per operation
- Returns: false on NACK or timeout

**m2sdr_si5351_i2c_read(void *conn, uint8_t slave_addr, uint8_t addr, uint8_t *data, uint32_t len, bool send_stop)**
- Reads single register (len must be 1)
- Sends register address first (1 byte TX)
- Reads data back (1 byte RX)
- Waits for RX ready and checks NACK status
- Returns: false on NACK or timeout

**m2sdr_si5351_i2c_poll(void *conn, uint8_t slave_addr)**
- Polls device existence by reading register 0x00
- Used for device detection

**m2sdr_si5351_i2c_check_litei2c(void *conn)**
- Checks if gateware has LiteI2C support
- Reads CSR_SI5351_BASE and checks if \!= 0x5

**m2sdr_si5351_i2c_config(void *conn, uint8_t i2c_addr, const uint8_t i2c_config[][2], size_t i2c_length)**
- Complete SI5351 configuration sequence:
  1. Verifies LiteI2C support
  2. Resets I2C line
  3. Waits for system initialization (SYS_INIT = 0)
  4. Disables all outputs
  5. Powers down all output drivers
  6. Sets interrupt masks
  7. Applies register configuration from config table
  8. Applies PLLA and PLLB soft reset
  9. Waits for PLL lock (100ms timeout)
  10. Enables all outputs

### Implementation Details (m2sdr_si5351_i2c.c)

#### Hardware Communication
- Uses CSR (Control/Status Register) address space
- Registers accessed:
  - CSR_SI5351_I2C_MASTER_ACTIVE_ADDR
  - CSR_SI5351_I2C_MASTER_SETTINGS_ADDR
  - CSR_SI5351_I2C_MASTER_STATUS_ADDR
  - CSR_SI5351_I2C_MASTER_ADDR_ADDR
  - CSR_SI5351_I2C_MASTER_RXTX_ADDR

#### I2C Transaction Flow
Transaction settings register format:
- Bits [15:8]: RX byte count
- Bits [7:0]: TX byte count

Status register flags:
- TX_READY: Ready to transmit next byte
- RX_READY: Data received and ready to read
- NACK: Not Acknowledged by slave device

---

## 3. AD9361 SPI Control Module (m2sdr_ad9361_spi)

### Purpose
Controls the Analog Devices AD9361 integrated RF transceiver via SPI interface. Handles register read/write operations for RF configuration.

### Header Interface (m2sdr_ad9361_spi.h)

#### SPI Constants
```c
#define SPI_CONTROL_START  (1 << 0)      // Start transaction
#define SPI_CONTROL_LENGTH (1 << 8)      // Length encoding (bits per transaction)
#define SPI_STATUS_DONE    (1 << 0)      // Transaction complete flag
```

#### Core Functions

**m2sdr_ad9361_spi_init(void *conn, uint8_t reset)**
- Initializes AD9361 SPI interface
- Optional hardware reset through GPIO (0b00 → 0b11)
- 1ms delays after each step for device stability

**m2sdr_ad9361_spi_xfer(void *conn, uint8_t len, uint8_t *mosi, uint8_t *miso)**
- Performs SPI transfer (MOSI = Master Out, MISO = Master In)
- Single 24-bit transaction
- Detects read (MSB=0) vs write (MSB=1) from MOSI[0]
- MOSI format: [Address+RW, AddressHigh, Data]
- Waits for SPI completion

**m2sdr_ad9361_spi_write(void *conn, uint16_t reg, uint8_t dat)**
- Writes 8-bit value to 16-bit register
- Constructs MOSI: [0x80|(reg>>8), reg&0xFF, data]
- Calls m2sdr_ad9361_spi_xfer()

**m2sdr_ad9361_spi_read(void *conn, uint16_t reg)**
- Reads 8-bit value from 16-bit register
- Constructs MOSI: [0x00|(reg>>8), reg&0xFF, 0x00]
- Returns MISO[2] (data byte)

### Implementation Details (m2sdr_ad9361_spi.c)

#### Register Access Format
- **Write Operation:** MSB of first byte = 1
- **Read Operation:** MSB of first byte = 0
- Register address spans bits [14:0] of first byte and second byte
- Data in third byte (for write) or returned in third byte (for read)

#### Hardware Registers
- CSR_AD9361_CONFIG_ADDR: Configuration/reset control (0b00=reset, 0b11=normal)
- CSR_AD9361_SPI_MOSI_ADDR: MOSI data register (24-bit)
- CSR_AD9361_SPI_MISO_ADDR: MISO data register (24-bit)
- CSR_AD9361_SPI_CONTROL_ADDR: SPI control register
- CSR_AD9361_SPI_STATUS_ADDR: SPI status register

#### Debug Features
Configurable debug output:
- AD9361_SPI_WRITE_DEBUG: Prints write operations
- AD9361_SPI_READ_DEBUG: Prints read operations
- AD9361_SPI_WAIT_DONE: Enables polling for completion

---

## 4. Flash Memory Management Module (m2sdr_flash)

### Purpose
Manages SPI flash memory for FPGA bitstream storage and firmware updates. Supports erase, write, and read operations with progress callbacks.

### Header Interface (m2sdr_flash.h)

#### Flash Commands
```c
#define FLASH_READ_ID_REG  0x9F    // Read device ID
#define FLASH_READ         0x03    // Read memory
#define FLASH_WREN         0x06    // Write enable
#define FLASH_WRDI         0x04    // Write disable
#define FLASH_PP           0x02    // Page program (256 bytes)
#define FLASH_SE           0xD8    // Sector erase (64KB)
#define FLASH_BE           0xC7    // Bulk erase (entire device)
#define FLASH_RDSR         0x05    // Read status register
#define FLASH_WRSR         0x01    // Write status register
```

#### Flash Geometry
- FLASH_SECTOR_SIZE = 64KB (0x10000)
- FLASH_PAGE_SIZE = 256 bytes (internal)
- FLASH_WIP = 0x01 (Write-In-Progress status bit)

#### Public Functions

**m2sdr_flash_read(void *conn, uint32_t addr)**
- Reads single byte from flash
- Returns: uint8_t value

**m2sdr_flash_get_erase_block_size(void *conn)**
- Returns: 65536 (64KB sector size)

**m2sdr_flash_write(void *conn, uint8_t *buf, uint32_t base, uint32_t size, void (*progress_cb)(...), void *opaque)**
- Complete write operation with erase, program, and verify
- Supports progress callback: progress_cb(opaque, "format string", args...)
- Retries failed page writes (max 16 retries)
- Returns: 0 on success, 1 on failure

### Implementation Details (m2sdr_flash.c)

#### Write Sequence
1. **Erase Phase:** Erase all affected sectors (64KB each)
2. **Program Phase:** Write 256-byte pages with retries
3. **Verify Phase:** Read back and compare with original data

#### Internal Functions

**flash_spi_cs(void *conn, uint8_t cs_n)**
- Manages chip select (CS) signal
- cs_n=0: Select chip, cs_n=1: Deselect

**flash_spi(void *conn, int tx_len, uint8_t cmd, uint32_t tx_data)**
- Low-level SPI transaction
- Supports 8-40 bit transactions
- tx_len in bits (must be 8-40)
- Returns 64-bit RX data
- Different timing for PCIe (polling) vs Ethernet (fixed wait)

**flash_write_enable() / flash_write_disable()**
- Sets/clears write enable latch (WEL)

**flash_erase_sector(void *conn, uint32_t addr)**
- Erases 64KB sector at given address

**flash_write_buffer(void *conn, uint32_t addr, uint8_t *buf, uint16_t size)**
- Writes up to 256 bytes to single page
- Handles both single-byte and multi-byte writes
- Waits for completion via status register polling

**m2sdr_flash_read_buffer(void *conn, uint32_t addr, uint8_t *buf, uint16_t size)**
- Reads multiple bytes from flash
- Streams data in 4-byte words

#### Transport-Specific Behavior
**PCIe Mode (USE_LITEPCIE):**
- Polls SPI_STATUS_DONE flag (up to 100ms timeout)
- Immediate response checking

**Ethernet Mode (USE_LITEETH):**
- Fixed 25µs wait per SPI transaction
- Accounts for Etherbone roundtrip latency

#### Error Handling
- 16 retries per page on write verification failure
- Prints error message if all retries exhausted
- Timeout handling for SPI transactions

---

## 5. Configuration Management (m2sdr_config.h)

### Purpose
Centralized configuration for AD9361 RF transceiver and SI5351 clock generator with hardware-specific parameters and filter coefficients.

### System Parameters

#### RF Frequency Ranges
```c
#define TX_FREQ_MIN       47MHz
#define TX_FREQ_MAX      6GHz
#define RX_FREQ_MIN      70MHz
#define RX_FREQ_MAX      6GHz
```

#### Gain Ranges
```c
#define TX_GAIN_MIN      -89 dB
#define TX_GAIN_MAX        0 dB
#define RX_GAIN_MIN        0 dB
#define RX_GAIN_MAX       76 dB
```

#### Default Configuration
```c
DEFAULT_REFCLK_FREQ     = 38.4 MHz  (Reference clock)
DEFAULT_SAMPLERATE      = 30.72 MHz (RF sample rate)
DEFAULT_BANDWIDTH       = 56 MHz    (RF bandwidth)
DEFAULT_TX_FREQ         = 2.4 GHz
DEFAULT_RX_FREQ         = 2.4 GHz
DEFAULT_TX_GAIN         = -20 dB
DEFAULT_RX_GAIN         = 0 dB
DEFAULT_LOOPBACK        = Disabled
DEFAULT_BIST_TONE_FREQ  = 1 MHz
```

#### Timing Parameters
```c
TX_CLK_DELAY  = 0  (TX feedback clock delay)
TX_DAT_DELAY  = 5  (TX data delay)
RX_CLK_DELAY  = 2  (RX clock delay)
RX_DAT_DELAY  = 3  (RX data delay)
```

### SI5351 Clock Configurations

Four predefined SI5351 configurations:

#### 1. XO to 38.4MHz (si5351_xo_38p4m_config)
- Input: 25MHz crystal oscillator (XO)
- PLLB VCO: 844.8MHz
- Output CLK0: 38.4MHz (MS0, 22:1 divider)
- Output CLK1: 100MHz (MS1, 8.448:1 divider)
- Output CLK4: 38.4MHz (MS4, 22:1 divider)
- Other outputs: Disabled

#### 2. 10MHz ClkIn to 38.4MHz (si5351_clkin_10m_38p4m_config)
- Input: 10MHz external clock input (UFL)
- PLLB VCO: 844.8MHz
- Output CLK0: 38.4MHz
- Output CLK1: 100MHz
- Output CLK4: 38.4MHz
- CLKIN_DIV: 1

#### 3. XO to 40MHz (si5351_xo_40m_config)
- Input: 25MHz crystal oscillator
- PLLB VCO: 800MHz (integer mode)
- Output CLK0: 40MHz (MS0, 20:1 divider)
- Output CLK1: 100MHz (MS1, 8:1 divider)
- Output CLK4: 40MHz (MS4, 20:1 divider)

#### 4. 10MHz ClkIn to 40MHz (si5351_clkin_10m_40m_config)
- Input: 10MHz external clock input
- PLLB VCO: 800MHz (integer mode)
- Output CLK0: 40MHz
- Output CLK1: 100MHz
- Output CLK4: 40MHz
- CLKIN_DIV: 1

### SI5351 Register Configuration Format
Each config is a 2D array: `uint8_t config[][2]` where:
- config[i][0] = Register address (0x00-0xFF)
- config[i][1] = Register value

Key registers configured:
- 0x02: Interrupt masks
- 0x03: Output enable control
- 0x04: PLL reset control
- 0x0F: Clock input selection
- 0x10-0x17: Output channel control (CLK0-7)
- 0x22-0x29: PLLB configuration
- 0x2A-0x31: MS0 (multisynth 0)
- 0x32-0x39: MS1 (multisynth 1)
- 0x4A-0x51: MS4 (multisynth 4)
- 0x95-0x9B: Spread-spectrum
- 0xA2-0xA4: VCXO control
- 0xA5-0xAA: Phase offset
- 0xB7: Crystal load capacitance

### AD9361 Initialization Parameters

Complete AD9361_InitParam structure with 90+ configuration fields:

#### Device Selection
- Device: AD9361 (Integrated RF Transceiver)
- Mode: Dual RX/TX (2rx2tx)

#### PLL & Clock Configuration
- Reference Clock: 38.4MHz
- RX Path Clock Frequencies: [983.04, 245.76, 122.88, 61.44, 30.72, 30.72] MHz
- TX Path Clock Frequencies: [983.04, 122.88, 122.88, 61.44, 30.72, 30.72] MHz
- RF RX Bandwidth: 18MHz
- RF TX Bandwidth: 18MHz

#### Gain Control
- RX Gain Mode: Automatic
- TX Attenuation: 10dB initial
- Max Digital Gain: 15dB
- Decimation Mode, ADC Thresholds, AGC Parameters

#### Digital Interface
- LVDS mode enabled
- 2T2R timing enabled
- RX/TX frame pulse mode enabled
- Swap control enabled for I/Q

#### FIR Filters

**RX Filters (3 configurations):**
1. **rx_fir_config** (64-tap, dec=1): Standard decimate-by-1
2. **rx_fir_config_dec2** (128-tap, dec=2): Decimate-by-2 for lower sample rates
3. **rx_fir_config_dec4** (128-tap, dec=4): Decimate-by-4 for low sample rates down to 520kHz

All RX filters apply -6dB gain for equalization.

**TX Filters (4 configurations):**
1. **tx_fir_config** (64-tap, int=1): Identity filter (passthrough)
2. **tx_fir_config_int2** (128-tap, int=2): Interpolate-by-2
3. **tx_fir_config_int4** (128-tap, int=4): Interpolate-by-4

TX filters use 0dB gain. Passthrough filter has single coefficient [32767] followed by zeros.

---

## 6. Hardware Abstraction Layer (HAL)

### Connection Abstraction

The library implements a unified connection interface that abstracts away transport differences:

```c
typedef void *m2sdr_conn_t;  // Opaque connection type

// Read 32-bit register
uint32_t m2sdr_readl(m2sdr_conn_t conn, uint32_t addr);

// Write 32-bit register
void m2sdr_writel(m2sdr_conn_t conn, uint32_t addr, uint32_t val);
```

### Transport Layer Support

#### 1. PCIe Transport (USE_LITEPCIE)
- Direct PCI Express communication
- Integer connection handle (device file descriptor)
- Synchronous operations
- Optimized for low-latency, high-bandwidth transfers
- Used for local high-performance connections

#### 2. Ethernet Transport (USE_LITEETH)
- Network-based Etherbone protocol
- Struct eb_connection* pointer (connection object)
- Network latency accounting (fixed waits)
- Suitable for remote access over Ethernet
- Uses roundtrip latency compensation

### Register Space Organization

The library uses LiteX CSR (Control/Status Register) naming convention:
- `CSR_<MODULE>_BASE`: Base address of module
- `CSR_<MODULE>_<REGISTER>_ADDR`: Register address
- `CSR_<MODULE>_<FIELD>_OFFSET`: Field bit offset

### Clock Domain Management

Three main clock domains:
1. **System Clock:** Main FPGA clock (typically 100MHz)
2. **I2C Clock:** SI5351 I2C interface (low-speed)
3. **SPI Clock:** AD9361 SPI and Flash SPI interfaces (configurable)

---

## Module Interaction Diagram

```
┌─────────────────────────────────────────────┐
│         libm2sdr (Main Interface)           │
│     Hardware Abstraction Layer (PCIe/ETH)   │
└──────┬──────────────────────────────────────┘
       │
       ├─────────────────────┬──────────────────────┬─────────────────────┐
       │                     │                      │                     │
       ▼                     ▼                      ▼                     ▼
  ┌─────────┐          ┌──────────┐         ┌──────────┐          ┌───────────┐
  │SI5351   │          │AD9361    │         │Flash     │          │ICAP       │
  │I2C Ctrl │          │SPI Ctrl  │         │Manager   │          │Reconfig   │
  └─────────┘          └──────────┘         └──────────┘          └───────────┘
       │                     │                      │
       ▼                     ▼                      ▼
  ┌─────────┐          ┌──────────┐         ┌──────────┐
  │SI5351   │          │AD9361    │         │SPI Flash │
  │Clock Gen│          │Transceiver          │Controller
  └─────────┘          └──────────┘         └──────────┘
       │                     │                      │
       └─────────────────────┴──────────────────────┘
              (RF Signal Processing Chain)
```

---

## Summary Table

| Component | Purpose | Interface | Transport |
|-----------|---------|-----------|-----------|
| SI5351 | Clock generation (38.4MHz, 100MHz) | I2C | LiteI2C Master |
| AD9361 | RF transceiver control | SPI | Direct SPI |
| Flash | Bitstream/firmware storage | SPI | Direct SPI |
| Config | Parameter initialization | Data structures | Compile-time |
| libm2sdr | Unified API | Read/Write registers | PCIe or Ethernet |

---

## Key Design Features

1. **Dual Transport Support:** Seamless PCIe or Ethernet operation
2. **Timeout Protection:** All I2C/SPI operations have configurable timeouts
3. **Error Handling:** NACK detection, write verification, retry logic
4. **Progress Feedback:** Callbacks for long operations (flash erase/write)
5. **Modular Design:** Independent control modules with clear interfaces
6. **Register-Based Control:** Direct hardware access through CSR registers
7. **Configuration Presets:** Multiple SI5351 and AD9361 configurations
8. **Filter Support:** RX/TX FIR filters for various sample rates (520kHz-31MHz)

