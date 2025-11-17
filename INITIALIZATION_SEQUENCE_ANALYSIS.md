# LiteX-M2SDR System Initialization and Startup Sequence Analysis

## Executive Summary

The LiteX-M2SDR is a modular Software-Defined Radio (SDR) platform built on LiteX/Migen with a Xilinx Artix-7 FPGA and an AD9361 RF IC. The system initialization involves multiple stages across hardware (gateware) and software layers, with carefully orchestrated hardware enumeration, clock configuration, RF device setup, and self-test procedures.

---

## 1. Boot Sequence

### 1.1 Hardware Boot Flow

```
FPGA Power-On
    ↓
FPGA Configuration (Bitstream Loading from Flash/JTAG)
    ↓
Clock Recovery and Stabilization
    ↓
System Clock Domain Reset Release
    ↓
SoC Core Initialization
    ↓
Peripheral Initialization
    ↓
Linux Kernel Boot (via LiteX BIOS)
    ↓
Device Driver Probing
    ↓
Application Ready
```

### 1.2 Gateware Boot Initialization (litex_m2sdr.py)

The boot sequence begins with the **Clock and Reset Generator (CRG)** module:

**CRG Initialization Steps:**

1. **PLL Activation**
   - Input: 100MHz clock from on-board oscillator
   - S7PLL (Xilinx 7-Series PLL) configured to generate system clock
   - Default system clock: 125 MHz
   - Generates: sys_clk, clk10, clk100, clk200 (idelay), refclk_pcie, refclk_eth, refclk_sata

2. **Delay Control**
   - S7IDELAYCTRL initialized for FPGA I/O timing
   - Operates at 200 MHz clock domain

3. **Optional Ethernet/SATA PLLs**
   - Eth PLL: 125 MHz reference clock
   - SATA PLL: 150 MHz reference clock

4. **White Rabbit MMCM (if enabled)**
   - RefClk MMCM: 125 MHz GTP clock
   - DMTD MMCM: 62.5 MHz clock

---

## 2. Hardware Enumeration

### 2.1 Gateware Hardware Components

```
SoC Core Hierarchy:
├── Clock & Reset (CRG)
├── System Interconnect
├── Processors & UART
│   ├── LiteX BIOS (ROM-based bootloader)
│   ├── Serial Debug Interface
│   └── Platform Identification
├── Memory Subsystem
│   ├── Main BRAM
│   ├── SPI Flash Controller
│   └── SATA (optional)
├── Capability Block
│   └── Feature Detection Registers
├── Communication Interfaces
│   ├── PCIe (Primary)
│   ├── Ethernet (optional, 1000Base-X or 2500Base-X)
│   └── SATA Storage (optional)
├── Timing & Synchronization
│   ├── Time Generator (100 MHz reference)
│   ├── PPS Generator
│   ├── PTP/PTM Support
│   └── Clock Measurement Unit
└── RF Signal Chain
    ├── SI5351 Clock Generator (I2C interface)
    ├── AD9361 RFIC (SPI interface)
    ├── RX/TX Data Paths
    ├── PRBS Generators/Checkers
    └── AGC Saturation Detection

```

### 2.2 Capability Detection (capability.py)

The system includes a **read-only Capability Block** that reports:

**API Version Register (32-bit)**
- Format: (major << 16) | minor
- Example: 0x0100 = v1.0

**Features Register**
- Bit 0: PCIe enabled
- Bit 1: Ethernet enabled
- Bit 2: SATA enabled
- Bit 3: GPIO enabled
- Bit 4: White Rabbit enabled

**PCIe Configuration**
- Speed: Gen1 (0) or Gen2 (1)
- Lanes: x1 (0), x2 (1), x4 (2)
- PTM: Precision Time Measurement enabled (1) or disabled (0)

**Ethernet Configuration**
- Speed: 1000Base-X (0) or 2500Base-X (1)

**SATA Configuration**
- Generation: Gen1 (0), Gen2 (1), Gen3 (2)

---

## 3. Device Initialization Order

### 3.1 Gateware Initialization Priority

