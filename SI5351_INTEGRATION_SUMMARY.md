# SI5351 Clock Generator - Integration Summary
## LiteX-M2SDR Reference Architecture

---

## Document Overview

This directory contains three comprehensive documents on the SI5351 clock generator integration:

1. **SI5351_ANALYSIS.md** - High-level architecture and system integration
2. **SI5351_TECHNICAL_REFERENCE.md** - Low-level implementation details and code examples
3. **SI5351_INTEGRATION_SUMMARY.md** - This document (quick reference)

---

## Quick Reference

### SI5351 Overview
- **Function**: Programmable 8-output clock generator for RF applications
- **Interface**: I2C (address 0x60)
- **Primary Outputs**: CLK0 (38.4 MHz), CLK1 (100 MHz), CLK4 (38.4 MHz)
- **Input Source**: 25 MHz onboard XO or 10 MHz external clock
- **VCO**: PLLB configured to 844.8 MHz

### Hardware Pins
```
I2C Control:
  - SCL (Pin AA20): I2C clock
  - SDA (Pin AB21): I2C data
  
Enable/Input:
  - SSEN/CLKIN (Pin W22): Spread spectrum enable or external clock input
  
Tuning:
  - PWM (Pin W19): VCXO fine-tune voltage (analog)

Clock Outputs:
  - CLK0 (Pin J19): 38.4 MHz
  - CLK1 (Pin E19): 100 MHz (Time Reference)
  - CLK4 (optional): 38.4 MHz auxiliary
```

### Software CSR Registers
```
SI5351_CONTROL (bit-mapped):
  [0]   version: 0=SI5351B, 1=SI5351C
  [1]   clkin_src: 0=FPGA 10MHz, 1=external uFL
  [2]   ss_en: spread spectrum enable (B version only)
  [8]   seq_reset: sequencer reset pulse

SI5351_STATUS:
  [8]   seq_done: initialization sequencer done flag
```

### Gateware Components

| Component | Function | Configuration |
|-----------|----------|----------------|
| **LiteI2C** | I2C master | 100 kHz, 8-byte TX/RX FIFOs |
| **LiteI2CSequencer** | Auto-init | 35-register sequence, hardcoded |
| **PWM** | VCXO tune | 61 kHz, 50% default duty cycle |
| **BUFGMUX** | Clock select | Mux FPGA 10MHz / external 10MHz |
| **DDROutput** | Enable signal | Version-dependent control |

---

## System Architecture

### Clock Domain Hierarchy
```
FPGA 100MHz
    ↓
CRG (Clock Generator)
    ├─ System PLL → cd_sys (125 MHz)
    ├─ → cd_clk10 (10 MHz) ← SI5351 input
    ├─ → cd_clk200 (200 MHz)
    └─ → slave PLLs (Ethernet, SATA, optional)

SI5351 Clock Generator
    Input: cd_clk10 or external sync_clk_in
    ├─ PLLB: 844.8 MHz VCO
    │   ├─ MS0 → CLK0 (38.4 MHz)
    │   ├─ MS1 → CLK1 (100 MHz)
    │   └─ MS4 → CLK4 (38.4 MHz)
    └─ Outputs to:
        ├─ AD9361 RF transceiver (CLK0/CLK1)
        ├─ TimeGenerator (CLK1 → 100 MHz timebase)
        └─ Test/monitoring (CLK0, CLK4)
```

### Data Flow: Initialization
```
Power-up
    ↓
Gateware Sequencer (auto)
    ├─ 35-register initialization sequence
    ├─ Programmed via I2C
    └─ Sets seq_done flag when complete
    ↓
Software (optional):
    ├─ Poll seq_done or wait fixed time
    ├─ Optionally reprogram for different frequencies
    └─ Measure actual output frequencies
```

---

## Key Implementation Details

### 1. Dual Initialization Paths

**Gateware Path (Automatic)**
- Hardcoded 35-register sequence
- Executes automatically after reset
- Configures: 844.8 MHz VCO, outputs enabled, default dividers
- No software intervention required

**Software Path (Dynamic)**
- m2sdr_si5351_i2c_config() function
- Requires SYS_INIT status check
- Supports multiple predefined configurations
- Can reprogram PLL and dividers at runtime

### 2. Register Map (Simplified)

