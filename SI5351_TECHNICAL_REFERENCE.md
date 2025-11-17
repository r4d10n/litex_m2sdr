# SI5351 Technical Reference Guide
## Gateware and Software Implementation Details

---

## Code Architecture and Data Flow

### Gateware Module Structure (si5351.py)

```python
class SI5351(LiteXModule):
    """
    SI5351 Clock Generator Module
    
    Components:
    1. LiteI2C - I2C master interface
    2. LiteI2CSequencer - Automatic configuration sequencer
    3. PWM - VCXO tuning control
    4. BUFGMUX - Input clock source selector
    5. DDROutput - Enable signal driver
    """
    
    def __init__(self, pads, i2c_base, with_csr=True):
        # Signals
        self.version   = Signal()      # SI5351 Version (0=B, 1=C)
        self.ss_en     = Signal()      # Spread spectrum enable (B only)
        self.clkin_src = Signal()      # Clock input source selector
        self.clkin_ufl = Signal()      # External uFL input
        
        # I2C Master
        self.i2c = LiteI2C(soc.sys_clk_freq,
            pads=pads,
            i2c_master_tx_fifo_depth=8,
            i2c_master_rx_fifo_depth=8,
        )
        
        # Sequencer
        self.sequencer = ResetInserter()(LiteI2CSequencer(...))
        
        # PWM
        self.pwm = PWM(
            pwm=pwm_o,
            default_enable=1,
            default_width=1024,   # 50% duty
            default_period=2048,  # 61 kHz
        )
        
        # Mux for PWM output
        # SI5351B: Dynamic PWM control
        # SI5351C: Constant 1
        self.comb += pads.pwm.eq(
            Mux(self.version == SI5351_C_VERSION, 1, pwm_o)
        )
        
        # Clock input mux: FPGA 10MHz or external uFL
        si5351_clkin = Signal()
        self.specials += Instance("BUFGMUX",
            i_S  = self.clkin_src,
            i_I0 = ClockSignal("clk10"),
            i_I1 = self.clkin_ufl,
            o_O  = si5351_clkin,
        )
        
        # Enable/Clock-in DDR output
        si5351_ddr_i1 = Signal()
        si5351_ddr_i2 = Signal()
        self.comb += Case(self.version, {
            SI5351_B_VERSION: [
                si5351_ddr_i1.eq(self.ss_en),
                si5351_ddr_i2.eq(self.ss_en),
            ],
            SI5351_C_VERSION: [
                si5351_ddr_i1.eq(1),
                si5351_ddr_i2.eq(0),
            ]
        })
        self.specials += DDROutput(
            clk=si5351_clkin,
            i1=si5351_ddr_i1,
            i2=si5351_ddr_i2,
            o=pads.ssen_clkin,
        )
        
        if with_csr:
            self.add_csr()
```

### Initialization Sequence Decoder

```
Gateware Sequencer Memory (35 entries):

Entry  Register  Value   Description
-----  --------  -----   -----------
 0     0x02      0x33    Interrupt masks
 1     0x03      0x00    Output enable
 2     0x04      0x10    PLL reset control
 3     0x07      0x01    I2C address: 0x60
 4     0x0F      0x00    PLLB source: XTAL (or 0x08 for CLKIN)
 5-12  0x10-0x17 [varies] Output control (CLK0-CLK7)
13-20  0x22-0x29 [varies] PLLB config (VCO)
21-28  0x2A-0x31 [varies] MS0 config (CLK0 divider)
29-36  0x32-0x39 [varies] MS1 config (CLK1 divider)
37-44  0x4A-0x51 [varies] MS4 config (CLK4 divider)
45-51  0x95-0x9B 0x00    Spread spectrum config
52-54  0xA2-0xA4 [varies] VCXO parameters
55-60  0xA5-0xAA 0x00    Phase offset
61     0xB7      0x12    Crystal load capacitance

Total: 62 register writes
```

### Register Configuration Examples

**Default SI5351B-C Configuration (844.8 MHz VCO)**