**Phase 1: Clock Domain Setup (0-10μs)**
```
1. PLL power-on reset release
2. Phase-locked loop locking (PLL lock time ~0.5-2ms)
3. Secondary PLL activation (Eth, SATA if enabled)
4. Idelay controller reset
```

**Phase 2: Core SoC Initialization (10-100μs)**
```
1. Reset synchronizer for each clock domain
2. FPGA resource initialization:
   - DNA (Device ID) reader
   - XADC (temperature/voltage monitoring)
   - ICAP (internal configuration access port)
   - LED chaser pattern start
```

**Phase 3: Communication Interface Setup (100-500μs)**
```
1. PCIe PHY initialization
   - GTP transceiver configuration
   - QPLL (shared quad PLL) setup
   - PCIe link training begins (LTSSM state machine)

2. Optional Ethernet PHY
   - SFP interface negotiation
   - 1000Base-X or 2500Base-X link establishment

3. Optional SATA PHY
   - Shared QPLL channel allocation
   - PHY initialization sequence
```

**Phase 4: Clock Generator Setup (1-100ms)**
```
1. SI5351 Clock Generator Discovery
   - I2C address assignment (0x60)
   - Crystal oscillator validation
   
2. SI5351 Configuration Sequence
   - Register 0x02: Interrupt mask setup
   - Register 0x03: Output enable control
   - Register 0x04: PLL reset control
   - Register 0x0F: Clock input source selection
   - Register 0x10-0x17: Output channel setup (CLK0-7)
   - Register 0x22-0x29: PLLB configuration (844.8MHz VCO)
   - Register 0x2A-0x31: MS0 output divider (38.4MHz)
   - Register 0x32-0x39: MS1 output divider (100MHz)
   - Register 0x4A-0x51: MS4 output divider (38.4MHz)

3. Output Frequencies Generated:
   - CLK0: 38.4 MHz (AD9361 reference clock)
   - CLK1: 100 MHz (Time generator reference)
   - CLK4: 38.4 MHz (Optional external output)
   - CLK2, 3, 5, 6, 7: Disabled (output power saving)
```

**Phase 5: Timing Subsystem Activation**
```
1. Time Generator (100 MHz clock from SI5351 CLK1)
   - Free-running 64-bit counter
   - Synchronization to external PPS (optional)
   - CDC (Clock Domain Crossing) to sys domain

2. PPS Generator
   - Receives time from Time Generator
   - Generates pulse-per-second timing signal
   - Used for PCIe DMA synchronization

3. Clock Measurement Unit
   - Measures frequency of: sys_clk, pcie_clk, si5351_clk0, rfic_clk, si5351_clk1
   - Validates clock stability at startup
```

**Phase 6: RF IC Initialization (100ms-1s)**
```
1. AD9361 Reset Release
   - RST_N pin held low for ~1ms, then released
   - AD9361 internal state machine begins

2. AD9361 SPI Configuration
   - Device ID verification (0x8 = AD9361)
   - Reference clock setup (38.4 MHz from SI5351 CLK0)
   - Synthesizer calibration sequence:
     * TX synthesizer frequency and VCO calibration
     * RX synthesizer frequency and VCO calibration
     * Charge pump calibration for TX/RX paths

3. AD9361 Data Path Setup
   - Port configuration (A/B for RX/TX)
   - Sampling rates: 30.72 MSPS (default configurable to 61.44 MSPS)
   - Data format: 12-bit or 8-bit (selectable)
   - Bandwidth filter configuration
   - Gain control setup (AGC vs Manual)

4. AD9361 ENABLE and TXNRX Control
   - ENABLE pin toggled to activate transceiver
   - TXNRX pin controls TX/RX mode selection
   - AGC enable (if configured)
```

**Phase 7: Data Path Synchronization (1-10s)**
```
1. Header Module Reset
   - TX/RX header extraction/insertion synchronized
   - Timestamp injection enabled

2. Crossbar Routing
   - PCIe <-> RF path
   - Ethernet <-> RF path (if enabled)
   - SATA <-> RF path (if enabled)

3. DMA Synchronization
   - Synchronizer modules activated
   - First buffer alignment completed
```

