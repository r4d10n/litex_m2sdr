# SI5351 Clock Generator Integration Analysis
## LiteX-M2SDR Comprehensive Documentation

---

## 1. SI5351 Clock Generator Integration

### 1.1 Overview
The SI5351 is a programmable clock generator IC integrated into the LiteX-M2SDR system to provide flexible, frequency-agile clock outputs for RF applications. It serves as the primary reference clock source for the AD9361 RF transceiver and provides multiple auxiliary clock outputs.

**Key Specifications:**
- SI5351B or SI5351C variant support
- 8 independent clock outputs (CLK0-CLK7)
- Dual PLL architecture (PLLA, PLLB)
- I2C slave interface (I2C Address: 0x60)
- Internal 25MHz crystal oscillator (XO)
- Support for external clock input (10MHz via uFL)
- VCXO tune capability via PWM

### 1.2 Physical Interface

**Hardware Pins (from platform definition):**
```
SI5351 Control:
  - SCL:        Pin AA20 (LVCMOS33, PULLUP)
  - SDA:        Pin AB21 (LVCMOS33, PULLUP)
  - SSEN/CLKIN: Pin W22   (LVCMOS33, Slow slew, 4mA drive)
  - PWM:        Pin W19   (LVCMOS33) - VCXO Tune

Clock Outputs:
  - CLK0: Pin J19  (LVCMOS33) - 38.4 MHz
  - CLK1: Pin E19  (LVCMOS33) - 100 MHz (Time Reference)
  - CLK2: Pin H4   (LVCMOS25) - Optional
  - CLK3: Pin R4   (LVCMOS25) - Optional
```

### 1.3 System Integration Points

The SI5351 is integrated into the BaseSoC as:
- **CSR Address**: 0x20 (si5351 in csr_map)
- **I2C Control**: Via LiteI2C master at base address derived from CSR
- **Bus Access**: Connected as master to system bus via sequencer
- **Clock Inputs**: 
  - FPGA-generated 10MHz (clk10) from PLL default
  - External 10MHz input from sync_clk_in pad
- **Clock Outputs**:
  - si5351_clk0: 38.4 MHz reference (AD9361 secondary)
  - si5351_clk1: 100 MHz (Time Generator reference)

---

## 2. I2C Control Interface

### 2.1 Architecture

The SI5351 I2C control path consists of two layers:

**Layer 1: Gateware I2C Master (LiteI2C)**
```
LiteI2C Instance
├── Master TX FIFO (8 bytes deep)
├── Master RX FIFO (8 bytes deep)
├── I2C SCL/SDA Drivers
└── Status/Control Registers
```

**Layer 2: Gateware Sequencer (LiteI2CSequencer)**
```
LiteI2CSequencer
├── State Machine (FSM)
├── Configuration Memory (35x16-bit entries)
├── Wishbone Bus Interface
└── Auto-sequencing through 35 configuration registers
```

### 2.2 I2C Register Addresses

**LiteI2C Master Control Registers:**
```c
I2C_MASTER_ACTIVE_ADDR   = i2c_base + 0x04   // Transaction Active (1=start)
I2C_MASTER_SETTINGS_ADDR = i2c_base + 0x08   // TX/RX byte counts
I2C_MASTER_ADDR_ADDR     = i2c_base + 0x0c   // Slave address
I2C_MASTER_RXTX_ADDR     = i2c_base + 0x10   // Data TX/RX (16-bit)
I2C_MASTER_STATUS_ADDR   = i2c_base + 0x14   // Status flags
```

**Status Bits:**
```
Bit 0: TX_READY   - Transmitter ready for data
Bit 1: RX_READY   - Receiver has data
Bit 2: NACK       - Slave sent NACK
Bit 3-7: Reserved
```

### 2.3 Initialization Sequence (Gateware)

The SI5351 uses a hardcoded initialization sequence in gateware:

```
State Machine Flow:
  IDLE
    ↓
  CHECK-RX-READY ← (if RX has data) → FLUSH-RX ↵
    ↓
  CHECK-TX-READY ← (if TX ready) → CONF-0
    ↓
  CONF-1 (TX Settings: 2 bytes TX, 0 bytes RX)
    ↓
  CONF-2 (Set I2C Slave Address: 0x60)
    ↓
  DATA (Send each config register pair)
    ├─ Repeat for all 35 register pairs
    └─ Increment mem_port.adr
    ↓
  DONE (Set done flag)
```

### 2.4 Software I2C Interface

**C Library Functions (m2sdr_si5351_i2c.c):**