```c
// From m2sdr_config.h - si5351_xo_38p4m_config
const uint8_t config[][2] = {
    // Interrupt Masks
    { 0x02, 0x33 },
    
    // Output Enable (all enabled)
    { 0x03, 0x00 },
    
    // PLL Reset
    { 0x04, 0x10 },
    
    // I2C Config
    { 0x07, 0x01 },
    
    // Clock Input: Internal XO
    { 0x0F, 0x00 },
    
    // Output Control
    { 0x10, 0x2D },  // CLK0: LVCMOS 4mA, MS0
    { 0x11, 0x2D },  // CLK1: LVCMOS 4mA, MS1
    { 0x12, 0x8C },  // CLK2: Powered down
    { 0x13, 0x8C },  // CLK3: Powered down
    { 0x14, 0x2D },  // CLK4: LVCMOS 4mA, MS4
    { 0x15, 0x8C },  // CLK5: Powered down
    { 0x16, 0x8C },  // CLK6: Powered down
    { 0x17, 0x8C },  // CLK7: Powered down
    
    // PLLB Configuration (VCO = 844.8 MHz)
    // VCO = 25MHz * (42 + 2568/6627024) = 844.8 MHz
    { 0x22, 0x42 },  // a = 42
    { 0x23, 0x40 },  // b[15:8] = 0x40
    { 0x24, 0x00 },  // b[7:0] = 0x00 → b = 16384
    { 0x25, 0x0E },  // c[31:24] = 0x0E
    { 0x26, 0xE5 },  // c[23:16] = 0xE5
    { 0x27, 0xF5 },  // c[15:8] = 0xF5
    { 0x28, 0xBC },  // c[7:0] = 0xBC → c = 0x0EE5F5BC
    { 0x29, 0xC0 },  // Denominator high byte
    
    // MS0: 844.8MHz / 22 = 38.4 MHz
    { 0x2A, 0x00 },  // P3[15:8] = 0x00
    { 0x2B, 0x01 },  // P3[7:0] = 0x01 → P3 = 1
    { 0x2C, 0x00 },  // Reserved
    { 0x2D, 0x09 },  // Integer = 22 (0x16)
    { 0x2E, 0x00 },
    { 0x2F, 0x00 },
    { 0x30, 0x00 },
    { 0x31, 0x00 },
    
    // MS1: 844.8MHz / 8.448 = 100 MHz (fractional)
    { 0x32, 0x00 },
    { 0x33, 0x7D },
    { 0x34, 0x00 },
    { 0x35, 0x02 },  // Integer part = 8
    { 0x36, 0x39 },
    { 0x37, 0x00 },
    { 0x38, 0x00 },
    { 0x39, 0x2B },
    
    // MS4: Same as MS0 (38.4 MHz)
    { 0x4A, 0x00 },
    { 0x4B, 0x01 },
    { 0x4C, 0x00 },
    { 0x4D, 0x09 },
    { 0x4E, 0x00 },
    { 0x4F, 0x00 },
    { 0x50, 0x00 },
    { 0x51, 0x00 },
    
    // Spread Spectrum Disabled
    { 0x95, 0x00 },
    { 0x96, 0x00 },
    { 0x97, 0x00 },
    { 0x98, 0x00 },
    { 0x99, 0x00 },
    { 0x9A, 0x00 },
    { 0x9B, 0x00 },
    
    // VCXO Configuration
    { 0xA2, 0xF2 },
    { 0xA3, 0xFD },
    { 0xA4, 0x01 },
    
    // Phase Offset
    { 0xA5, 0x00 },
    { 0xA6, 0x00 },
    { 0xA7, 0x00 },
    { 0xA8, 0x00 },
    { 0xA9, 0x00 },
    { 0xAA, 0x00 },
    
    // Crystal Load Capacitance
    { 0xB7, 0x12 },  // 6pF loading
};
```

---

## Software I2C Driver Implementation

### Transaction Flow Diagram

