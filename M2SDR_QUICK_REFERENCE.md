# M2SDR Library Quick Reference Guide

## File Locations
- **Analysis Report:** `/home/user/litex_m2sdr/M2SDR_LIBRARY_ANALYSIS.md`
- **Summary Report:** `/home/user/litex_m2sdr/M2SDR_LIBRARY_SUMMARY.txt`
- **Source Directory:** `/home/user/litex_m2sdr/litex_m2sdr/software/user/libm2sdr/`

---

## Core Library Functions

### 1. Hardware Abstraction (libm2sdr.h)

```c
// Register access macros
#define m2sdr_writel(conn, addr, val)  // 32-bit write
#define m2sdr_readl(conn, addr)         // 32-bit read
#define m2sdr_conn_type                 // Connection type abstraction
```

**Features:**
- Dual transport support (PCIe/Ethernet)
- ICAP support for FPGA reconfiguration
- Connection abstraction hides transport details

---

### 2. SI5351 I2C Clock Control

#### Header (m2sdr_si5351_i2c.h) - 34 lines

```c
// I2C address conversion
#define SI5351_I2C_ADDR_WR(addr)  ((addr) << 1)
#define SI5351_I2C_ADDR_RD(addr)  (((addr) << 1) | 1u)

// Core functions
void m2sdr_si5351_i2c_reset(void *conn);

bool m2sdr_si5351_i2c_write(void *conn, uint8_t slave_addr, 
                            uint8_t addr, const uint8_t *data, uint32_t len);

bool m2sdr_si5351_i2c_read(void *conn, uint8_t slave_addr, 
                           uint8_t addr, uint8_t *data, uint32_t len, 
                           bool send_stop);

bool m2sdr_si5351_i2c_poll(void *conn, uint8_t slave_addr);

bool m2sdr_si5351_i2c_check_litei2c(void *conn);

void m2sdr_si5351_i2c_config(void *conn, uint8_t i2c_addr, 
                             const uint8_t i2c_config[][2], size_t i2c_length);
```

#### Implementation (m2sdr_si5351_i2c.c) - 248 lines

**Key Features:**
- Single-byte register access (len must be 1)
- Automatic I2C master reset between operations
- NACK detection and timeout protection (100ms per op)
- Complete SI5351 configuration with PLL lock detection
- LiteI2C support verification

**Usage Example:**
```c
// Initialize SI5351 from 10MHz input to 38.4MHz output
m2sdr_si5351_i2c_config(conn, 0x60, si5351_clkin_10m_38p4m_config, 
                        sizeof(si5351_clkin_10m_38p4m_config)/2);
```

---

### 3. AD9361 SPI RF Control

#### Header (m2sdr_ad9361_spi.h) - 35 lines

```c
// SPI control constants
#define SPI_CONTROL_START  (1 << 0)
#define SPI_CONTROL_LENGTH (1 << 8)
#define SPI_STATUS_DONE    (1 << 0)

// Core functions
void m2sdr_ad9361_spi_init(void *conn, uint8_t reset);

void m2sdr_ad9361_spi_xfer(void *conn, uint8_t len, 
                           uint8_t *mosi, uint8_t *miso);

void m2sdr_ad9361_spi_write(void *conn, uint16_t reg, uint8_t dat);

uint8_t m2sdr_ad9361_spi_read(void *conn, uint16_t reg);
```

#### Implementation (m2sdr_ad9361_spi.c) - 118 lines

**Key Features:**
- 24-bit SPI transactions
- Automatic read/write detection from MSB
- 16-bit register address + 8-bit data format
- Optional debug output (compile-time toggles)
- Configurable SPI wait behavior

**Usage Example:**
```c
// Initialize AD9361 with hardware reset
m2sdr_ad9361_spi_init(conn, 1);

// Write AD9361 register (e.g., set sample rate)
m2sdr_ad9361_spi_write(conn, 0x009A, 0x08);

// Read AD9361 register
uint8_t status = m2sdr_ad9361_spi_read(conn, 0x0003);
```

**Register Format:**
```
Byte 0: [RW bit][Address bits 14:8]
Byte 1: [Address bits 7:0]
Byte 2: [Data (write) / Data (read)]
```

---

### 4. Flash Memory Management

#### Header (m2sdr_flash.h) - 56 lines