```c
void m2sdr_si5351_i2c_reset(void *conn)
  // Reset I2C master, clear FIFOs

bool m2sdr_si5351_i2c_write(void *conn, uint8_t slave_addr, 
                             uint8_t addr, const uint8_t *data, uint32_t len)
  // Single-byte write to SI5351 register
  // Flow: Reset → Set TX=2,RX=0 → Set address → Wait TX ready
  //       → Send (addr|data) → Wait TX ready → Check NACK
  // Timeout: 100ms per operation

bool m2sdr_si5351_i2c_read(void *conn, uint8_t slave_addr, 
                            uint8_t addr, uint8_t *data, uint32_t len, bool send_stop)
  // Single-byte read from SI5351 register
  // Flow: Reset → Set TX=1,RX=1 → Set address → Send addr byte
  //       → Wait RX ready → Read data

bool m2sdr_si5351_i2c_poll(void *conn, uint8_t slave_addr)
  // Poll device for readiness (read register 0x00)

void m2sdr_si5351_i2c_config(void *conn, uint8_t i2c_addr, 
                              const uint8_t i2c_config[][2], size_t i2c_length)
  // Full configuration from register map
  // Steps:
  //   1. Wait for system initialization (SYS_INIT=0)
  //   2. Disable all outputs (reg 0x03 = 0xFF)
  //   3. Power down all drivers (regs 16-23 = 0x80)
  //   4. Apply provided register map
  //   5. PLL soft reset (reg 177 = 0xAC)
  //   6. Wait for PLL lock (bits 5-6 of reg 1)
  //   7. Enable all outputs (reg 0x03 = 0x00)
```

---

## 3. Clock Configuration and PLL Settings

### 3.1 Default Configuration (SI5351B-C from 25MHz XO)

**Selected Configuration: si5351_xo_38p4m_config**

This is the production default configuration generating:
- CLK0: 38.4 MHz (AD9361 Reference Clock)
- CLK1: 100 MHz  (System Time Reference)
- CLK4: 38.4 MHz (Backup/Auxiliary)

**PLL Architecture:**
```
Input: 25MHz XO (onboard crystal)
  ↓
PLLB (Feedback Divider)
  └─ VCO Target: 844.8 MHz
     Config Registers 0x22-0x29:
     { 0x42, 0x40, 0x00, 0x0E, 0xE5, 0xF5, 0xBC, 0xC0 }
     
     Decoded: a=42, b=0x40*256 + 0x00 = 16384
              c=0x0EE5F5BC, d=0xC0
              Multiplier: (a + b/c) = 42.0 + fraction
  ↓
Output Dividers:
  - MS0: Divider = 22 → 844.8/22 = 38.4 MHz
  - MS1: Divider = 8.448 → 844.8/8.448 = 100 MHz
  - MS4: Divider = 22 → 844.8/22 = 38.4 MHz
```

### 3.2 Alternative Configurations

Three production configurations supported:

**Configuration 1: XO-based 38.4MHz**
- VCO: 844.8 MHz (25MHz × 33.792)
- Outputs: CLK0/CLK1/CLK4
- Best for: Internal reference operation
- Register map size: 35 pairs

**Configuration 2: 10MHz ClkIn 38.4MHz**
- Input: 10MHz external (CLKIN)
- VCO: 844.8 MHz (10MHz × 84.48)
- Outputs: CLK0/CLK1/CLK4
- Best for: Disciplined clock from external source
- CLKIN register: 0x0F = 0x08 (CLKIN source, DIV=1)

**Configuration 3: XO-based 40MHz**
- VCO: 800 MHz (25MHz × 32, integer mode)
- Dividers: 20 (40MHz), 8 (100MHz)
- Advantage: All integer math, lower jitter
- Power consumption: Lower due to simpler math

**Configuration 4: 10MHz ClkIn 40MHz**
- VCO: 800 MHz (10MHz × 80, integer mode)
- Best for: Synchronized 40MHz operation

### 3.3 Register Map Structure

**Common Interrupt Configuration (Registers 0x02, 0x03, 0x04):**
```
Reg 0x02: 0x33  // Enable: CLK_LOS, LOL_A; Disable: XO_LOS, LOL_B, SYS_INIT
Reg 0x03: 0x00  // All CLK outputs enabled (OEB pin disabled)
Reg 0x04: 0x10  // PLLA LOS disabled, PLLB reset normal
```

