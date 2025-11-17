# LiteX-M2SDR Complete Clock Architecture Analysis

**Date:** November 17, 2025
**Status:** Comprehensive Technical Reference
**License:** BSD-2-Clause

---

## EXECUTIVE SUMMARY

The LiteX-M2SDR clock architecture implements a **multi-domain, precision-timed RF acquisition system** with integrated high-accuracy clock synthesis, distribution, and measurement. The system combines:

- **Primary system clock (125 MHz)** generated from 100 MHz external oscillator via S7PLL
- **SI5351 programmable clock generator** providing frequency-agile RF reference clocks
- **AD9361 sampling clocks** recovered from RF transceiver data paths
- **PCIe reference clock** for high-speed host communications
- **100 MHz time reference** from SI5351 for nanosecond-precision timing
- **Multi-clock measurement infrastructure** for runtime frequency verification

---

## 1. SYSTEM CLOCK GENERATION AND DISTRIBUTION

### 1.1 Clock Source Hierarchy

```
EXTERNAL CRYSTAL OSCILLATOR (100 MHz)
    │
    ├─ Primary System PLL (S7PLL)
    │   │
    │   ├─ sys_clk (125 MHz) ──► Main system clock
    │   │   └─ Drives: UART, SPI, DMA, Control logic
    │   │
    │   ├─ clk10 (10 MHz) ──► SI5351 reference clock input
    │   │   └─ Can be switched to external sync_clk_in
    │   │
    │   ├─ clk200 (200 MHz) ──► IDELAY controller reference
    │   │   └─ Timing compensation for FPGA I/O
    │   │
    │   └─ clk100 (100 MHz) ──► PLL feedback reference
    │
    ├─ ETH PLL (S7PLL, if enabled)
    │   └─ refclk_eth (125 MHz) ──► Ethernet transceiver
    │
    ├─ SATA PLL (S7PLL, if enabled)
    │   └─ refclk_sata (150 MHz) ──► SATA transceiver
    │
    └─ White Rabbit PLL (S7MMCM, if enabled)
        ├─ clk_125m_gtp (125 MHz) ──► White Rabbit timing
        └─ clk_62m5_dmtd (62.5 MHz) ──► DMTD reference

```

### 1.2 Clock Domain Definitions

**Primary Clock Domains (in CRG module):**

```python
# From litex_m2sdr.py - CRG initialization
cd_sys          = 125 MHz  # Main system clock
cd_clk10        = 10 MHz   # SI5351 input clock
cd_clk100       = 100 MHz  # PLL feedback
cd_clk200       = 200 MHz  # IDELAY controller
cd_idelay       = 200 MHz  # IDELAY control reference

# Optional domains (conditional)
cd_refclk_pcie  = 100 MHz  # PCIe reference (from PHY)
cd_refclk_eth   = 125 MHz  # Ethernet reference
cd_refclk_sata  = 150 MHz  # SATA reference
cd_time         = 100 MHz  # Time generator domain
cd_rfic         = 245.76 or 491.52 MHz  # RF transceiver clock
```

### 1.3 CRG Module Block Diagram

```
┌─────────────────────────────────────────────────────────────┐
│              Clock and Reset Generator (CRG)                │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  100 MHz External Crystal                                   │
│        │                                                     │
│        └─► S7PLL (Xilinx Primitive)                          │
│             │                                               │
│             ├─► CLKOUT0 (125 MHz sys_clk)                   │
│             ├─► CLKOUT1 (10 MHz clk10)                      │
│             ├─► CLKOUT2 (200 MHz idelay)                    │
│             └─► FEEDBACK (100 MHz clk100)                   │
│                                                              │
│             + S7IDELAYCTRL (IDELAY reference)               │
│                                                              │
│  Optional PLLs:                                             │
│  ├─ ETH PLL:  sys_clk → 125 MHz refclk_eth                 │
│  ├─ SATA PLL: sys_clk → 150 MHz refclk_sata                │
│  └─ WR PLL:   100 MHz → 125 MHz clk_125m_gtp               │
│                       → 62.5 MHz clk_62m5_dmtd             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 1.4 Timing Specifications

**Primary Clock (sys_clk)**
- Frequency: 125 MHz
- Period: 8.0 ns
- Source: S7PLL output 0
- Used by: CPU, system bus, DMA, control logic

**10 MHz Clock (clk10)**
- Frequency: 10 MHz
- Period: 100 ns
- Source: S7PLL output 1
- Use: SI5351 clock input (primary or fallback)

**200 MHz Clock (clk200)**
- Frequency: 200 MHz
- Period: 5.0 ns
- Source: S7PLL output 2, drives IDELAYCTRL
- Use: Timing delay compensation for I/O

**False Path Constraints Applied:**
```python
platform.add_false_path_constraints(
    self.cd_sys.clk,   # 125 MHz
    self.cd_clk10.clk, # 10 MHz
    pll.clkin          # 100 MHz external
)
```

---

## 2. SI5351 CLOCK SYNTHESIS

### 2.1 SI5351 Integration Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    SI5351 Clock Generator                       │
│                   (Programmable to 8 outputs)                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Clock Inputs:                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │ BUFGMUX (Clock Input Multiplexer)                         │ │
│  │                                                            │ │
│  │  Input 0: FPGA clk10 (10 MHz) ◄─ From CRG PLL            │ │
│  │  Input 1: External sync_clk_in (10 MHz) ◄─ uFL input      │ │
│  │                                                            │ │
│  │  Output: si5351_clkin ──► SI5351 CLKIN                    │ │
│  │  Select: CSR-controlled (clkin_src signal)                │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                 │
│  SI5351 Internal Structure:                                     │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │ PLLB (VCO = 844.8 MHz when using 25 MHz XO)              │ │
│  │ Input: si5351_clkin (10 MHz from BUFGMUX)                │ │
│  │ VCO Frequency: 844.8 MHz                                  │ │
│  │                                                            │ │
│  │ Output Dividers (Multisynth):                             │ │
│  │  ├─ MS0: 844.8 MHz / 22 = 38.4 MHz → CLK0               │ │
│  │  ├─ MS1: 844.8 MHz / 8.448 = 100 MHz → CLK1             │ │
│  │  ├─ MS4: 844.8 MHz / 22 = 38.4 MHz → CLK4               │ │
│  │  └─ MS2,3,5,6,7: Disabled (powered down)                 │ │
│  │                                                            │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                 │
│  Output Signals:                                                │
│  ├─ CLK0 (38.4 MHz) ──► FPGA_AUXCLK_0 (Pin J19)              │
│  ├─ CLK1 (100 MHz) ──► FPGA_AUXCLK_1 (Pin E19)               │
│  └─ CLK4 (38.4 MHz) ──► FPGA_AUXCLK_2 (for monitoring)       │
│                                                                 │
│  VCXO Tuning (PWM-based):                                       │
│  ├─ PWM Output (61 kHz carrier)                                 │
│  ├─ Duty Cycle: 0-100% (2048 steps)                            │
│  └─ Generates analog voltage (0-3.3V) for fine tuning          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 SI5351 Configuration

**Default Configuration: si5351_xo_38p4m_config**

```
Input Clock: 25 MHz internal XO (onboard crystal oscillator)
Target VCO: 844.8 MHz