```
m2sdr_si5351_i2c_write(slave_addr=0x60, reg=0x20, data=0x42):
    ↓
[1] Reset I2C (clear FIFOS)
    • Set ACTIVE = 0
    • Set SETTINGS = 0
    • Flush RX FIFO while (STATUS.RX_READY)
    ↓
[2] Configure transaction (TX=2 bytes, RX=0)
    • Set SETTINGS = (0 << 8) | 2
    ↓
[3] Set slave address
    • Set ADDR = 0x60 (shifted: 0xC0 on wire)
    ↓
[4] Start transaction
    • Set ACTIVE = 1
    ↓
[5] Wait for TX ready
    • Busy-wait: while !(STATUS.TX_READY)
    • Timeout: 100ms
    ↓
[6] Check for NACK
    • if (STATUS.NACK) return false
    ↓
[7] Send register address and data
    • Set RXTX = (0x20 << 8) | 0x42
    • Byte 0 (on I2C): Register address = 0x20
    • Byte 1 (on I2C): Data = 0x42
    ↓
[8] Wait for TX ready
    • Busy-wait: while !(STATUS.TX_READY)
    • Timeout: 100ms
    ↓
[9] Check for NACK
    • if (STATUS.NACK) return false
    ↓
[10] Transaction complete
    • I2C stop condition auto-generated
    • return true
```

### Error Handling State Machine

```
Entry Point: m2sdr_si5351_i2c_write()

If (len != 1):
    return false  // Only single-byte writes supported

Reset I2C:
    ACTIVE = 0
    SETTINGS = 0
    while (RX_READY):
        read RXTX  // Flush

Configure:
    SETTINGS = 2  // 2 TX bytes, 0 RX

Set Address:
    ADDR = slave_addr

Start:
    ACTIVE = 1

Wait TX:
    timeout = 100000
    loop:
        status = read STATUS
        if (timeout-- <= 0):
            return false  // Timeout
        if (status & TX_READY):
            break
        usleep(1)

Check NACK:
    if (status & NACK):
        return false

Send Data:
    RXTX = (reg_addr << 8) | data

Wait TX (again):
    [same as above]

Check NACK:
    [same as above]

Success:
    return true
```

### Multi-Register Configuration Sequence

```c
void m2sdr_si5351_i2c_config(void *conn, uint8_t i2c_addr, 
                              const uint8_t config[][2], size_t len)
{
    // Step 1: Wait for SYS_INIT to clear
    int timeout = 100;
    uint8_t status = 0;
    while (timeout-- > 0) {
        if (m2sdr_si5351_i2c_read(conn, i2c_addr, 0, &status, 1, false)) {
            if ((status & 0x80) == 0) {  // SYS_INIT = bit 7
                break;
            }
        }
        usleep(1000);  // 1ms
    }
    if (timeout <= 0) return;  // Initialization timeout
    
    // Step 2: Disable all outputs
    uint8_t val = 0xFF;
    m2sdr_si5351_i2c_write(conn, i2c_addr, 3, &val, 1);
    
    // Step 3: Power down all drivers
    val = 0x80;
    for (int i = 16; i <= 23; i++) {
        m2sdr_si5351_i2c_write(conn, i2c_addr, i, &val, 1);
    }
    
    // Step 4: Set interrupt masks
    val = 0x00;
    m2sdr_si5351_i2c_write(conn, i2c_addr, 2, &val, 1);
    
    // Step 5: Apply configuration
    for (int i = 0; i < len; i++) {
        uint8_t reg = config[i][0];
        uint8_t data = config[i][1];
        m2sdr_si5351_i2c_write(conn, i2c_addr, reg, &data, 1);
    }
    
    // Step 6: PLL soft reset
    val = 0xAC;
    m2sdr_si5351_i2c_write(conn, i2c_addr, 177, &val, 1);
    
    // Step 7: Wait for PLL lock
    timeout = 100;
    while (timeout-- > 0) {
        if (m2sdr_si5351_i2c_read(conn, i2c_addr, 1, &status, 1, false)) {
            if ((status & 0x60) == 0) {  // LOL_B and LOL_A bits
                break;
            }
        }
        usleep(1000);
    }
    if (timeout <= 0) return;  // PLL lock timeout
    
    // Step 8: Enable all outputs
    val = 0x00;
    m2sdr_si5351_i2c_write(conn, i2c_addr, 3, &val, 1);
}
```

---

## Hardware Integration Points

### CSR Register Mapping