**Output Control (Registers 0x10-0x17, bit-mapped):**
```
Bits [7:5]: Drive Strength
  - 0b00 = 2mA
  - 0b01 = 4mA    ← Default
  - 0b10 = 6mA
  - 0b11 = 8mA

Bits [4:2]: Output Format
  - 0b00 = 2mV p-p
  - 0b01 = 4mV p-p
  - 0b10 = 6mV p-p
  - 0b11 = 8mV p-p / LVCMOS

Bits [1:0]: Source Selection
  - 0b00 = XTAL
  - 0b01 = CLKIN
  - 0b10 = Multisynth0
  - 0b11 = Multisynth4-6
```

Example: 0x2D = 0b00101101 → LVCMOS 4mA, MS0 source

### 3.4 Multisynth (Output Divider) Configuration

Each output has 8 configuration bytes (Multisynth 0-7):
```
Registers structure (example MS0 = 0x2A-0x31):
  0x2A: P3[15:8]      (output divider integer part high)
  0x2B: P3[7:0]       (output divider integer part low)
  0x2C: 0 (reserved)  
  0x2D: P2[19:12]     (output divider fraction high)
  0x2E: P2[11:4]      (output divider fraction mid)
  0x2F: P2[3:0]|P1[19:16]  (fraction/integer mix)
  0x30: P1[15:8]      (integer part mid)
  0x31: P1[7:0]       (integer part low)

For integer divider R = 22:
  Value = 0x0109 = (0x01 << 8) | 0x09
  → P3 = 1, P2 = 0, P1 = 9
```

---

## 4. PWM-Based Frequency Control

### 4.1 VCXO Tuning System

The SI5351 includes a VCXO (Voltage-Controlled Crystal Oscillator) that can be fine-tuned via an analog control voltage. The LiteX-M2SDR implements this using a PWM (Pulse-Width Modulation) controller.

**Architecture:**
```
FPGA PWM Core
  ├─ Enable: CSR-controlled
  ├─ Frequency: 1kHz baseline (period = 2048 @ sys_clk 125MHz)
  ├─ Duty Cycle: 0-100% (width = 0-2048)
  └─ Output: PWM_PAD (Pin W19)
       ↓
  RC Low-Pass Filter (on PCB)
  → Analog control voltage (0-3.3V typically)
  → SI5351 VCXO input (XTAL_CL, registers 0xA2-0xA4)
```

### 4.2 PWM Configuration

**Default Settings (gateware si5351.py):**
```python
self.pwm = PWM(
    pwm            = pwm_o,         # Output signal
    default_enable = 1,             # Enabled by default
    default_width  = 1024,          # 50% duty cycle (1024/2048)
    default_period = 2048,          # ~610 Hz @ 125 MHz sysclk
)
```

**Frequency Calculation:**
- Period = 2048 cycles @ 125MHz = 16.384 µs
- Frequency = 125MHz / 2048 ≈ 61 kHz (actual PWM frequency)

**CSR Access (from generated code):**
```
CSR_PWM_ENABLE_ADDR      // Enable/disable PWM output
CSR_PWM_WIDTH_ADDR       // Duty cycle (0-2048)
CSR_PWM_PERIOD_ADDR      // Period count (typically 2048)
```

### 4.3 Hardware Mux for SI5351 Versions

The PWM output handling differs between SI5351B and SI5351C:

```python
self.comb += pads.pwm.eq(Mux(self.version == SI5351_C_VERSION, 1, pwm_o))
```

**Logic:**
- **SI5351B (version=0)**: PWM output = pwm_o (dynamic control)
- **SI5351C (version=1)**: PWM output = constant 1 (PWM not used in C version)

This suggests SI5351C requires fixed voltage, or VCXO tuning is achieved differently.

### 4.4 Fine-Tuning via VCXO Registers

The SI5351 provides VCXO fine-tuning via registers in the clock input section:

```
Registers 0xA2, 0xA3, 0xA4: VCXO Parameters
  Default: { 0xF2, 0xFD, 0x01 }
  
  These configure the XTAL load capacitance and pull range
  allowing frequency adjustment without hardware changes.
```

### 4.5 Frequency Tuning Workflow

1. **Coarse**: Reprogram PLL dividers (Multisynth registers)
2. **Fine**: Adjust VCXO voltage via PWM duty cycle
3. **Verification**: Measure output frequency via TimeGenerator

---

## 5. Multi-Output Clock Synthesis

### 5.1 Output Architecture

The SI5351 provides 8 independent clock outputs, but the default M2SDR configuration uses 3:

```
PLLB (844.8 MHz VCO)
  ├─ MS0 ─ CLK0 (38.4 MHz) ─ AD9361 CLKIN (backup path)
  ├─ MS1 ─ CLK1 (100 MHz) ─ TimeGenerator reference
  └─ MS4 ─ CLK4 (38.4 MHz) ─ Auxiliary/monitoring

Unused:
  ├─ MS2 ─ CLK2 (disabled, 0x8C = powered down)
  ├─ MS3 ─ CLK3 (disabled)
  └─ MS5-7 ─ CLK5-7 (disabled)
```