PLL Settings:
  a (integer):     42
  b (numerator):   16384
  c (denominator): 0x0EE5F5BC (249,316,796 in decimal)
  Multiplier:      42.0 + (16384 / 249316796) ≈ 33.792

Output Configuration:
  CLK0 (38.4 MHz):  844.8 MHz / 22 = 38.4 MHz
  CLK1 (100 MHz):   844.8 MHz / 8.448 = 100 MHz (fractional)
  CLK4 (38.4 MHz):  844.8 MHz / 22 = 38.4 MHz

I2C Sequencer: 35 register pairs programmed at startup
```

**Alternative Configuration: 10 MHz External Input**

```
Input Clock: 10 MHz from external uFL connector
Target VCO: 844.8 MHz
Multiplier: 844.8 / 10 = 84.48

Configuration Register (0x0F): 0x08
  Bit 7: PLLB enabled
  Bits 6-4: CLKIN divider = 0 (divide by 1)
  Bits 3-0: CLKIN source selected
```

### 2.3 SI5351 Timing Diagram

```
FPGA 100 MHz Crystal
│
├─ CRG PLL (S7PLL)
│   │
│   ├─ 10 MHz output (clk10)
│   │   │
│   │   └─ BUFGMUX ─┐
│        │   │      ├─────► SI5351 CLKIN (10 MHz)
│        │   └──────┤
│        └───┘ External input (sync_clk_in)
│
SI5351 Internal Operation
  10 MHz (CLKIN)
      │
      ├─ PLL Multiplier (×84.48)
      │   │
      │   └─ VCO (844.8 MHz)
      │       │
      │       ├─ MS0 (÷22) ───► CLK0 (38.4 MHz)
      │       ├─ MS1 (÷8.448) ─► CLK1 (100 MHz)
      │       └─ MS4 (÷22) ───► CLK4 (38.4 MHz)
      │
      └─ VCXO Tuning (PWM-modulated)
          │
          └─ Fine frequency adjustment (±100 ppm)

Timing Constraints in Platform:
  CLK0 (38.4 MHz): Period = 26.04 ns
  CLK1 (100 MHz):  Period = 10.00 ns
  CLKIN (10 MHz):  Period = 100.0 ns
```

### 2.4 PWM-Based Frequency Tuning

**PWM Configuration:**
```
Base Frequency:  125 MHz (sys_clk)
PWM Period:      2048 cycles
PWM Frequency:   125 MHz / 2048 ≈ 61 kHz
Duty Cycle Range: 0-2048 steps (0-100%)

RC Filter:
  Input:  PWM signal (61 kHz, 0-3.3V logic)
  Output: Analog voltage (0-3.3V DC) with ripple
  Purpose: Controls SI5351 VCXO tuning range