**Phase 8: Optional Features (Post-Boot)**
```
1. White Rabbit (if enabled)
   - PLL phase shift configuration
   - SFP link synchronization
   - UART crossover bridge activation

2. PTP/PTM Clock Synchronization
   - PTM requester triggered
   - Device time aligned with host system time
   - PTP clock registered in Linux kernel
```

### 3.2 Software Initialization Sequence

After Linux kernel boots, the driver initialization proceeds:

```
Module Load: litepcie_module_init() (kernel/main.c)
    ↓
1. LiteUART subsystem initialization
2. LiteSATA subsystem initialization
3. Character device class creation
4. PCI driver registration
    ↓
PCI Device Probe: litepcie_pci_probe()
    ↓
1. Device structure allocation
2. PCI device enabling and BAR mapping
3. Device revision verification (Rev ID = 0)
4. BAR0 memory mapping to kernel virtual address
5. SoC core reset (via CSR_CTRL_RESET_ADDR)
    ↓
6. FPGA identifier string readout (256 bytes from CSR_IDENTIFIER_MEM_BASE)
7. PCI master mode enable
8. DMA mask configuration (64-bit or 32-bit depending on platform)
    ↓
9. MSI/MSI-X IRQ allocation and registration
10. Character device allocation for DMA channels
    ↓
11. DMA buffer allocation (coherent memory)
    - For each channel: Reader buffers + Writer buffers
    - Default: 8 buffers × 4KB each per direction
    ↓
12. LiteUART platform device registration
13. LiteSATA platform device registration (with capability check)
14. SATA MSI interrupt enable
    ↓
15. PTP/PTM Clock Setup (if available)
    - PTM requester trigger
    - Time generator enable
    - PTP clock registered (/dev/ptp*)
    ↓
16. Device initialization complete - ready for user applications
```

---

## 4. Configuration Loading

### 4.1 Gateware Configuration Sources

**Factory Default Configuration (Hard-coded in Gateware)**
- CSR register reset values defined in Python classes
- SI5351 register table embedded in bitstream
- AD9361 register values in m2sdr_config.h

**Dynamic Configuration via CSR Registers**

```python
# SI5351 Control via I2C Sequencer
CSR_SI5351_BASE
├── I2C Master Interface
├── Sequencer FSM
└── Configuration sequence execution

# AD9361 Control via SPI
CSR_AD9361_BASE
├── CONFIG (rst_n, enable, txnrx, en_agc)
├── CTRL (GPIO control pins)
├── STAT (GPIO status pins)
├── BITMODE (12-bit vs 8-bit sample format)
└── SPI Master Interface

# Timing Configuration
CSR_TIME_GEN_BASE
├── TIME_GEN_READ_TIME (Read current time)
├── TIME_GEN_WRITE_TIME (Set time)
├── TIME_GEN_CONTROL (Enable/Sync controls)
└── TIME_GEN_TIME_INC (Frequency adjustment)

# Clock Measurement
CSR_CLK_MEASUREMENT_BASE
├── Per-clock latch and read registers
└── Frequency validation at startup
```

### 4.2 Software Configuration (m2sdr_config.h)

```c
/* Default Parameters */
#define DEFAULT_REFCLK_FREQ    38400000   /* SI5351 CLK0 frequency */
#define DEFAULT_SAMPLERATE     30720000   /* AD9361 sample rate */
#define DEFAULT_BANDWIDTH      56000000   /* RF bandwidth filter */
#define DEFAULT_TX_FREQ   2400000000      /* TX center frequency */
#define DEFAULT_RX_FREQ   2400000000      /* RX center frequency */
#define DEFAULT_TX_GAIN           -20     /* TX attenuation (dB) */
#define DEFAULT_RX_GAIN             0     /* RX gain (dB) */
#define DEFAULT_LOOPBACK            0     /* Disable loopback initially */

/* Frequency Range Limits */
TX_FREQ_MIN: 47 MHz    |  TX_FREQ_MAX: 6 GHz
RX_FREQ_MIN: 70 MHz    |  RX_FREQ_MAX: 6 GHz
TX_GAIN_MIN: -89 dB    |  TX_GAIN_MAX: 0 dB
RX_GAIN_MIN: 0 dB      |  RX_GAIN_MAX: 76 dB

/* Data Path Delays (clock cycles) */
TX_CLK_DELAY: 0
TX_DAT_DELAY: 5
RX_CLK_DELAY: 2
RX_DAT_DELAY: 3
```