### 5.2 Output Stage Configuration

**Register 0x10-0x17: Output Control**

```c
// Default configuration for all outputs:
const uint8_t si5351_clk_config[8] = {
    0x2D,  // CLK0: LVCMOS 4mA, MS0 → enabled
    0x2D,  // CLK1: LVCMOS 4mA, MS1 → enabled
    0x8C,  // CLK2: powered down
    0x8C,  // CLK3: powered down
    0x2D,  // CLK4: LVCMOS 4mA, MS4 → enabled
    0x8C,  // CLK5: powered down
    0x8C,  // CLK6: powered down
    0x8C,  // CLK7: powered down
};

// Decoding 0x2D = 0b00101101:
//   Bit 7-6: 00 = LVCMOS output
//   Bit 5-4: 01 = 4mA drive strength
//   Bit 3-2: 01 = 4mV p-p (for LVCMOS)
//   Bit 1-0: 01 = Multisynth source (not XTAL)
```

### 5.3 Clock Quality Metrics

**Jitter Sources:**
1. VCO phase noise
2. Output divider quantization
3. Load impedance variation

**Typical Performance:**
- Integer dividers: < 1 ppm frequency error
- Fractional dividers: 0.1-1 ppm error (see MS1 8.448 divider)
- Jitter: < 1 ps RMS (typical)

### 5.4 Independent Output Control

Each output can be:
- **Enabled/Disabled** independently via register 0x03
- **Source-selected** (XTAL, CLKIN, or any Multisynth)
- **Drive-strength adjusted** (2-8mA)
- **Format-selected** (LVCMOS, LVDS, or analog output)

**Example: Disable CLK2-CLK7 while keeping CLK0, CLK1, CLK4 enabled:**
```c
// Register 0x03 OEB (Output Enable Bar)
// 1 = disabled, 0 = enabled
uint8_t oeb_value = 0b11111100;  // bits 2-7 = 1 (disabled), bits 0-1 = 0 (enabled)

m2sdr_si5351_i2c_write(conn, 0x60, 0x03, &oeb_value, 1);
```

---

## 6. Integration with Main System Clocking

### 6.1 Clock Domain Hierarchy

```
FPGA Platform Clock (100MHz)
  ↓
CRG (Clock and Reset Generator)
  ├─ PLL (S7PLL)
  │  ├─ cd_sys (125MHz) ← Main system clock
  │  ├─ cd_clk10 (10MHz) ← SI5351 reference input
  │  ├─ cd_clk200 (200MHz) ← IDELAY controller
  │  └─ cd_clk100 (100MHz) ← Feedback reference
  │
  └─ Slave PLLs (conditional)
     ├─ eth_pll (125MHz for Ethernet)
     ├─ sata_pll (150MHz for SATA)
     └─ MMCM clocks (White Rabbit mode)

SI5351 Clock Generator
  ├─ Input: clk10 (10MHz from CRG PLL)
  │   OR external 10MHz from sync_clk_in
  │
  ├─ PLLB Output: 844.8 MHz VCO
  │  ├─ MS0 → CLK0 (38.4 MHz)
  │  ├─ MS1 → CLK1 (100 MHz)
  │  └─ MS4 → CLK4 (38.4 MHz)
  │
  └─ External Outputs
     ├─ CLK1 (100MHz) → TimeGenerator (si5351_clk1)
     └─ CLK0/CLK4 (38.4MHz) → AD9361/monitoring (si5351_clk0)
```

### 6.2 Clock Path Selection

**SI5351 Input Source Mux:**
```python
// BUFGMUX primitive in si5351.py line 306
self.specials += Instance("BUFGMUX",
    i_S  = self.clkin_src,      # Select signal (CSR-controlled)
    i_I0 = ClockSignal("clk10"), # FPGA 10MHz (default)
    i_I1 = self.clkin_ufl,       # External uFL 10MHz
    o_O  = si5351_clkin,         # Output to SI5351
)
```

**Runtime Selection via CSR:**
```c
// CSR SI5351_CONTROL register, bit 1: clkin_src
#define SI5351_CLKIN_FROM_FPGA  0b0  // Use FPGA-generated 10MHz
#define SI5351_CLKIN_FROM_UFL   0b1  // Use external uFL input

// Software control:
si5351_control_write(0b01);  // Set bit 1 for external clkin
```