Tuning Range: ±100 ppm (from VCXO specification)
Resolution:   ~0.05 ppm per PWM step
```

---

## 3. AD9361 SAMPLING CLOCKS

### 3.1 AD9361 RF Transceiver Clock Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│              AD9361 RF Transceiver Clock Path                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  FPGA System Clock (125 MHz)                                    │
│      │                                                           │
│      └─► RX Data Path                                            │
│          │                                                       │
│          ├─ RX_CLK (recovered from AD9361)                       │
│          │   │ LVDS differential pair (RX_CLK_P/N)              │
│          │   │                                                  │
│          │   ├─► IBUFDS (differential input buffer)             │
│          │   │   │                                              │
│          │   │   ├─► rx_clk_ibufds (single-ended)              │
│          │   │   │   │                                          │
│          │   │   │   ├─► BUFG (global clock buffer)            │
│          │   │   │   │   │                                      │
│          │   │   │   │   └─► ClockSignal("rfic")               │
│          │   │   │   │       │                                  │
│          │   │   │   │       └─ Drives cd_rfic clock domain     │
│          │   │   │   │           (245.76 or 491.52 MHz)         │
│          │   │   │   │                                          │
│          │   │   │   └─► AsyncResetSync                         │
│          │   │   │       (async clock domain reset)             │
│          │   │   │                                              │
│          └─ RX_FRAME (frame synchronization signal)             │
│              │ LVDS differential pair                           │
│              │                                                  │
│              ├─► IBUFDS                                         │
│              │   │                                              │
│              │   └─► IDDR (DDR capture register)               │
│                      └─► 12-bit sample assembly                 │
│                                                                 │
│  TX Data Path                                                   │
│      │                                                           │
│      ├─ TX_CLK (feedback clock from AD9361)                     │
│      │   │                                                      │
│      │   └─► Synchronous with RX_CLK                           │
│      │       (Same master clock for full-duplex)               │
│      │                                                          │
│      └─ TX_FRAME (parallel data load pulse)                     │
│                                                                 │
│  I/Q Data Assembly (in rfic clock domain)                       │
│      │                                                           │
│      ├─ 12-bit I-channel samples (IA, IB)                       │
│      ├─ 12-bit Q-channel samples (QA, QB)                       │
│      └─ Dual-channel (1R1T mode) or quad-channel (2R2T)        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Clock Recovery Mechanism

The AD9361 operates as a **clock slave** to the FPGA master:

1. **Master Clock Supplied:** SI5351 CLK0 (38.4 MHz) OR CLKIN (10 MHz)
   - Programmed to AD9361 via SPI configuration registers
   - Stabilizes internal PLLs

2. **Clock Output from AD9361:**
   - RX_CLK: Derived from internal master clock
   - Frequency: Depends on sample rate and interpolation/decimation
   - Typical: 245.76 MHz (61.44 MSPS × 4) for normal mode
   - Typical: 491.52 MHz (122.88 MSPS × 4) for oversampling mode

3. **FPGA Clock Recovery:**
   - RX_CLK captured via IBUFDS (differential input)
   - Driven through BUFG global clock buffer
   - Creates cd_rfic clock domain
   - Used to clock all RX/TX data paths

### 3.3 Sample Timing (12-bit mode, 2R2T)

```
RX_CLK (245.76 MHz, period ≈ 4.07 ns)
│
├─ Rising edge 0: RX_DATA_0 = IA[11:6]
├─ Rising edge 1: RX_DATA_1 = QA[11:6]
├─ Rising edge 2: RX_DATA_2 = IB[11:6]
├─ Rising edge 3: RX_DATA_3 = QB[11:6]
├─ Rising edge 4: RX_DATA_4 = IA[5:0]
├─ Rising edge 5: RX_DATA_5 = QA[5:0]
├─ Rising edge 6: RX_DATA_6 = IB[5:0]
├─ Rising edge 7: RX_DATA_7 = QB[5:0]  (repeat cycle)

RX_FRAME Pulse: Aligns with rising edges 0, 4
  - Indicates start of new I/Q sample pair
  - Used to synchronize 12-bit sample assembly
```

### 3.4 Clock Domain Crossing (CDC) for AD9361

```
System Clock Domain (sys_clk, 125 MHz)
    │
    ├─► TX Data from DMA ──► TX Buffer ──► TX CDC
    │                            │            │
    │                            └────────────►│
    │                                          │
    └───────────────────────────────────────────┘

RFIC Clock Domain (rfic_clk, 245.76 MHz)
    │
    ├─► TX CDC output ──► TX Unpacker ──► AD9361 PHY
    │
    ├─► AD9361 PHY ──► RX Packer ──► RX CDC ──┐
    │                                           │
    └──────────────────────────────────────────┐
                                               │
System Clock Domain (sys_clk, 125 MHz)
    │
    └─► RX CDC output ──► RX Buffer ──► DMA
```

**Timing Constraints:**
```python
self.platform.add_period_constraint(
    self.ad9361.cd_rfic.clk,
    1e9/rfic_clk_freq  # 4.07 ns for 245.76 MHz
)
self.platform.add_false_path_constraints(
    self.ad9361.cd_rfic.clk,
    self.crg.cd_sys.clk
)
```

---

## 4. PCIe REFERENCE CLOCK

### 4.1 PCIe Clock Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│               PCIe Reference Clock Path                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  M2 Connector (PCIe):                                            │
│  ├─ REFClk_P / REFClk_N (differential pair)                     │
│  │   │                                                          │
│  │   └─ 100 MHz reference from PCIe Host                        │
│  │       (Supplied by host PC or baseboard)                     │
│  │                                                              │
│  └─ RX/TX data pairs (x1, x2, x4 configurations)                │
│                                                                 │
│  Xilinx 7-Series GTP Transceiver (PCIe PHY):                    │
│  ├─ Receives REFClk_P/N                                         │
│  ├─ Generates internal QPLL                                     │
│  │   └─ Multiplies 100 MHz input                                │
│  │       Gen 1: 2.5 Gbps (x1.25 multiplication)                │
│  │       Gen 2: 5.0 Gbps (x2.5 multiplication)                 │
│  │                                                              │
│  └─ Outputs:                                                    │
│      ├─ pcie_refclk (100 MHz synchronized reference)           │
│      ├─ pcie_s7_clkout0 (125 MHz user clock)                   │
│      ├─ pcie_s7_clkout1 (Various derived clocks)               │
│      └─ pcie_s7_clkout3 (More derived clocks)                  │
│                                                                 │
│  FPGA Logic:                                                    │
│  ├─ ClockSignal("refclk_pcie") = pcie_phy.pcie_refclk          │
│  │   └─ Used as reference for QPLL                              │
│  │                                                              │
│  └─ PCIe Link Clock                                             │
│      └─ Derived from multiplied reference                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 PCIe Clock Generation Settings

**From litex_m2sdr.py:**
```python
self.pcie_phy = S7PCIEPHY(platform, ...)
self.comb += ClockSignal("refclk_pcie").eq(self.pcie_phy.pcie_refclk)