```c
// Flash commands
#define FLASH_READ_ID_REG  0x9F
#define FLASH_READ         0x03
#define FLASH_WREN         0x06
#define FLASH_WRDI         0x04
#define FLASH_PP           0x02  // Page program
#define FLASH_SE           0xD8  // Sector erase (64KB)
#define FLASH_BE           0xC7  // Bulk erase
#define FLASH_RDSR         0x05  // Read status
#define FLASH_WRSR         0x01  // Write status

// Geometry
#define FLASH_SECTOR_SIZE  (1 << 16)  // 64KB
#define FLASH_WIP          0x01       // Write-in-progress flag

// Functions
uint8_t m2sdr_flash_read(void *conn, uint32_t addr);

int m2sdr_flash_get_erase_block_size(void *conn);

int m2sdr_flash_write(void *conn, uint8_t *buf, uint32_t base, uint32_t size,
                      void (*progress_cb)(void *opaque, const char *fmt, ...),
                      void *opaque);
```

#### Implementation (m2sdr_flash.c) - 348 lines

**Key Features:**
- Complete erase + write + verify workflow
- Retry logic (up to 16 retries per page)
- Progress callback support
- Transport-aware timing (PCIe polling vs Ethernet fixed waits)
- 256-byte page programming
- 64KB sector erase

**Usage Example:**
```c
// Write progress callback
void flash_progress(void *opaque, const char *fmt, ...) {
    va_list args;
    va_start(args, fmt);
    vprintf(fmt, args);
    va_end(args);
}

// Write bitstream to flash
int result = m2sdr_flash_write(conn, bitstream_buf, 0x00000000, 
                               bitstream_size, flash_progress, NULL);
if (result == 0) {
    printf("Flash write successful\n");
}
```

---

### 5. Configuration Management

#### m2sdr_config.h - 1037 lines

**System Parameters:**
```c
#define DEFAULT_REFCLK_FREQ     38400000      // 38.4 MHz
#define DEFAULT_SAMPLERATE      30720000      // 30.72 MHz
#define DEFAULT_BANDWIDTH       56000000      // 56 MHz
#define DEFAULT_TX_FREQ         2400000000    // 2.4 GHz
#define DEFAULT_RX_FREQ         2400000000    // 2.4 GHz
#define DEFAULT_TX_GAIN         -20           // -20 dB
#define DEFAULT_RX_GAIN         0             // 0 dB

// Frequency limits
#define TX_FREQ_MIN   47000000
#define TX_FREQ_MAX   6000000000
#define RX_FREQ_MIN   70000000
#define RX_FREQ_MAX   6000000000

// Gain limits
#define TX_GAIN_MIN   -89
#define TX_GAIN_MAX   0
#define RX_GAIN_MIN   0
#define RX_GAIN_MAX   76

// Clock timing
#define TX_CLK_DELAY  0
#define TX_DAT_DELAY  5
#define RX_CLK_DELAY  2
#define RX_DAT_DELAY  3

#define SI5351_I2C_ADDR 0x60
```

**SI5351 Configurations:**
```c
extern const uint8_t si5351_xo_38p4m_config[][2];        // 25MHz XO -> 38.4MHz
extern const uint8_t si5351_clkin_10m_38p4m_config[][2]; // 10MHz ClkIn -> 38.4MHz
extern const uint8_t si5351_xo_40m_config[][2];          // 25MHz XO -> 40MHz
extern const uint8_t si5351_clkin_10m_40m_config[][2];   // 10MHz ClkIn -> 40MHz
```

**AD9361 Configuration:**
```c
extern AD9361_InitParam default_init_param;

extern AD9361_RXFIRConfig rx_fir_config;       // 64-tap, dec=1
extern AD9361_RXFIRConfig rx_fir_config_dec2;  // 128-tap, dec=2
extern AD9361_RXFIRConfig rx_fir_config_dec4;  // 128-tap, dec=4

extern AD9361_TXFIRConfig tx_fir_config;       // 64-tap, passthrough
extern AD9361_TXFIRConfig tx_fir_config_int2;  // 128-tap, int=2
extern AD9361_TXFIRConfig tx_fir_config_int4;  // 128-tap, int=4
```

---

## Transport Layer

### PCIe Configuration
```c
#define USE_LITEPCIE
// Compile with: -DUSE_LITEPCIE
// Connection: int file_descriptor
// Access: litepcie_readl(), litepcie_writel()
// Performance: Low latency, high bandwidth
```

### Ethernet Configuration
```c
#define USE_LITEETH
// Compile with: -DUSE_LITEETH
// Connection: struct eb_connection*
// Access: etherbone_read32(), etherbone_write32()
// Performance: Higher latency, remote access capable
```