### 4.3 SI5351 Register Configuration Sequence

The SI5351 is configured with a predefined register sequence that establishes:

1. **Interrupt Management**: CLK_LOS and LOL_A detection enabled
2. **PLL Configuration**: PLLB from crystal oscillator (25 MHz) or external input (10 MHz)
3. **Output Dividers**:
   - MS0/MS4: Divide for 38.4 MHz output
   - MS1: Divide for 100 MHz output
4. **Phase Offsets**: All zero (synchronized start)
5. **Crystal Load**: 6pF loading capacitance

### 4.4 AD9361 Initialization Parameters

The AD9361 API accepts comprehensive initialization structure:

```c
AD9361_InitParam {
    /* Device Selection */
    dev_sel: ID_AD9361
    id_no: Device index
    reference_clk_rate: 38400000 Hz
    
    /* Mode Configuration */
    frequency_division_duplex_mode_enable: true/false
    two_rx_two_tx_mode_enable: true (2T2R for M2SDR)
    
    /* Synthesizer Setup */
    rx_synthesizer_frequency_hz: Default RX center freq
    tx_synthesizer_frequency_hz: Default TX center freq
    
    /* Sample Rate Path */
    rx_path_clock_frequencies[6]: Input, 1, 2, 4, R2, R1 rates
    tx_path_clock_frequencies[6]: Input, 1, 2, 4, T2, T1 rates
    rf_rx_bandwidth_hz: 56 MHz (default)
    rf_tx_bandwidth_hz: 56 MHz (default)
    
    /* Port Selection */
    rx_rf_port_input_select: RX1 or RX2
    tx_rf_port_input_select: TX1 or TX2
    
    /* Gain Configuration */
    gc_rx1_mode: AGC_SLOW_MODE
    gc_rx2_mode: AGC_SLOW_MODE
    tx_attenuation_mdB: Default TX gain × 100
    
    /* AGC Parameters */
    agc_inner_thresh_high: Overload threshold
    agc_outer_thresh_high: High AGC gain threshold
    agc_gain_update_interval_us: Update rate
    ...
}
```

---

## 5. Self-Test Procedures

### 5.1 Gateware Built-in Self-Tests

**FPGA DNA Test**
- Reads unique device identifier (64-bit)
- Validates FPGA device authenticity
- CSR access: CSR_DNA_BASE

**XADC (eXtended ADC) Monitoring**
- Temperature sensor: Die temperature monitoring
- Voltage monitors: VCCINT, VCCAUX, VCCBRAM validation
- Provides fault detection for thermal/power issues
- CSR access: CSR_XADC_BASE

**ICAP (Internal Configuration Access Port)**
- Allows dynamic bitstream reload
- Provides fallback multiboot capability
- Validates firmware integrity
- CSR access: CSR_ICAP_BASE

**Clock Measurement Unit**
```
Measures and validates:
├── sys_clk: System clock frequency (125 MHz nominal)
├── pcie_clk: PCIe reference clock
├── si5351_clk0: AD9361 reference (38.4 MHz)
├── rfic_clk: RFIC data clock (125 MHz × oversampling factor)
└── si5351_clk1: Time generator reference (100 MHz)

Frequency tolerance: ±0.1% expected
Hardware captures 64-bit counter values at measurement points
```

### 5.2 PCIe Link Training (LTSSM - Link Training & Status State Machine)

