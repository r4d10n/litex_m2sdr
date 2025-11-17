# LiteX-M2SDR Clock Architecture - Quick Reference Guide

## Clock Frequency Summary

| Clock Domain | Frequency | Period | Source | Purpose |
|---|---|---|---|---|
| **System Clock** | 125 MHz | 8.0 ns | CRG PLL | Main FPGA clock |
| **Clock 10** | 10 MHz | 100 ns | CRG PLL | SI5351 input |
| **Clock 200** | 200 MHz | 5.0 ns | CRG PLL | IDELAY reference |
| **SI5351 VCO** | 844.8 MHz | 1.184 ns | SI5351 PLLB | Internal synthesis |
| **SI5351 CLK0** | 38.4 MHz | 26.04 ns | SI5351 MS0 | AD9361 reference |
| **SI5351 CLK1** | 100 MHz | 10.0 ns | SI5351 MS1 | Time generator reference |
| **Time Generator** | 100 MHz | 10.0 ns | SI5351 CLK1 | 10 ns precision |
| **AD9361 RX_CLK** | 245.76 MHz | 4.07 ns | AD9361 output | RF sampling clock |
| **AD9361 RX_CLK (OvSamp)** | 491.52 MHz | 2.04 ns | AD9361 output | Oversampling mode |
| **PCIe RefClk** | 100 MHz | 10.0 ns | M.2 connector | PCIe reference |
| **Ethernet RefClk** | 125 MHz | 8.0 ns | CRG PLL | Ethernet PHY |
| **SATA RefClk** | 150 MHz | 6.67 ns | CRG PLL | SATA PHY |
| **PWM (VCXO tune)** | ~61 kHz | 16.4 μs | PWM module | Fine frequency tuning |

---

## Clock Domain Dependency Tree

```
100 MHz Crystal Oscillator
├── CRG Primary PLL (S7PLL)
│   ├── 125 MHz (sys_clk) - System clock
│   ├── 10 MHz (clk10) - SI5351 input
│   ├── 200 MHz (clk200) - IDELAY reference
│   └── 100 MHz (clk100) - PLL feedback
│
├── SI5351 Clock Generator (I2C programmable)
│   ├── PLLB VCO: 844.8 MHz
│   │   ├── CLK0: 38.4 MHz (÷22 divider)
│   │   ├── CLK1: 100 MHz (÷8.448 divider)
│   │   └── CLK4: 38.4 MHz (÷22 divider)
│   └── VCXO Tuning: PWM-modulated analog voltage
│
├── Time Generator (from SI5351 CLK1, 100 MHz)
│   └── cd_time: 100 MHz precision time reference
│
├── AD9361 RFIC (recovers RX_CLK)
│   └── cd_rfic: 245.76 MHz RF sampling clock
│
├── PCIe PHY (from M.2 RefClk)
│   ├── refclk_pcie: 100 MHz
│   └── PCIe link clocks (2.5 or 5.0 Gbps)
│
├── Ethernet PHY (optional)
│   └── 125 MHz (1000basex) or 312.5 MHz (2500basex)
│
└── SATA PHY (optional)
    └── 150 MHz SATA reference
```

---

## SI5351 Configuration Details

### Default: 25 MHz XO → 844.8 MHz VCO

```
PLL Multiplier Calculation:
  VCO Frequency = 844.8 MHz
  Input Frequency = 25 MHz (internal XO)
  Multiplier = 844.8 / 25 = 33.792
  
  Register Values:
    a = 42 (integer part)
    b = 16384 (numerator)
    c = 0x0EE5F5BC (denominator)
    Result: 42 + (16384 / 249316796) ≈ 33.792

Output Dividers:
  CLK0 = VCO / 22 = 844.8 / 22 = 38.4 MHz
  CLK1 = VCO / 8.448 = 844.8 / 8.448 = 100 MHz
  CLK4 = VCO / 22 = 844.8 / 22 = 38.4 MHz
```

### Alternative: 10 MHz External → 844.8 MHz VCO

```
PLL Multiplier:
  Multiplier = 844.8 / 10 = 84.48
  Register 0x0F = 0x08 (CLKIN source selected)
```

---

## Timing Constraints Applied

### Period Constraints

```python
clk100:          10.0 ns   (100 MHz)
si5351_clk0:     26.04 ns  (38.4 MHz)
si5351_clk1:     10.0 ns   (100 MHz)
sync_clk_in:     100.0 ns  (10 MHz)
ad9361 rfic_clk: 4.07 ns   (245.76 MHz)
eth_phy:         Variable  (125/312.5 MHz)
jtagbone:        50.0 ns   (20 MHz)
```

### False Path Constraints

Async clock domain crossings marked as FALSE PATH:
- sys_clk ↔ clk10 (CRG outputs)
- si5351_clk0 ↔ sys_clk
- si5351_clk1 ↔ sys_clk
- ad9361 rfic_clk ↔ sys_clk
- pcie_clk ↔ sys_clk (all PCIE generated clocks)
- eth_clk ↔ sys_clk
- jtagbone_clk ↔ sys_clk