---

## Typical Initialization Sequence

```c
#include "libm2sdr.h"

int main() {
    // 1. Establish connection
    int conn = litepcie_open("/dev/litepcie0");
    if (conn < 0) {
        return -1;
    }

    // 2. Initialize SI5351 (clock generator)
    m2sdr_si5351_i2c_config(conn, 0x60, 
                            si5351_clkin_10m_38p4m_config,
                            sizeof(si5351_clkin_10m_38p4m_config)/2);
    
    // 3. Initialize AD9361 (RF transceiver)
    m2sdr_ad9361_spi_init(conn, 1);  // With hardware reset
    
    // 4. Configure AD9361 registers
    // ... register configuration via m2sdr_ad9361_spi_write() ...
    
    // 5. Flash operations (if needed)
    uint8_t bitstream[1024*1024];
    // ... load bitstream data ...
    m2sdr_flash_write(conn, bitstream, 0x000000, sizeof(bitstream),
                      progress_callback, NULL);
    
    // 6. RF operations
    // ... transmit/receive IQ samples ...
    
    // 7. Close connection
    litepcie_close(conn);
    
    return 0;
}
```

---

## Error Handling

### I2C Error Codes
```c
false  // NACK received or timeout (100ms)
true   // Transaction successful
```

### Flash Error Codes
```c
0      // Write successful
1      // Write failed (exceeded retry limit)
```

### Timeout Values
- I2C per operation: 100ms
- Flash SPI (PCIe): 100ms polling
- Flash SPI (Ethernet): Fixed 25µs wait

---

## Debug Features

### AD9361 SPI Debug
```c
// In m2sdr_ad9361_spi.c, uncomment to enable:
//#define AD9361_SPI_WRITE_DEBUG   // Print write operations
//#define AD9361_SPI_READ_DEBUG    // Print read operations
//#define AD9361_SPI_WAIT_DONE     // Enable status polling
```

### SI5351 I2C Debug
```c
// Monitor I2C transactions:
printf("Writing SI5351 register 0x%02x = 0x%02x\n", addr, data);
```

---

## Performance Characteristics

| Operation | Latency | Throughput |
|-----------|---------|-----------|
| Register read/write (PCIe) | ~µs | Direct |
| I2C transaction | ~1ms | 1 register/ms |
| SPI transaction | ~10µs | Direct |
| Flash sector erase | ~1 second | 64KB/sec |
| Flash page write | ~50ms | 256 bytes/op |
| Flash page read | ~10µs | 256 bytes/op |

---

## Module Dependencies

```
libm2sdr.h (main interface)
├── m2sdr_si5351_i2c.h (clock control)
├── m2sdr_ad9361_spi.h (RF transceiver)
├── m2sdr_flash.h (flash memory)
└── liblitepcie.h or etherbone.h (transport)

m2sdr_config.h (standalone configuration data)
```

---

## Register Naming Convention

All CSR addresses follow LiteX naming:
```
CSR_<MODULE>_BASE
CSR_<MODULE>_<REGISTER>_ADDR
CSR_<MODULE>_<REGISTER>_<FIELD>_OFFSET
CSR_<MODULE>_<REGISTER>_<FIELD>_SIZE
```

Example:
```c
CSR_SI5351_I2C_MASTER_STATUS_ADDR
CSR_SI5351_I2C_MASTER_STATUS_TX_READY_OFFSET
```

---

## Important Constants

### SI5351
- I2C Address: 0x60
- PLL Lock timeout: 100ms
- I2C timeout: 100ms
- Total config time: ~500ms

### AD9361
- Register address: 15 bits [14:0]
- Register data: 8 bits
- SPI frame: 24 bits total
- Reset pulse: 1ms duration

### Flash
- Sector size: 64KB (0x10000)
- Page size: 256 bytes
- Erase sector time: ~1 second
- Program page time: ~50ms
- Max write retries: 16

---

## Document Map

1. **M2SDR_LIBRARY_ANALYSIS.md** - Detailed technical analysis
   - Architecture overview
   - Complete API documentation
   - Hardware specifications
   - Configuration details

2. **M2SDR_LIBRARY_SUMMARY.txt** - High-level summary
   - File statistics
   - Module overview
   - Usage examples
   - Design principles

3. **M2SDR_QUICK_REFERENCE.md** - This file
   - Function signatures
   - Code examples
   - Quick lookup tables
   - Common tasks