```
PCIe Link States During Boot:
    ↓
DETECT_QUIET → Waiting for 1ms quiet time (no transitions)
    ↓
DETECT_ACTIVE → Sends training sequences, waits for response
    ↓
POLLING_ACTIVE → Waits for downstream response
    ↓
POLLING_CONFIGURATION → Performs configuration handshake
    ↓
POLLING_IDLE → 2ms idle period
    ↓
CONFIG_LINKWIDTH_START → Link width negotiation
    ↓
CONFIG_LINKWIDTH_ACCEPT → Responds to negotiation
    ↓
CONFIG_LANENUM_WAIT → Waits for lane number acceptance
    ↓
CONFIG_LANENUM_ACCEPT → Configures lane width
    ↓
CONFIG_COMPLETE → Performs 16 consecutive ordered sets
    ↓
IDLE → Link trained successfully!

Link Status Register provides:
├── Link State: Current LTSSM state
├── Link Speed: Gen1 (2.5 GT/s) or Gen2 (5 GT/s)
├── Link Width: x1, x2, or x4 lanes configured
└── Link Training Status: Training in progress, complete, or failed
```

**Hardware validation points:**
- S7PCIEPHY.pcie_phy._link_status register monitoring
- LTSSM state transitions logged in LiteScope analyzer (if probe enabled)
- Expected link establishment: <100ms after FPGA power-on

### 5.3 SI5351 Lock Verification

The SI5351 status can be queried:

```
Register 0xE0: Device Status
├── SYS_INIT: System initialization status (bit 7)
├── LOL_B: Loss of Lock for PLLB (bit 5)
├── LOL_A: Loss of Lock for PLLA (bit 4)
├── LOS: Loss of Signal (bit 3)
└── REVID: Revision ID (bits 1-0)

Boot sequence checks:
1. SYS_INIT clears when initialization complete
2. LOL_A/LOL_B remain low when PLLs locked
3. LOS only relevant if using external clock input

I2C error handling:
- I2C ACK/NACK detection
- Timeout handling (1 second wait max)
- Retry logic with exponential backoff
```

### 5.4 AD9361 Initialization Verification

The AD9361 provides status signals and register access for self-test:

```c
/* Hardware Status Pins (CSR_AD9361_STAT) */
status_pins = {
    bit[0]: ALERT_B (Overload/AGC alert)
    bit[1]: ENABLE (Device enabled)
    bit[2]: TXNRX (TX/RX mode indicator)
    bit[3-7]: Reserved
}

/* Initialization Verification Steps */
1. Device ID Check (Register 0x00, 0x01)
   Expected: 0x8 (AD9361 ID)
   
2. Revision ID Check (Register 0x03, 0x04)
   Expected: 0x0 (Engineering sample) or 0x1 (Production)
   
3. Synthesizer VCO Calibration Status
   - TX Synth VCO calibration complete (Register 0x4A)
   - RX Synth VCO calibration complete (Register 0x4A)
   - Calibration timeout: 10ms per synth
   
4. Reference Clock Detection
   - Clock input frequency validation
   - PLL lock status check
   - Frequency offset tolerance: ±10% acceptable
   
5. Data Path Loopback Test (BIST)
   - Internal loopback mode enabled
   - PRBS pattern generated and monitored
   - BER (Bit Error Rate) measurement
   
6. Gain Control Verification
   - AGC state machine status
   - Gain word update rate
   - Power detection frequency response
```

### 5.5 DMA Initialization Self-Test

```c
/* DMA Channel Verification */
for each DMA channel {
    1. Allocate reader and writer coherent DMA buffers
       - Total: 8 buffers × 4KB × 2 (reader + writer) = 64KB per channel
       - Verify allocation succeeded
       
    2. Program DMA descriptors
       - Reader descriptor table
       - Writer descriptor table
       - Loop configuration
       
    3. Loopback test (if enabled)
       - Enable DMA reader
       - Enable DMA writer with loopback mode
       - Write test pattern to reader buffer
       - Verify pattern appears in writer buffer
       - Disable loopback mode
       
    4. MSI interrupt registration
       - Enable reader interrupt bit
       - Enable writer interrupt bit
       - Verify interrupt delivery under test load
}
```

---

## 6. Fault Detection at Startup

### 6.1 Hardware Faults

**PCIe Link Faults**
```
Detection:
- Monitor LTSSM state machine
- Check link training timeout (expected <100ms)
- Verify negotiated link width matches configuration

Recovery:
- FPGA reset via ICAP reload
- Retry link training up to 3 times
- Fall back to Gen1 if Gen2 fails
```