```
0x00-0x01: Status and interrupt flags
0x02-0x04: Interrupt masks and PLL control
0x07:      I2C address (fixed)
0x0F:      PLLB input source (XTAL vs CLKIN)
0x10-0x17: Output control (CLK0-CLK7)
0x22-0x29: PLLB configuration (VCO frequency)
0x2A-0x31: MS0 configuration (CLK0 divider)
0x32-0x39: MS1 configuration (CLK1 divider)
0x4A-0x51: MS4 configuration (CLK4 divider)
0x95-0x9B: Spread spectrum control
0xA2-0xA4: VCXO parameters (fine-tune)
0xB7:      Crystal load capacitance
```

### 3. Clock Output Configurations

Four supported VCO+Divider combinations:

**Config 1: XO-based 38.4/100 MHz (default)**
- Input: 25 MHz XO
- VCO: 844.8 MHz
- Dividers: 22 (38.4 MHz), 8.448 (100 MHz)
- Use case: Standard operation

**Config 2: CLKIN-based 38.4/100 MHz**
- Input: 10 MHz external (disciplined)
- VCO: 844.8 MHz
- Same dividers as Config 1
- Use case: GPS/OCXO discipline

**Config 3: XO-based 40/100 MHz (integer)**
- Input: 25 MHz XO
- VCO: 800 MHz (integer multiple)
- Dividers: 20 (40 MHz), 8 (100 MHz)
- Use case: Lower jitter, simpler math

**Config 4: CLKIN-based 40/100 MHz**
- Input: 10 MHz external
- VCO: 800 MHz
- Use case: Synchronized 40 MHz

### 4. PWM-Based Tuning

The VCXO can be fine-tuned via analog voltage:
- PWM frequency: 61 kHz
- Duty cycle: 0-100% (0-2048 steps)
- Default: 50% (1024/2048)
- Output voltage: 0-3.3V via RC low-pass filter
- Tuning range: ±100 ppm (typical)

**SI5351B**: PWM actively controlled
**SI5351C**: PWM held constant at 1 (no tuning required)

### 5. TimeGenerator Integration

SI5351 CLK1 (100 MHz) provides the frequency reference for the system timer:
- Resolution: 10 ns per tick (1e9/100e6)
- Data format: Q8.24 fixed-point
- Synchronized via CDC (Clock Domain Crossing)
- Used for: Timestamping, synchronization, PPS generation

---

## Configuration Registers Deep Dive

### PLLB Frequency Calculation

```
VCO_freq = Input_freq * (a + b/c)

Where:
  a = integer multiplier (0-127)
  b = fractional numerator (0-1,048,575)
  c = fractional denominator (0-1,048,575)

Default (844.8 MHz from 25 MHz XO):
  a = 42
  b = 2568 (0x40*256 + 0x00)
  c = 6627024 (0x0EE5F5BC)
  Result: 25 * (42 + 2568/6627024) = 844.8 MHz
```

### Output Divider Calculation

```
Output_freq = VCO_freq / (p + q/r)

Where:
  p = integer divider (4-900)
  q = fractional numerator (0-1,048,575)
  r = fractional denominator (0-1,048,575)

For 38.4 MHz output from 844.8 MHz VCO:
  p = 22, q = 0, r = 1
  Result: 844.8 / 22 = 38.4 MHz

For 100 MHz output (fractional):
  p = 8, q = 0.448*denominator
  Result: 844.8 / 8.448 = 100 MHz
```

### Output Control Register Format (0x10-0x17)

```
0x2D = 0b 0 0 1 0 1 1 0 1
         │ │ │ │ │ └─ Multisynth source (01)
         │ │ │ │ └──── Output format (01)
         │ │ │ └─────── Drive strength (01 = 4mA)
         │ │ └────────── Invert output (0)
         │ └──────────── Integer mode (0)
         └───────────── (reserved)

0x8C = 0b 1 0 0 0 1 1 0 0
       = Output disabled (powered down)
```

---

## I2C Transaction Details

### Write Transaction (Register Address + Data)

```
START → ADDR(0xC0) → ACK → REG_ADDR → ACK → DATA → ACK → STOP
│                    │     └─────────────────────────────┬──────┘
└────────────────────┘                                   │
   Register 0xAD write                         One 16-bit word
   with slave 0x60
```

**Register 0xAD with data 0x42:**
```
RXTX value written: 0xAD42
  High byte (0xAD): Register address
  Low byte (0x42):  Data value
```

### Read Transaction (Address → Data)

```
START → ADDR(0xC0) → ACK → REG_ADDR → ACK → RESTART → ADDR(0xC1) → ACK → DATA → NACK → STOP
│                    │     └─────────────────────────┬──────────────┐
└────────────────────┘                               │              │
   Write phase (TX=1)                   Read phase (RX=1)
```