### 6.3 Clock Enable Control (DDROutput)

The SI5351 uses a DDROutput (Double-Data-Rate Output) primitive to toggle the enable pin with the SI5351 clock:

```python
si5351_ddr_i1 = Signal()  # Data for rising edge
si5351_ddr_i2 = Signal()  # Data for falling edge

self.comb += [
    Case(self.version, {
        # SI5351B: Controlled by spread spectrum enable
        SI5351_B_VERSION : [
           si5351_ddr_i1.eq(self.ss_en),
           si5351_ddr_i2.eq(self.ss_en),
        ],
        # SI5351C: Fixed at 10MHz clock input
        SI5351_C_VERSION : [
            si5351_ddr_i1.eq(1),      # Rising edge: high
            si5351_ddr_i2.eq(0),      # Falling edge: low
        ]
    })
]

self.specials += DDROutput(
    clk = si5351_clkin,        # Clock from BUFGMUX
    i1  = si5351_ddr_i1,
    i2  = si5351_ddr_i2,
    o   = pads.ssen_clkin,     # Output to SI5351_SSEN/CLKIN
)
```

**Interpretation:**
- **SI5351B**: SSEN pin toggles with SS_EN control
- **SI5351C**: DDR pattern creates 5MHz clock on CLKIN pin (toggle at 10MHz = 5MHz output)

### 6.4 TimeGenerator Integration

The TimeGenerator uses SI5351 CLK1 (100MHz) as its reference clock:

```python
# From litex_m2sdr.py line 285-290
self.time_gen = TimeGenerator(
    clk      = si5351_clk1,      # 100MHz from SI5351 CLK1
    clk_freq = 100e6,
    with_csr = True,
)
self.time_gen.add_cdc()  # Add clock domain crossing
```

**Time Increment Calculation:**
```
Time increment per clock = 1e9 ns / 100e6 Hz = 10 ns
Stored in Q8.24 format: (10 ns) << 24 = 167,772,160
```

### 6.5 False Path Constraints

The system applies timing constraints to prevent metastability:

```python
# From litex_m2sdr_platform.py and litex_m2sdr.py
platform.add_false_path_constraints(
    si5351_clk0,      # 38.4 MHz
    si5351_clk1,      # 100 MHz
    self.crg.cd_sys.clk  # System clock
)

# Period constraints:
platform.add_period_constraint(si5351_clk0, 1e9/38.4e6)  # 26.04 ns
platform.add_period_constraint(si5351_clk1, 1e9/100e6)   # 10.00 ns
```

These constraints ensure:
1. Timing analysis ignores async crossing paths
2. Each clock domain can be independently timing-closed
3. No false timing violations on intentional async signals

---

## Summary Table: SI5351 Feature Matrix

| Feature | Implementation | Details |
|---------|----------------|---------|
| **Interface** | I2C | Address 0x60, LiteI2C master |
| **Initialization** | Gateware Sequencer | 35 register pairs, auto-sequenced |
| **PLL Architecture** | PLLB only | Fixed to 844.8 MHz (XO) or 844.8/800 MHz (ClkIn) |
| **Output Count** | 8 channels | 3 active, 5 disabled by default |
| **Primary Outputs** | CLK0, CLK1, CLK4 | 38.4 MHz, 100 MHz, 38.4 MHz |
| **Jitter Control** | VCXO + PWM | Fine-tuning via register 0xA2-0xA4 |
| **Input Sources** | 2-way mux | FPGA 10MHz (default) or external uFL 10MHz |
| **Version Support** | B and C | Hardware-detected or CSR-selected |
| **Timebase** | 10 ns (100MHz) | Via TimeGenerator from CLK1 |
| **Frequency Accuracy** | ±50 ppm | Depending on reference stability |

---

## Key Files Reference

| File | Purpose |
|------|---------|
| `/home/user/litex_m2sdr/litex_m2sdr/gateware/si5351.py` | SI5351 gateware module |
| `/home/user/litex_m2sdr/litex_m2sdr_platform.py` | FPGA platform with SI5351 pins |
| `/home/user/litex_m2sdr/litex_m2sdr.py` | Main SoC integration (lines 267-281) |
| `/home/user/litex_m2sdr/litex_m2sdr/software/user/libm2sdr/m2sdr_si5351_i2c.c` | Software I2C driver |
| `/home/user/litex_m2sdr/litex_m2sdr/software/user/libm2sdr/m2sdr_config.h` | SI5351 register configurations |
| `/home/user/litex_m2sdr/litex_m2sdr/gateware/time.py` | TimeGenerator using SI5351 CLK1 |