**Clock Faults**
```
Detection:
- SI5351 Lock Loss (LOL_A, LOL_B)
- Clock measurement out of tolerance
- XADC detects over-temperature (>85°C)

Root Causes:
- Crystal oscillator failure
- PLL tuning voltage rail collapse
- Thermal shutdown
- Incorrect external clock input

Recovery:
- Software: Log fault, attempt reconfiguration
- Hardware: FPGA power cycle required
```

**AD9361 Initialization Faults**
```
Detection:
- Device ID mismatch
- SPI communication timeout
- Synthesizer calibration failure
- Reference clock out of spec

Recovery Steps:
1. Retry SPI read 5 times with 100μs delays
2. Check reference clock frequency
3. Attempt soft reset (ENABLE toggle)
4. If persistent: Full FPGA reset required
```

**DMA Faults**
```
Detection:
- Buffer allocation failure (out of memory)
- DMA timeout (transfer stalls for >1 second)
- MSI interrupt not received
- Buffer overflow/underflow

Handling:
- Log error with buffer index and size
- Deallocate partial buffers
- Return -ENOMEM or -EIO to application
```

### 6.2 Software-Level Fault Detection

**Kernel Driver Faults**
```
Early Detection:
├── PCI device enumeration failure → Return -ENODEV
├── BAR0 mapping failure → Return -ENODEV
├── MSI allocation failure → Return -ENOBUFS
├── DMA buffer allocation failure → Return -ENOMEM
└── Character device creation failure → Return -EACCES

Runtime Detection:
├── Timeout waiting for DMA completion
├── Incorrect interrupt vector received
├── Read/write to invalid CSR addresses
└── Device removal while in use
```

**Application-Level Faults**
```
Device Open:
- Device file permission check
- Device already in use (exclusive lock)

Configuration:
- Invalid frequency (outside TX/RX range)
- Invalid gain setting
- Unsupported sample rate

Data Transfer:
- DMA buffer overflow
- DMA buffer underflow
- Ring buffer wrap-around errors
```

### 6.3 Fault Reporting Mechanisms

**CSR Registers for Status Monitoring**
```
CSR_XADC_BASE:
├── Temperature readout
├── Supply voltage monitoring
└── Over-temperature flag

CSR_CLK_MEASUREMENT_BASE:
├── sys_clk measured frequency
├── pcie_clk measured frequency
├── rfic_clk measured frequency
└── Out-of-spec indicator flags

CSR_PCIE_MSI_VECTOR_ADDR:
└── Currently pending interrupt vector

CSR_IDENTIFIER_MEM_BASE (0-0xFF):
└── Git commit hash and build timestamp for debugging
```

**Kernel Ring Buffer (dmesg)**
```
[ERROR] Device initialization failed: <reason>
[WARN]  Clock frequency out of spec: %d Hz (expected %d ± 1%%)"
[ERROR] DMA buffer allocation failed: No memory available
[INFO]  Device ready after <X>ms
```

**PTP Syslog (if enabled)**
```
PHC clock synchronized with host system
PTM offset calibration: <offset> ns
Link delay measured: <delay> ns
```

---

## 7. Ready State Determination

### 7.1 System Ready Criteria

The system is considered **operational ready** when ALL the following conditions are met:

```python
system_ready = all([
    pll_locked == True,                    # S7PLL locked to reference
    clock_measurement_valid == True,       # All clocks within ±0.1%
    pcie_link_state == "IDLE",             # PCIe L0 active
    si5351_los == 0,                       # SI5351 no loss of signal
    ad9361_device_id == 0x08,              # AD9361 detected
    ad9361_enable == 1,                    # AD9361 transceiver active
    ad9361_txnrx_configured == True,       # TX/RX mode set
    ad9361_synth_calibrated == True,       # VCO calibration complete
    dma_buffers_allocated == True,         # DMA memory ready
    msi_interrupts_enabled == True,        # Interrupt delivery working
    linux_driver_probed == True,           # Kernel module loaded
    ptp_clock_registered == True,          # (optional) Time sync ready
])
```