```python
# From litex_m2sdr.py:150-196
SoCCore.csr_map = {
    "si5351": 20,  # Base address offset
    ...
}

# Generated CSR addresses (example, exact addresses vary):
CSR_SI5351_BASE                          = auto
CSR_SI5351_CONTROL_ADDR                  = base + 0x00
CSR_SI5351_CONTROL_VERSION_OFFSET        = 0  (1 bit)
CSR_SI5351_CONTROL_CLKIN_SRC_OFFSET      = 1  (1 bit)
CSR_SI5351_CONTROL_SS_EN_OFFSET          = 2  (1 bit)
CSR_SI5351_CONTROL_SEQ_RESET_OFFSET      = 8  (pulse)

CSR_SI5351_STATUS_ADDR                   = base + 0x04
CSR_SI5351_STATUS_SEQ_DONE_OFFSET        = 8  (1 bit)

CSR_SI5351_I2C_BASE                      = i2c_base_addr
CSR_SI5351_I2C_MASTER_ACTIVE_ADDR        = i2c_base + 0x04
CSR_SI5351_I2C_MASTER_SETTINGS_ADDR      = i2c_base + 0x08
CSR_SI5351_I2C_MASTER_ADDR_ADDR          = i2c_base + 0x0C
CSR_SI5351_I2C_MASTER_RXTX_ADDR          = i2c_base + 0x10
CSR_SI5351_I2C_MASTER_STATUS_ADDR        = i2c_base + 0x14

CSR_PWM_BASE                             = auto
CSR_PWM_ENABLE_ADDR                      = base + 0x00
CSR_PWM_WIDTH_ADDR                       = base + 0x04
CSR_PWM_PERIOD_ADDR                      = base + 0x08
```

### Platform Pin Configuration

```python
# From litex_m2sdr_platform.py:28-37
("si5351", 0,
    Subsignal("scl",        Pins("AA20"), Misc("PULLUP=TRUE"),                IOStandard("LVCMOS33")),
    Subsignal("sda",        Pins("AB21"), Misc("PULLUP=TRUE"),                IOStandard("LVCMOS33")),
    Subsignal("ssen_clkin", Pins("W22"),  Misc("SLEW=SLOW"), Misc("DRIVE=4"), IOStandard("LVCMOS33")),
    Subsignal("pwm",        Pins("W19"),                                      IOStandard("LVCMOS33")),
),

# Clock outputs
("si5351_clk0", 0, Pins("J19"), IOStandard("LVCMOS33")),   # 38.4 MHz
("si5351_clk1", 0, Pins("E19"), IOStandard("LVCMOS33")),   # 100 MHz
("si5351_clk2", 0, Pins("H4"),  IOStandard("LVCMOS25")),   # 40 MHz (alt)
("si5351_clk3", 0, Pins("R4"),  IOStandard("LVCMOS25")),   # 40 MHz (alt)
```

### Timing Constraints

```python
# From litex_m2sdr_platform.py:240-243
self.add_period_constraint(self.lookup_request("clk100",      loose=True), 1e9/100e6)  # 10.0 ns
self.add_period_constraint(self.lookup_request("si5351_clk0", loose=True), 1e9/38.4e6) # 26.0 ns
self.add_period_constraint(self.lookup_request("si5351_clk1", loose=True), 1e9/100e6)  # 10.0 ns
self.add_period_constraint(self.lookup_request("sync_clk_in", loose=True), 1e9/10e6)   # 100.0 ns
```

---

## Frequency Calculation Examples

### Example 1: 38.4 MHz Output

**VCO Configuration:**
```
Input: 25 MHz XO
Target VCO: 844.8 MHz
Multiplier: 844.8 / 25 = 33.792

Register Values:
  a = 33 (integer part)
  b = 79 (fractional numerator)
  c = 100 (fractional denominator)
  Result: 33 + 79/100 = 33.79 ≈ 33.792
```

**Output Divider:**
```
VCO: 844.8 MHz
Output: 38.4 MHz
Divider: 844.8 / 38.4 = 22

Multisynth Configuration:
  P = 22
  P1 = 22
  P2 = 0
  P3 = 1
```

### Example 2: 100 MHz Output (Integer Approximation)

**VCO: 844.8 MHz (as above)**

**Output Divider:**
```
VCO: 844.8 MHz
Output: 100 MHz
Divider: 844.8 / 100 = 8.448

Multisynth Configuration:
  P = 8.448
  Integer part: 8
  Fractional part: 0.448
  
  The fractional part is represented in registers as:
    P2 = fractional numerator
    P3 = fractional denominator
```