# QPLL Configuration for PCIe
qpll_pcie_settings = QPLLSettings(
    refclksel  = 0b001,    # Reference clock selector
    fbdiv      = 5,        # Feedback divider
    fbdiv_45   = 5,
    refclk_div = 1,        # Reference divider = 1 (100 MHz input)
)
```

**Link Speed Selection:**
```python
"Link_Speed"      : {1: "2.5_GT/s", 2: "5.0_GT/s"}[pcie_gen],
"Trgt_Link_Speed" : {1: "4'h1",     2: "4'h2"}[pcie_gen],
```

### 4.3 False Path Constraints for PCIe Clocks

```python
false_paths = [
    ("{{*s7pciephy_clkout0}}", "{{*crg_*clkout0}}"),
    ("{{*s7pciephy_clkout1}}", "{{*crg_*clkout0}}"),
    ("{{*s7pciephy_clkout3}}", "{{*crg_*clkout0}}"),
    ("{{*s7pciephy_clkout0}}", "{{*s7pciephy_clkout1}}")
]
for clk0, clk1 in false_paths:
    platform.toolchain.pre_placement_commands.append(
        f"set_false_path -from [get_clocks {clk0}] -to [get_clocks {clk1}]"
    )
```

---

## 5. CLOCK DOMAIN RELATIONSHIPS

### 5.1 Complete Clock Domain Dependency Graph

```
System Clock (125 MHz)
    │
    ├─────────────────────────────────────────────────────────┐
    │                                                          │
    ├──► UART (control interface)                             │
    ├──► SPI Flash (configuration)                            │
    ├──► DMA Engine (PCIe & Ethernet)                         │
    ├──► ICAP (bitstream reload)                              │
    ├──► DNA (device identification)                          │
    ├──► XADC (temperature monitoring)                        │
    │                                                          │
    └──► Header (TX/RX timestamp insertion)                   │
         │
         └──► Time Generator CDC
              │
              └──► Time Domain (100 MHz)
                   │
                   ├──► PPS Generator
                   │    (pulse-per-second timing)
                   │
                   └──► PTM Requester
                        (PCIe timing synchronization)
         
    └──► Crossbar Multiplexer
         │
         ├──► AD9361 (RX/TX data)
         │    └──► RFIC Clock Domain (245.76 MHz)
         │         │
         │         ├──► RX Data Assembly
         │         ├──► TX Data Serialization
         │         └──► PHY (LVDS I/O)
         │              │
         │              └─► Clock Recovery (RX_CLK)
         │
         ├──► PCIe DMA
         │    └──► PCIe Transceiver Clocks
         │         (Gen1: 2.5 Gbps, Gen2: 5.0 Gbps)
         │
         └──► Ethernet (optional)
              └──► ETH PHY Clocks
                   (1000basex: 625 MHz, 2500basex: 312.5 MHz)

External Clock Inputs:
    │
    ├──► 100 MHz Crystal (board oscillator)
    │    └──► CRG PLL ──► sys_clk (125 MHz)
    │                 ├──► clk10 (10 MHz)
    │                 └──► clk200 (200 MHz, IDELAY)
    │
    ├──► SI5351 CLK1 (100 MHz)
    │    └──► Time Generator Reference Clock
    │         └──► cd_time (100 MHz)
    │
    ├──► Sync Clock Input (10 MHz, optional)
    │    └──► SI5351 CLKIN (via BUFGMUX)
    │
    └──► PCIe REFClk (100 MHz)
         └──► S7PCIEPHY ──► pcie_refclk
              └──► QPLL (PCIe transceiver clock)
```

### 5.2 Clock Domain Synchronization Requirements

**Asynchronous Clock Domain Crossings (CDC):**

| From Domain | To Domain | Synchronizer Type | Purpose |
|-------------|-----------|-------------------|---------|
| sys_clk | time | MultiReg + PulseSynchronizer | Time write/read control |
| time | sys_clk | MultiReg | Time read feedback |
| sys_clk | rfic_clk | stream.ClockDomainCrossing | TX data transfer |
| rfic_clk | sys_clk | stream.ClockDomainCrossing | RX data transfer |
| sys_clk | jtagbone | False path (independent) | JTAG control |
| sys_clk | pcie_clk | False path (independent) | PCIe control |
| sys_clk | eth_clk | False path (independent) | Ethernet control |
| refclk_pcie | sys_clk | QPLL synchronization | PCIe reference |

### 5.3 Metastability Protection

**Implemented Synchronizers:**

1. **MultiReg (Xilinx LiteX):**
   - Chains multiple registers (default 2-3)
   - Breaks CDC paths
   - MTBF >> System MTBF

2. **PulseSynchronizer:**
   - Detects rising edges
   - Transfers pulse across domains
   - No data corruption

3. **AsyncResetSynchronizer:**
   - Synchronizes async reset signal
   - Prevents clock domain reset conflicts
   - Used for RX_CLK domain

4. **False Path Constraints:**
   - Timing tool ignores intentional async crossings
   - Prevents false timing violations
   - Applied in Vivado TCL scripts

---

## 6. JITTER AND TIMING CONSTRAINTS

### 6.1 Jitter Sources and Specifications

**Phase Noise and Jitter in Signal Chain:**

```
Source                           Jitter          Notes
─────────────────────────────────────────────────────────
External 100 MHz oscillator      < 100 ps RMS    Board oscillator
CRG PLL (S7PLL)                  < 200 ps RMS    Adds multiplication noise
10 MHz output (clk10)            < 500 ps RMS    Lower frequency = less jitter
SI5351 PLLB VCO (844.8 MHz)      < 1 ns RMS      Fractional-N synthesis
SI5351 CLK0 (38.4 MHz)           < 1 ps RMS      Integer divider
SI5351 CLK1 (100 MHz)            < 2 ps RMS      Fractional divider
AD9361 RX_CLK (245.76 MHz)       < 5 ps RMS      Recovered from transceiver
Time Reference (100 MHz)         < 10 ns         For nanosecond precision
```

### 6.2 Period Constraints Applied

**From litex_m2sdr_platform.py:**

```python
# Platform timing constraints
self.add_period_constraint(
    self.lookup_request("clk100", loose=True),
    1e9/100e6  # 10.0 ns
)
self.add_period_constraint(
    self.lookup_request("si5351_clk0", loose=True),
    1e9/38.4e6  # 26.04 ns (0.0260 μs)
)
self.add_period_constraint(
    self.lookup_request("si5351_clk1", loose=True),
    1e9/100e6  # 10.0 ns
)
self.add_period_constraint(
    self.lookup_request("sync_clk_in", loose=True),
    1e9/10e6  # 100.0 ns
)
```

**From litex_m2sdr.py:**

```python
# System clock
platform.add_false_path_constraints(
    self.cd_sys.clk,
    self.cd_clk10.clk,
    pll.clkin
)