### 7.2 Readiness Check Sequence

**Hardware Readiness (Gateware)**

```
1. FPGA Configuration Complete
   └─ Time: ~10ms after power-on

2. PLL Lock Detection
   └─ Time: ~50-100ms (S7PLL settling)

3. Clock Measurement Validation
   └─ Checks: sys_clk, pcie_clk, si5351_clk0/1, rfic_clk
   └─ Time: ~100ms

4. PCIe Link Training
   └─ Expected: LTSSM reaches IDLE state
   └─ Time: <100ms (typically 20-40ms)

5. SI5351 Lock Status
   └─ Checks: LOL_A, LOL_B bits in status register
   └─ Time: ~50ms (PLL settling)

6. AD9361 Presence & Initialization
   └─ SPI device ID verification
   └─ Synthesizer calibration: ~100-500ms per synth
   └─ Total time: ~1-2 seconds

7. Time Generator Synchronization
   └─ First PPS edge captured
   └─ Time: ~1 second
```

**Software Readiness (Kernel Driver)**

```
1. Module Initialization
   └─ Class creation, chrdev registration
   └─ Time: <10ms

2. PCI Device Probe
   └─ Device structure allocation
   └─ BAR mapping, revision check
   └─ Time: <50ms

3. IRQ & DMA Allocation
   └─ MSI vector allocation (1-32 vectors)
   └─ Coherent DMA buffer allocation
   └─ Time: <100ms

4. Character Device Creation
   └─ Device nodes created in /dev/m2sdr*
   └─ Time: <10ms

5. Optional Platform Devices
   └─ LiteUART registration
   └─ LiteSATA registration (if present)
   └─ Time: <50ms

6. PTP Clock Registration
   └─ PTP clock device registered as /dev/ptp*
   └─ PTM synchronization initiated (if enabled)
   └─ Time: <100ms

Total Kernel Probe Time: <500ms
```

**Application Readiness**

```
User Application Initialization:
1. Open device file /dev/m2sdr0
   └─ Check permissions, acquire exclusive lock
   
2. Query device capabilities
   └─ Read CSR_CAPABILITY_FEATURES register
   └─ Verify API version compatibility
   
3. Configure RF Parameters
   └─ Set TX/RX frequencies
   └─ Configure sample rate and bandwidth
   └─ Set gain controls
   └─ Time: <100ms (SPI register writes)

4. Enable DMA
   └─ Lock DMA reader and writer channels
   └─ Start DMA writer (device → host)
   └─ Start DMA reader (host → device)
   └─ Enable MSI interrupts
   
5. Validate Data Flow
   └─ Transmit PRBS pattern (internal loopback)
   └─ Verify pattern detection
   └─ Measure BER
   
Application Ready: Data transfers begin
```

### 7.3 Ready State Indicators

**Hardware Status Registers**

```c
/* Check hardware readiness in software */
uint32_t check_system_ready(m2sdr_context *ctx) {
    uint32_t ready_flags = 0;
    uint32_t value;
    
    /* Check PCIe link state */
    value = m2sdr_readl(ctx, CSR_PCIE_PHY_LINK_STATUS);
    if ((value >> 8) & 0xF == 0) {  // LTSSM = IDLE
        ready_flags |= READY_PCIE_LINK;
    }
    
    /* Check SI5351 lock status */
    value = m2sdr_si5351_i2c_read(..., 0xE0);  // Device Status
    if ((value & 0x30) == 0) {  // LOL_A, LOL_B = 0 (locked)
        ready_flags |= READY_SI5351_PLL;
    }
    
    /* Check AD9361 status */
    value = m2sdr_readl(ctx, CSR_AD9361_STAT);
    if (value & (1 << 1)) {  // ENABLE bit set
        ready_flags |= READY_AD9361;
    }
    
    /* Check clock frequencies */
    value = m2sdr_readl(ctx, CSR_CLK_MEASUREMENT_CLK0_VALUE);
    if ((value > 38.4e6 * 0.999) && (value < 38.4e6 * 1.001)) {
        ready_flags |= READY_CLK_MEASUREMENT;
    }
    
    /* Check DMA channels */
    value = m2sdr_readl(ctx, CSR_PCIE_DMA0_READER_ENABLE);
    if (value) {
        ready_flags |= READY_DMA_READER;
    }
    
    return ready_flags;
}
```