### Example 3: Using 10 MHz External Clock

**VCO Configuration:**
```
Input: 10 MHz external clock
Target VCO: 844.8 MHz
Multiplier: 844.8 / 10 = 84.48

Register Values (approximately):
  a = 84
  b = numerator
  c = denominator
  
  Register 0x0F = 0x08  // Enable CLKIN input, DIV=1
```

---

## Debugging and Verification

### Status Register Bits

```c
// Register 0x00: Device Status
Bit 7: SYS_INIT   (1 = system initializing, 0 = ready)
Bit 6: LOL_B      (1 = PLLB unlocked, 0 = locked)
Bit 5: LOL_A      (1 = PLLA unlocked, 0 = locked)
Bit 4: LOS        (1 = loss of signal on CLKIN)
Bit 3: (reserved)
Bit 2: (reserved)
Bit 1: REVID[1]   (revision ID)
Bit 0: REVID[0]

// Register 0x01: Sticky Flags
Bit 7: SYS_INIT_STKY
Bit 6: LOL_B_STKY
Bit 5: LOL_A_STKY
Bit 4: LOS_STKY
```

### Verification Procedure

```c
// 1. Check device is present and responding
uint8_t device_id = 0;
if (!m2sdr_si5351_i2c_read(conn, 0x60, 0, &device_id, 1, true)) {
    printf("SI5351 not responding\n");
    return;
}

// 2. Check PLL lock status
uint8_t status = 0;
m2sdr_si5351_i2c_read(conn, 0x60, 0, &status, 1, false);
printf("SYS_INIT: %d, LOL_A: %d, LOL_B: %d, LOS: %d\n",
    (status >> 7) & 1, (status >> 5) & 1, (status >> 6) & 1, (status >> 4) & 1);

// 3. Measure output frequencies (via TimeGenerator)
uint32_t clk_freqs[8];
for (int i = 0; i < 8; i++) {
    // Use TimeGenerator measurement core
    // clk_freqs[i] = measure_clock_frequency(i);
}

// 4. Verify configuration matches registers
for (int i = 0; i < config_len; i++) {
    uint8_t reg_addr = config[i][0];
    uint8_t expected = config[i][1];
    uint8_t actual = 0;
    m2sdr_si5351_i2c_read(conn, 0x60, reg_addr, &actual, 1, false);
    if (actual != expected) {
        printf("Mismatch: reg 0x%02X expected 0x%02X got 0x%02X\n",
            reg_addr, expected, actual);
    }
}
```

---

## Performance Metrics

| Parameter | Value | Notes |
|-----------|-------|-------|
| I2C Clock Speed | 100-400 kHz | Typical: 100 kHz |
| Configuration Time | ~1-2 ms | For full 35-register sequence |
| PLL Lock Time | ~10-20 ms | After soft reset |
| Output Stability | < 100 ppm | After warm-up |
| Jitter (RMS) | < 1 ps | Integer dividers |
| Frequency Resolution | 0.1 ppm | Via fractional dividers |
| PWM Frequency | ~61 kHz | 125 MHz / 2048 |
| VCXO Tuning Range | ±100 ppm | Register 0xA2-0xA4 |

---

## Known Limitations

1. **I2C Single-Byte Operations**: Only single-byte read/write supported (len=1)
2. **Sequential Configuration**: Registers must be programmed in order (gateware sequencer)
3. **PLLA Not Used**: Only PLLB configured in current implementation
4. **Fixed VCO**: VCO frequency not reconfigurable at runtime (requires register reload)
5. **PWM Resolution**: PWM duty cycle limited to 2048 steps
6. **ClkIn Auto-Switch**: Manual CSR control required (no automatic fallback)

---

## Future Enhancement Opportunities

1. **Dynamic Frequency Switching**: Implement runtime VCO/divider reconfiguration
2. **Spread Spectrum Support**: Enable SSC on SI5351B for EMI reduction
3. **Dual-PLL Mode**: Use PLLA for secondary clock source
4. **Auto-Frequency Correction**: Phase-locked loop to external reference
5. **Output Enable Control**: Individual output enable via CSR
6. **Temperature Compensation**: VCXO temperature drift correction