---

## Testing and Verification

### Minimal Verification Checklist

1. **I2C Communication**
   - [ ] SI5351 responds to I2C reads on address 0x60
   - [ ] SI5351 responds to writes (status changes)
   - [ ] No NACK errors on transactions

2. **Power-Up Sequence**
   - [ ] Gateware sequencer completes (seq_done flag)
   - [ ] Status register shows SYS_INIT cleared
   - [ ] Status register shows PLL locked (LOL_B = 0)

3. **Clock Outputs**
   - [ ] CLK0 present and ~38.4 MHz
   - [ ] CLK1 present and ~100 MHz
   - [ ] CLK4 present (if enabled) and ~38.4 MHz

4. **Frequency Accuracy**
   - [ ] Measure actual frequencies via test_clks.py
   - [ ] Compare to expected values (±50 ppm tolerance)
   - [ ] Check phase coherence between outputs

5. **Reconfiguration** (optional)
   - [ ] Software can reprogram to 40 MHz config
   - [ ] PLL relocks without errors
   - [ ] New frequencies verified

### Test Command Examples

```bash
# Test clock frequencies (from test/test_clks.py)
python3 test_clks.py --num 10 --delay 1.0

# Expected output:
#   Measurement 1, Sys Clk: Frequency: 125.00 MHz
#   Measurement 1, PCIe Clk: Frequency: 100.00 MHz
#   Measurement 1, AD9361 Ref: Frequency: 38.40 MHz
```

---

## Common Issues and Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| SI5351 not responding on I2C | Device not powered, wrong address | Check pins AA20/AB21, voltage on pads |
| SYS_INIT stuck high | Initialization error, bad clock input | Check clk10 from CRG, verify XTAL |
| PLL won't lock (LOL_B set) | VCO frequency wrong, bad divider config | Verify register 0x22-0x29 values |
| CLK1 not 100 MHz | MS1 divider misconfigured | Check registers 0x32-0x39 |
| Frequency drifts over time | VCXO not tuned, external reference unstable | Adjust PWM duty cycle, check clkin_src |
| High jitter | Fractional dividers in use | Use integer-only configuration (40 MHz) |

---

## Software API Quick Reference

```c
// Initialize SI5351 via software
m2sdr_si5351_i2c_config(conn, SI5351_I2C_ADDR, 
                        si5351_xo_38p4m_config, 
                        sizeof(si5351_xo_38p4m_config)/2);

// Write single register
m2sdr_si5351_i2c_write(conn, SI5351_I2C_ADDR, reg_addr, &data, 1);

// Read single register
m2sdr_si5351_i2c_read(conn, SI5351_I2C_ADDR, reg_addr, &data, 1, true);

// Check device ready
bool ready = m2sdr_si5351_i2c_poll(conn, SI5351_I2C_ADDR);

// Select clock input source (CSR)
si5351_control_write((SI5351_CLKIN_FROM_UFL << 1) | si5351_control_read());
```

---

## References

### Related Files in This Project
- `/home/user/litex_m2sdr/litex_m2sdr/gateware/si5351.py` - Gateware module
- `/home/user/litex_m2sdr/litex_m2sdr_platform.py` - Hardware pins
- `/home/user/litex_m2sdr/litex_m2sdr.py` - System integration (lines 267-281)
- `/home/user/litex_m2sdr/litex_m2sdr/software/user/libm2sdr/m2sdr_si5351_i2c.c` - Software driver
- `/home/user/litex_m2sdr/litex_m2sdr/software/user/libm2sdr/m2sdr_config.h` - Register configs
- `/home/user/litex_m2sdr/test/test_clks.py` - Frequency measurement utility

### External Documentation
- Silicon Labs SI5351A/B/C Datasheet (in `/home/user/litex_m2sdr/doc/si5351/`)
- LiteI2C documentation (LiteX project)
- Xilinx 7-Series BUFGMUX primitive guide

---

## Document Revision

- **Date**: 2025-11-17
- **Status**: Comprehensive Analysis
- **Coverage**: 
  - SI5351 architecture and integration ✓
  - I2C control interface ✓
  - Clock configuration and PLL settings ✓
  - PWM-based frequency control ✓
  - Multi-output clock synthesis ✓
  - Integration with main system clocking ✓
  - Gateware implementation ✓
  - Software driver details ✓
  - Hardware pin definitions ✓
  - Timing constraints ✓
  - Debugging procedures ✓