---

## Clock Domain Crossing (CDC) Protection

### Synchronizers Used

| Direction | Type | Stages | Latency |
|---|---|---|---|
| sys → time | PulseSynchronizer | 2-3 | 10-15 ns |
| time → sys | MultiReg | 2-3 | 10-15 ns |
| sys → rfic | stream.ClockDomainCrossing | 2-3 | 12-24 ns |
| rfic → sys | stream.ClockDomainCrossing | 2-3 | 12-24 ns |
| All others | False Path | N/A | Intentional async |

---

## AD9361 RF Sampling Clock Details

### Clock Recovery Path

```
AD9361 RX_CLK (245.76 MHz differential LVDS)
    ↓
IBUFDS (differential input buffer)
    ↓
rx_clk_ibufds (single-ended FPGA signal)
    ↓
BUFG (global clock buffer)
    ↓
ClockSignal("rfic") - cd_rfic clock domain
    ↓
AsyncResetSynchronizer - async reset domain crossing
    ↓
Used for all RX/TX data paths (PHY, buffers, CDC)
```

### Sample Timing (245.76 MHz, 1R1T mode)

```
Period: 4.07 ns

Clock Edges 0-7 = One complete I/Q sample cycle

Edge 0 (0.0 ns):   IA[11:6]  MSBs
Edge 1 (4.07 ns):  IA[5:0]   LSBs
Edge 2 (8.14 ns):  QA[11:6]  MSBs
Edge 3 (12.21 ns): QA[5:0]   LSBs
Edge 4 (16.28 ns): IB[11:6]  MSBs (2R2T only)
Edge 5 (20.35 ns): IB[5:0]   LSBs (2R2T only)
Edge 6 (24.42 ns): QB[11:6]  MSBs (2R2T only)
Edge 7 (28.49 ns): QB[5:0]   LSBs (2R2T only)

Sample Rate = 245.76 MHz / 8 = 30.72 MSPS (1R1T)
Sample Rate = 245.76 MHz / 4 = 61.44 MSPS (2R2T)
Oversampling: 491.52 MHz → 122.88 MSPS
```

---

## External Reference Input (10 MHz)

### Specifications

- **Connector**: uFL
- **Signal Name**: sync_clk_in
- **FPGA Pin**: V13
- **I/O Standard**: LVCMOS33 (3.3V)
- **Frequency**: 10.000 MHz ±10 ppm
- **Amplitude**: 1.5V - 3.3V logic levels
- **Jitter**: < 100 ns RMS (recommended)

### Selection via BUFGMUX

```
CSR SI5351_CONTROL register, Bit 1: clkin_src

0b0 = SI5351_CLKIN_FROM_FPGA (default)
      BUFGMUX → ClockSignal("clk10") from CRG PLL
      
1b1 = SI5351_CLKIN_FROM_UFL
      BUFGMUX → platform.request("sync_clk_in")
      SI5351 registers: 0x0F = 0x08 (CLKIN source)
```

### Typical Sources

| Source | Frequency Accuracy | Best For |
|---|---|---|
| Board Oscillator | ±50 ppm | Standalone operation |
| TCXO | ±1 ppm | Mobile applications |
| GPSDO | ±0.1 ppm | Precision timing |
| Rubidium Clock | ±0.1 ppb | Laboratory reference |
| Cesium Clock | ±1 ppb | Primary standard |

---

## Time Generator Operation

### Time Reference (100 MHz from SI5351 CLK1)

```
Clock: 100 MHz (10 ns period)
Counter: Free-running 64-bit
Resolution: 10 ns per tick
Fractional Resolution (Q8.24 format): 0.596 ps per LSB

Time Increment Register:
  Default: 10 ns per cycle = 0xA0_0000 in Q8.24 format
  Integer part: 10 ns
  Fractional part: 0.000

Software Control:
  - Enable/disable time counter
  - Write time value (direct load)
  - Adjust time offset (±drift correction)
  - Sync to PPS (pulse-per-second)
```

---

## Clock Measurement System

### Available Measurements

```python
CLOCKS = {
    "clk0": "Sys Clk (125 MHz)",
    "clk1": "PCIe Clk",
    "clk2": "AD9361 Ref Clk (38.4 MHz)",
    "clk3": "AD9361 Data Clk (245.76 MHz)",
    "clk4": "Time Ref Clk (100 MHz)",
}

# Usage from test_clks.py
frequency = clock_driver.update()  # Returns MHz
```

### Expected Results

```
clk0: 125.00 ±0.1% MHz
clk1: Variable (PCIe dependent)
clk2: 38.40 ±10 ppm MHz (SI5351 CLK0)
clk3: 245.76 ±50 ppm MHz (AD9361 RX_CLK)
clk4: 100.00 ±10 ppm MHz (SI5351 CLK1, time reference)
```

---