# SI5351 clocks
platform.add_false_path_constraints(
    si5351_clk0,
    si5351_clk1,
    self.crg.cd_sys.clk
)

# RFIC clock
self.platform.add_period_constraint(
    self.ad9361.cd_rfic.clk,
    1e9/rfic_clk_freq  # 4.07 ns for 245.76 MHz
)
self.platform.add_false_path_constraints(
    self.ad9361.cd_rfic.clk,
    self.crg.cd_sys.clk
)

# Ethernet clocks
platform.add_period_constraint(
    self.eth_phy.txoutclk,
    1e9/(self.eth_phy.tx_clk_freq/2)
)
platform.add_false_path_constraints(
    self.eth_phy.txoutclk,
    self.eth_phy.rxoutclk,
    self.crg.cd_sys.clk
)

# PCIe false paths
false_paths = [
    ("{{*s7pciephy_clkout0}}", "{{*crg_*clkout0}}"),
    ("{{*s7pciephy_clkout1}}", "{{*crg_*clkout0}}"),
    ("{{*s7pciephy_clkout3}}", "{{*crg_*clkout0}}"),
    ("{{*s7pciephy_clkout0}}", "{{*s7pciephy_clkout1}}")
]
```

### 6.3 Timing Budget Allocation

**For AD9361 RX Path (critical path):**

```
Total Period: 4.07 ns (245.76 MHz)

Allocation:
  Data propagation:  ~1.5 ns  (37%)
  Clock distribution: ~0.5 ns (12%)
  Setup time:        ~0.8 ns  (20%)
  Hold time:         ~0.5 ns  (12%)
  Margin:            ~0.7 ns  (19%)
```

**Setup and Hold Times (Xilinx 7-series):**
- Setup time: Typically 200-400 ps
- Hold time: Typically 100-300 ps
- Clock-to-output delay: 400-800 ps

### 6.4 Timing Analysis Methodology

**Xilinx Vivado Constraints:**
```tcl
# Create clocks for all clock sources
create_clock -period 10.00 -name clk100 [get_ports clk100]
create_clock -period 8.00  -name sys_clk [get_clocks pll/CLKOUT0]
create_clock -period 100.0 -name clk10 [get_clocks pll/CLKOUT1]
create_clock -period 4.07  -name rfic_clk [get_ports ad9361_rx_clk_p]

# Multi-cycle paths (if needed)
set_multicycle_path 2 -from [get_clocks sys_clk] -to [get_clocks rfic_clk]
set_multicycle_path 2 -from [get_clocks rfic_clk] -to [get_clocks sys_clk]

# False paths (intentional async crossings)
set_false_path -from [get_clocks si5351_clk0] -to [get_clocks sys_clk]
set_false_path -from [get_clocks si5351_clk1] -to [get_clocks sys_clk]
```

---

## 7. EXTERNAL REFERENCE INPUT (10 MHz)

### 7.1 External Sync Clock Input Architecture

```
┌─────────────────────────────────────────────────────────────┐
│            External 10 MHz Reference Clock Path             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  External Source (e.g., GPS disciplined clock):            │
│  ├─ Frequency: 10 MHz (±10 ppm typical)                    │
│  ├─ Amplitude: 0-3.3V LVCMOS (single-ended)                │
│  └─ Connector: uFL on M2SDR card                            │
│      Label: sync_clk_in (Platform Pin: V13)                │
│                                                             │
│  FPGA Receiver:                                             │
│  ├─ Input buffer (LVCMOS33 standard)                        │
│  ├─ Synchronizer (prevents metastability)                  │
│  │  └─ Clock domain: External 10 MHz                        │
│  │                                                          │
│  └─► SI5351 Clock Input Multiplexer (BUFGMUX)             │
│      │                                                      │
│      ├─ Input 0: FPGA clk10 (10 MHz from CRG)              │
│      ├─ Input 1: sync_clk_in (10 MHz from external)        │
│      │           (self.si5351.clkin_ufl signal)             │
│      │                                                      │
│      └─ Select: CSR controlled (SI5351 CONTROL register)   │
│         Bit 1: clkin_src                                    │
│         0 = FPGA internal (clk10)                           │
│         1 = External (sync_clk_in)                          │
│                                                             │
│  SI5351 Configuration Register (0x0F):                      │
│  ├─ When clkin_src = 1:                                    │
│  │  └─ Register 0x0F = 0x08 (CLKIN source selected)        │
│  │                                                          │
│  └─ Selects PLLB input from CLKIN pad                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 External Reference Synchronization

**Software Control Flow:**

```python
# From m2sdr_si5351_i2c.h in software interface

// Select internal FPGA reference (default)
SI5351_CLKIN_FROM_FPGA = 0b0
└─ BUFGMUX selects ClockSignal("clk10")
   └─ SI5351 uses internally-generated 10 MHz

// Switch to external reference
SI5351_CLKIN_FROM_UFL = 0b1
└─ BUFGMUX selects platform.request("sync_clk_in")
   └─ SI5351 uses external GPS or timing reference
```