**Startup Time Summary**

```
Total System Boot Time: ~2-3 seconds

0ms     - FPGA power-on
10ms    - Configuration complete
50-100ms - PLL locked, clocks stable
100ms   - PCIe link trained (L0)
500ms   - SI5351 configured, locked
1-2s    - AD9361 synthesizer calibrated
1s      - Time generator synchronized
1-2s    - Linux kernel boots (depends on kernel config)
<500ms  - Kernel driver probes
<100ms  - Application device open and configure
```

### 7.4 Timeout Configuration

Recommended timeouts for reliability:

```c
#define TIMEOUT_PLL_LOCK              100  /* ms */
#define TIMEOUT_PCIE_LINK_TRAINING    200  /* ms */
#define TIMEOUT_SI5351_LOCK            50  /* ms */
#define TIMEOUT_AD9361_INIT           2000 /* ms */
#define TIMEOUT_AD9361_SYNTH_CAL      1000 /* ms per synthesizer */
#define TIMEOUT_TIME_GEN_SYNC         2000 /* ms */
#define TIMEOUT_DMA_TRANSFER          5000 /* ms */
#define TIMEOUT_SPI_OPERATION          100 /* ms */
#define TIMEOUT_I2C_OPERATION         1000 /* ms */
```

---

## 8. Key Implementation Files Reference

### Gateware (Migen/Python)

| File | Purpose |
|------|---------|
| `litex_m2sdr.py` | Main SoC definition, CRG, component integration |
| `gateware/capability.py` | Hardware capability reporting |
| `gateware/si5351.py` | SI5351 clock generator I2C controller |
| `gateware/ad9361/core.py` | AD9361 RFIC top-level module |
| `gateware/ad9361/phy.py` | AD9361 PHY (DDR serialization/deserialization) |
| `gateware/ad9361/spi.py` | AD9361 SPI master interface |
| `gateware/time.py` | Time generator (100 MHz counter, PPS) |
| `gateware/measurement.py` | Multi-clock frequency measurement |
| `gateware/pps.py` | Pulse-per-second generator |

### Kernel Driver (C)

| File | Purpose |
|------|---------|
| `software/kernel/main.c` | PCIe driver, DMA, MSI, PTP support |
| `software/kernel/liteuart.c` | UART driver integration |
| `software/kernel/litesata.c` | SATA driver integration |

### User Software (C)

| File | Purpose |
|------|---------|
| `software/user/libm2sdr/m2sdr_config.h` | Default register configs |
| `software/user/libm2sdr/m2sdr_si5351_i2c.c` | SI5351 I2C sequencer |
| `software/user/libm2sdr/m2sdr_ad9361_spi.c` | AD9361 SPI register access |
| `software/user/ad9361/ad9361_api.c` | AD9361 driver initialization |
| `software/user/ad9361/ad9361.c` | AD9361 register operations |

---

## Summary Table: Initialization Stages

| Stage | Duration | Key Activities | Status Check |
|-------|----------|-----------------|--------------|
| **FPGA Config** | 10ms | Bitstream load | Configuration done |
| **Clock Setup** | 100ms | PLL lock, CRG init | PLL lock bit set |
| **PCIe Training** | 50-100ms | Link training | LTSSM = IDLE |
| **SI5351 Init** | 50-100ms | I2C config, PLL lock | LOL_A/B = 0 |
| **AD9361 Init** | 1-2s | SPI config, synth calib | Device ID = 0x8 |
| **Time Sync** | 1-2s | PPS capture | First PPS received |
| **Linux Boot** | 1-2s | Kernel load, init | Login prompt |
| **Driver Probe** | <500ms | DMA alloc, IRQs | /dev/m2sdr* exists |
| **App Ready** | <100ms | Device config | Data flow begins |

**Total: ~2-4 seconds from power-on to application ready**