## Jitter and Phase Noise Budget

| Stage | Jitter | Impact |
|---|---|---|
| External 100 MHz oscillator | < 100 ps RMS | Board-level |
| CRG PLL multiplication | < 200 ps RMS | x1.25 multiplier |
| SI5351 PLLB (844.8 MHz VCO) | < 1 ns RMS | Fractional-N noise |
| SI5351 CLK0 (38.4 MHz, ÷22) | < 1 ps RMS | Integer divider |
| SI5351 CLK1 (100 MHz, ÷8.448) | < 2 ps RMS | Fractional divider |
| AD9361 RX_CLK (245.76 MHz) | < 5 ps RMS | Recovered clock |
| Time Generator (100 MHz) | < 10 ns | For nanosecond precision |

---

## Constraint Files and Locations

| File | Purpose |
|---|---|
| `/home/user/litex_m2sdr/litex_m2sdr_platform.py` | Platform timing constraints (period constraints) |
| `/home/user/litex_m2sdr/litex_m2sdr.py` | SoC clock integration (false paths, module instances) |
| `/home/user/litex_m2sdr/litex_m2sdr/gateware/si5351.py` | SI5351 module (I2C sequencer, BUFGMUX, PWM) |
| `/home/user/litex_m2sdr/litex_m2sdr/gateware/time.py` | Time generator module (clock domain creation) |
| `/home/user/litex_m2sdr/litex_m2sdr/gateware/measurement.py` | Clock measurement infrastructure |
| `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/phy.py` | AD9361 PHY (RX_CLK recovery, DDR capture) |
| `/home/user/litex_m2sdr/litex_m2sdr/gateware/qpll.py` | Shared QPLL for PCIe/Ethernet/SATA |
| `/home/user/litex_m2sdr/test/test_clks.py` | Runtime frequency measurement test |

---

## Software Interface (C Library)

### SI5351 Control

```c
// Select clock input source
m2sdr_si5351_i2c_write(conn, 0x60, 0x0F, &value, 1);
// value = 0x00 for XO, 0x08 for CLKIN

// Configure VCXO tuning (via PWM)
csr_write(CSR_PWM_WIDTH_ADDR, duty_cycle);  // 0-2048

// Read/write SI5351 registers via I2C
m2sdr_si5351_i2c_read(conn, 0x60, reg_addr, &data, 1, stop);
m2sdr_si5351_i2c_write(conn, 0x60, reg_addr, &data, 1);
```

### Time Generator Control

```c
// Read current time
time_value = csr_read(CSR_TIME_GEN_READ_TIME_ADDR);

// Write time value
csr_write(CSR_TIME_GEN_WRITE_TIME_ADDR, time_ns);
csr_write(CSR_TIME_GEN_CONTROL_ADDR, WRITE_PULSE);

// Enable/disable time counter
csr_write(CSR_TIME_GEN_CONTROL_ADDR, ENABLE | WRITE);

// Synchronize to PPS
csr_write(CSR_TIME_GEN_CONTROL_ADDR, SYNC_ENABLE);
```

---

## Key Implementation Files

### Clock Domain Definition
- `/home/user/litex_m2sdr/litex_m2sdr.py` (lines 68-86: CRG class, lines 151-196: csr_map)

### SI5351 Sequencer
- `/home/user/litex_m2sdr/litex_m2sdr/gateware/si5351.py` (lines 42-132: SI5351_I2C_SEQUENCE)

### Time Generator
- `/home/user/litex_m2sdr/litex_m2sdr/gateware/time.py` (lines 17-67: TimeGenerator class)

### AD9361 Clock Recovery
- `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/phy.py` (RX_CLK IBUFDS, BUFG instances)

### Timing Constraints
- `/home/user/litex_m2sdr/litex_m2sdr_platform.py` (lines 240-243: period constraints)
- `/home/user/litex_m2sdr/litex_m2sdr.py` (multiple add_false_path_constraints calls)

---

## Troubleshooting Guide

### High Jitter on SI5351 Outputs
- Check I2C sequencer completion (CSR SI5351_STATUS.seq_done)
- Verify PLL lock status (SI5351 register 0x00, bits 5-6)
- Ensure VCXO capacitance loading is correct (register 0xB7)

### AD9361 Clock Not Stable
- Verify SI5351 CLK0 is reaching AD9361 CLKIN pin
- Check AD9361 PLL lock indicators via SPI
- Measure RX_CLK frequency (should be 245.76 MHz)

### Time Counter Drift
- Verify SI5351 CLK1 frequency (100 MHz nominal)
- Check time_inc register (should be 0xA0_0000 for 10 ns)
- Enable sync_enable for PPS alignment if available

### PCIe Link Training Failures
- Verify REFClk (100 MHz) is present from host
- Check QPLL lock status in PCIe logs
- Ensure false path constraints prevent timing violations

---

**Last Updated**: November 17, 2025
**Document Version**: 1.0
**Status**: Comprehensive Reference