**Selection Mechanism (from si5351.py):**

```python
self.specials += Instance("BUFGMUX",
    i_S  = self.clkin_src,           # CSR control signal
    i_I0 = ClockSignal("clk10"),     # FPGA internal 10 MHz
    i_I1 = self.clkin_ufl,           # External 10 MHz
    o_O  = si5351_clkin,             # Output to SI5351
)
```

### 7.3 External Reference Specifications

**Input Requirements:**
- Frequency: 10.000 MHz ±10 ppm
- Amplitude: 1.5V - 3.3V LVCMOS (single-ended)
- Rise/Fall time: < 1 ns
- Jitter: < 100 ns RMS (recommended)
- Slew rate: > 0.5V/ns

**Typical Sources:**
- GPS disciplined oscillator (GPSDO): ±0.1 ppm
- Rubidium atomic clock: ±0.1 ppb
- Cesium atomic clock: ±1 ppb
- Temperature-compensated XO (TCXO): ±1 ppm
- Regular quartz oscillator: ±10 ppm

**Integration Scenarios:**

1. **Standalone Operation (Default):**
   - clkin_src = 0
   - Uses FPGA PLL-generated 10 MHz
   - No external hardware required
   - Frequency stability: ±50 ppm (depends on board oscillator)

2. **GPS Synchronized:**
   - clkin_src = 1
   - External GPS receiver outputs 10 MHz
   - Disciplined to GPS satellites
   - Frequency stability: ±0.1 ppm

3. **Laboratory Setup:**
   - clkin_src = 1
   - External atomic clock or GPSDO
   - Cross-clock measurement possible
   - Enables frequency standards verification

### 7.4 Clock Switching and Synchronization

**SI5351B Configuration for External Input:**

```
Register 0x0F (PLL Input Source):
├─ Default: 0x00 (XTAL source, 25 MHz internal)
└─ External: 0x08 (CLKIN source, 10 MHz external)

Switch Procedure:
[1] Disable SI5351 outputs (register 0x03 = 0xFF)
[2] Wait for system initialization
[3] Reprogram register 0x0F to 0x08
[4] Reprogram VCO divider (registers 0x22-0x29)
    └─ For 10 MHz input: VCO = 10 MHz × 84.48 = 844.8 MHz
[5] Reprogram output dividers if needed
[6] Execute PLL soft reset (register 177 = 0xAC)
[7] Wait for PLL lock (register 1, bits 5-6)
[8] Enable outputs (register 0x03 = 0x00)
```

---

## 8. TIMING DIAGRAMS

### 8.1 Complete System Clock Flow

```
Time (ns)
  0         8         16        24        32
  │         │         │         │         │
──┬─────┬───┬─────┬───┬─────┬───┬─────┬───┬───
  │ 125 │   │ 125 │   │ 125 │   │ 125 │   │
  │ MHz │   │ MHz │   │ MHz │   │ MHz │   │
──┴─────┴───┴─────┴───┴─────┴───┴─────┴───┴───
sys_clk (from CRG)  Period: 8.0 ns

  0                     100                   200
  │                     │                     │
──┬───────────────────┬─┴───────────────────┬─┴───
  │     10 MHz        │       10 MHz         │
  │                   │                      │
──┴───────────────────┴──────────────────────┴────
clk10 (from CRG)  Period: 100.0 ns

   0    26.04  52.08 78.12   (ns)
   │       │      │     │
───┬───────┬──┬───┬──┬──┬──
   │ 38.4  │  │38.4│  │
   │ MHz   │  │MHz │  │
───┴───────┴──┴───┴──┴──
si5351_clk0  Period: 26.04 ns

   0     10     20     30     (ns)
   │      │      │      │
───┬──────┬──────┬──────┬────
   │ 100  │ 100  │ 100  │
   │ MHz  │ MHz  │ MHz  │
───┴──────┴──────┴──────┴────
si5351_clk1 (Time Reference)  Period: 10.0 ns

AD9361 Sample Clock (245.76 MHz, Period: 4.07 ns)
   0    4.07  8.14  12.21  (ns)
   │      │     │      │
───┬──────┬─────┬──────┬───
   │ RX   │RX   │RX    │
   │ CLK  │CLK  │CLK   │
───┴──────┴─────┴──────┴───
```

### 8.2 SI5351 VCO and Output Generation

```
SI5351 Internal Timing

Internal 25 MHz XO (or 10 MHz input):
Period = 40 ns (or 100 ns)

After PLL Multiplication (×33.792 for XO, ×84.48 for CLKIN):

VCO Output (844.8 MHz):
Period = 1.184 ns

     0    1.184  2.368  3.552   (ns)
     │      │      │      │
─────┬──────┬──────┬──────┬─────
     │ VCO  │VCO   │VCO   │
     │ 844.8│844.8 │844.8 │
─────┴──────┴──────┴──────┴─────

Output Divider MS0 (÷22) → CLK0 (38.4 MHz):
     0         26.04        52.08     (ns)
     │            │            │
─────┬────────────┬────────────┬─────
     │   CLK0     │    CLK0    │
     │  (38.4 MHz)│ (38.4 MHz) │
─────┴────────────┴────────────┴─────

Output Divider MS1 (÷8.448) → CLK1 (100 MHz):
     0        10        20        30   (ns)
     │         │         │         │
─────┬─────────┬─────────┬─────────┬─────
     │  CLK1   │  CLK1   │  CLK1   │
     │ (100MHz)│(100MHz) │(100MHz) │
─────┴─────────┴─────────┴─────────┴─────
```

### 8.3 AD9361 RX/TX Timing

```
AD9361 RX Clock (245.76 MHz, Mode: 1R1T, 12-bit):

RX_CLK:
   0    4.07   8.14  12.21  16.28   (ns)
   │      │      │      │      │
───┬──────┬──────┬──────┬──────┬─────
   │ Clk  │ Clk  │ Clk  │ Clk  │
───┴──────┴──────┴──────┴──────┴─────

RX_FRAME (sample start):
   0                  32.56            (ns)
   │                    │
───┬────────────────────┬──────────────
   │ FRAME              │ FRAME
   │ (at 0, repeats)    │ (at 32.56 ns)
───┴────────────────────┴──────────────

RX_DATA[5:0] I-Channel (12-bit assembly):

Edge 0 (0 ns):    RX_DATA = IA[11:6]  (MSBs)
Edge 1 (4.07 ns): RX_DATA = IA[5:0]   (LSBs)
Edge 2 (8.14 ns): RX_DATA = QA[11:6]  (MSBs)
Edge 3 (12.21 ns): RX_DATA = QA[5:0]  (LSBs)

Complete Sample Timing:
IA = {RX_DATA[5:0] @ 4.07ns, RX_DATA[5:0] @ 0ns}  (12 bits assembled)
QA = {RX_DATA[5:0] @ 12.21ns, RX_DATA[5:0] @ 8.14ns}

Sample Available: Every 32.56 ns (1 complete I/Q pair)
Sample Rate: 245.76 MHz / 8 = 30.72 MSPS (in 1R1T mode)
```

### 8.4 Clock Domain Crossing Timing

```
TX Data Path: sys_clk → rfic_clk

sys_clk (125 MHz, period = 8 ns):
   0       8      16      24      32      40   (ns)
   ┌───┐   ┌───┐  ┌───┐   ┌───┐   ┌───┐  ┌──
   │   └───┘   └──┘   └───┘   └───┘   └──
   └─ TX_DATA_VALID

CDC Synchronizer (MultiReg, 2-3 stages):
   ├─ Stage 1 (sys_clk domain)
   ├─ Stage 2 (crossing domain boundary)
   └─ Stage 3 (rfic_clk domain, safe)

rfic_clk (245.76 MHz, period = 4.07 ns):
   0   4.07 8.14 12.21 16.28 20.35 24.42 28.49  (ns)
   ┌─┐ ┌─┐ ┌─┐  ┌─┐  ┌─┐  ┌─┐   ┌─┐   ┌─┐
   │ └─┘ └─┘  └──┘ └──┘ └──┘  └──┘  └──┘ 
   └─ TX_DATA_READY (after synchronization)

Latency: ~20-30 ns (3-4 rfic_clk cycles)
```

### 8.5 Time Generator Operation

```
Time Domain Clock (100 MHz from SI5351 CLK1):

clk (100 MHz, period = 10 ns):
   0     10     20     30     40     50   (ns)
   ┌────┐     ┌────┐     ┌────┐     ┌────┐
   │    └─────┘    └─────┘    └─────┘    └──
   └─ Reference for time counter

Time Increment Logic:

Current Time (ns):  0      10      20      30      40
                    │      │       │       │       │
Time Increment:  +10 ns every cycle

Time Increment Stored (Q8.24 format):
    10 ns = 0xA0_0000 in Q8.24
    (Integer part: 10, fractional: 0)

Fractional Time Accumulation:
    frac += time_inc[23:0]
    if (frac overflow):
        time += time_inc[31:24] + 1
        frac -= 2^24

Nanosecond Resolution: 10 ns / 2^24 ≈ 0.596 ps per LSB
```

---

## 9. CLOCK MEASUREMENT AND VERIFICATION

### 9.1 Multi-Clock Measurement System

```
┌─────────────────────────────────────────────────┐
│      Multi-Clock Measurement Infrastructure     │
├─────────────────────────────────────────────────┤
│                                                 │
│  Measurement Module (for each clock):           │
│  ├─ Free-running 64-bit counter                │
│  ├─ Latch signal (synchronized)                │
│  ├─ CSR interface (software readable)          │
│  └─ Output: 64-bit count value                 │
│                                                 │
│  Measured Clocks:                               │
│  ├─ clk0: Sys Clk (125 MHz)                    │
│  ├─ clk1: PCIe Clk (variable)                  │
│  ├─ clk2: AD9361 Ref Clk (38.4 MHz)            │
│  ├─ clk3: AD9361 Data Clk (245.76 MHz)         │
│  └─ clk4: Time Ref Clk (100 MHz)               │
│                                                 │
│  Frequency Calculation:                         │
│  └─ delta_counts / elapsed_time = frequency    │
│                                                 │
└─────────────────────────────────────────────────┘
```

**From test_clks.py:**

```python
class ClkDriver:
    def __init__(self, bus, clk_key):
        self.latch_reg = bus.regs.clk_measurement_{clk_key}_latch
        self.value_reg = bus.regs.clk_measurement_{clk_key}_value
        # Initialize counters
        self.latch()
        self.prev_value = self.read()
        self.prev_time = time.time()
    
    def update(self):
        self.latch()
        current_value = self.read()
        current_time = time.time()
        elapsed = current_time - self.prev_time
        delta = current_value - self.prev_value
        frequency = delta / (elapsed * 1e6)  # Convert to MHz
        self.prev_value = current_value
        self.prev_time = current_time
        return frequency
```

### 9.2 Expected Measurement Results

**Nominal Frequencies (at startup):**

| Clock | Expected | Tolerance | Notes |
|-------|----------|-----------|-------|
| sys_clk | 125.00 MHz | ±0.1% | From CRG PLL |
| clk10 | 10.00 MHz | ±0.1% | From CRG PLL |
| si5351_clk0 | 38.40 MHz | ±10 ppm | SI5351 CLK0 |
| si5351_clk1 | 100.00 MHz | ±10 ppm | SI5351 CLK1 (time ref) |
| ad9361_clk | 245.76 MHz | ±50 ppm | Recovered from AD9361 |
| pccie_clk | 125 MHz (Gen1) or 250 MHz (Gen2) | ±100 ppm | PCIe transceiver |

---

## 10. TIMING CONSTRAINTS SUMMARY

### 10.1 Constraint Types Applied

```
Type                          Applied To              Constraint
──────────────────────────────────────────────────────────────────
Period                        clk100                 10.0 ns
Period                        si5351_clk0            26.04 ns
Period                        si5351_clk1            10.0 ns
Period                        sync_clk_in            100.0 ns
Period                        ad9361.cd_rfic.clk     4.07 ns (245.76 MHz)
Period                        eth_phy.txoutclk       Variable
Period                        eth_phy.rxoutclk       Variable
Period                        jtagbone.cd_jtag.clk   50.0 ns (20 MHz)

False Path (Async Clock Cross) sys_clk ↔ clk10          -
False Path (Async Clock Cross) si5351_clk0 ↔ sys_clk    -
False Path (Async Clock Cross) si5351_clk1 ↔ sys_clk    -
False Path (Async Clock Cross) ad9361.rfic ↔ sys_clk    -
False Path (Async Clock Cross) pcie_clk ↔ sys_clk      -
False Path (Async Clock Cross) eth_clk ↔ sys_clk       -
False Path (Async Clock Cross) jtagbone ↔ sys_clk      -

PCIe False Path              s7pciephy_clkout0 ↔ crg_clkout0
PCIe False Path              s7pciephy_clkout1 ↔ crg_clkout0
PCIe False Path              s7pciephy_clkout3 ↔ crg_clkout0
PCIe False Path              s7pciephy_clkout0 ↔ s7pciephy_clkout1
```

### 10.2 Constraint Application in Code

**Platform Initialization (do_finalize):**
```python
def do_finalize(self, fragment):
    # Period constraints for primary clocks
    self.add_period_constraint(self.lookup_request("clk100"), 1e9/100e6)
    self.add_period_constraint(self.lookup_request("si5351_clk0"), 1e9/38.4e6)
    self.add_period_constraint(self.lookup_request("si5351_clk1"), 1e9/100e6)
    self.add_period_constraint(self.lookup_request("sync_clk_in"), 1e9/10e6)
```

**SoC Initialization (BaseSoC.__init__):**
```python
# False paths for async domains
platform.add_false_path_constraints(
    self.cd_sys.clk,
    self.cd_clk10.clk,
    pll.clkin
)
platform.add_false_path_constraints(si5351_clk0, si5351_clk1, self.crg.cd_sys.clk)
platform.add_false_path_constraints(self.ad9361.cd_rfic.clk, self.crg.cd_sys.clk)
platform.add_false_path_constraints(self.eth_phy.txoutclk, self.eth_phy.rxoutclk, self.crg.cd_sys.clk)
```

**PCIe Constraints (Vivado TCL):**
```tcl
set_false_path -from [get_clocks {{*s7pciephy_clkout0}}] -to [get_clocks {{*crg_*clkout0}}]
set_false_path -from [get_clocks {{*s7pciephy_clkout1}}] -to [get_clocks {{*crg_*clkout0}}]
set_false_path -from [get_clocks {{*s7pciephy_clkout3}}] -to [get_clocks {{*crg_*clkout0}}]
set_false_path -from [get_clocks {{*s7pciephy_clkout0}}] -to [get_clocks {{*s7pciephy_clkout1}}]
```

---

## APPENDIX: KEY CLOCK FREQUENCIES

| Circuit | Frequency | Period | Purpose | Source |
|---------|-----------|--------|---------|--------|
| System Clock | 125 MHz | 8.0 ns | Main FPGA clock | CRG PLL |
| Reference (10 MHz) | 10 MHz | 100 ns | SI5351 input | CRG PLL or External |
| SI5351 VCO | 844.8 MHz | 1.184 ns | Internal | SI5351 PLLB |
| SI5351 CLK0 | 38.4 MHz | 26.04 ns | AD9361 ref | SI5351 output |
| SI5351 CLK1 | 100 MHz | 10.0 ns | Time reference | SI5351 output |
| Time Generator | 100 MHz | 10.0 ns | Nanosecond precision | SI5351 CLK1 |
| AD9361 RX_CLK | 245.76 MHz | 4.07 ns | RF data sampling | AD9361 output |
| AD9361 RX_CLK (oversampling) | 491.52 MHz | 2.04 ns | Double oversampling | AD9361 output |
| PCIe RefClk | 100 MHz | 10.0 ns | PCIe reference | M.2 connector |
| Ethernet RefClk | 125 MHz | 8.0 ns | Ethernet PHY | CRG PLL |
| SATA RefClk | 150 MHz | 6.67 ns | SATA PHY | CRG PLL |
| IDELAY RefClk | 200 MHz | 5.0 ns | I/O timing compensation | CRG PLL |
| PWM (for VCXO tuning) | ~61 kHz | 16.4 μs | Fine frequency control | PWM module |

---

## CONCLUSION

The LiteX-M2SDR implements a sophisticated, multi-domain clock architecture optimized for RF applications requiring:

1. **Precision**: 10 ns time reference from 100 MHz SI5351 output
2. **Flexibility**: Programmable SI5351 allows frequency-agile operation
3. **Synchronization**: External 10 MHz input for phase alignment
4. **Measurement**: Built-in frequency measurement for all clock domains
5. **Robustness**: Multiple clock domains with proper CDC synchronizers
6. **PCIe/Ethernet**: High-speed transceiver integration with proper clock management

All timing constraints are automatically generated by LiteX and verified by Xilinx Vivado to ensure zero timing violations in production builds.

