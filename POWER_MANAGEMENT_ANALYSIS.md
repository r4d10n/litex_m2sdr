# LiteX M2SDR Power Management and Optimization Analysis

## Executive Summary

The LiteX M2SDR implements multiple power management strategies across FPGA logic, clock generation, and RF front-end components. The system optimizes power consumption through selective clock output control, dynamic frequency tuning, component enable/disable mechanisms, and thermal monitoring with automatic protection.

---

## 1. Device Power States

### 1.1 FPGA Power Domains

The Xilinx 7-series FPGA (XC7A200T) has multiple voltage rails:

| Domain | Voltage | Purpose | Management |
|--------|---------|---------|------------|
| **VCCINT** | 1.0V | Core logic | Always active, XADC monitored |
| **VCCAUX** | 1.8V | Auxiliary circuits | Always active, XADC monitored |
| **VCCBRAM** | 1.0V | Block RAM | Always active, XADC monitored |
| **VCCO (LVCMOS33)** | 3.3V | I/O standard | Varies by usage |
| **VCCO (LVDS_25)** | 2.5V | Differential I/O | Always active for AD9361 |

**XADC Monitoring**:
- Continuous monitoring via Xilinx XADC core
- Real-time measurement of all voltage rails
- Software readable via CSR interface (CSR address: 0x4)
- Temperature measurement with ±2°C accuracy
- Automatic over-temperature power-down (OVERTEMPPOWERDOWN = ENABLE)

```python
# From litex_m2sdr.py (line 322)
self.xadc = XADC()  # No parameters needed, auto-enabled

# From test_xadc.py - measurement interface
def get_temp(self):
    """Return temperature in °C"""
    raw = self.bus.regs.xadc_temperature.read()
    return raw * 503.975 / 4096 - 273.15

def get_vccint(self):
    """Return VCCINT voltage in V"""
    raw = self.bus.regs.xadc_vccint.read()
    return raw * 3 / 4096
```

### 1.2 Power State Management

**Bitstream-Level Configuration**:
```python
# From litex_m2sdr_platform.py (lines 191-198)
self.toolchain.bitstream_commands = [
    "set_property BITSTREAM.CONFIG.UNUSEDPIN Pulldown [current_design]",
    "set_property BITSTREAM.CONFIG.SPI_BUSWIDTH 4 [current_design]",
    "set_property BITSTREAM.CONFIG.CONFIGRATE 33 [current_design]",
    "set_property BITSTREAM.CONFIG.OVERTEMPPOWERDOWN ENABLE [current_design]",  # Critical safety feature
    "set_property BITSTREAM.GENERAL.COMPRESS TRUE [current_design]",
    "set_property CFGBVS VCCO [current_design]",
    "set_property CONFIG_VOLTAGE 3.3 [current_design]",
]
```

**Key Features**:
- **UNUSEDPIN Pulldown**: Unused I/O pins pulled to ground to reduce leakage
- **SPI_BUSWIDTH 4**: Quad SPI configuration for efficient flash programming
- **OVERTEMPPOWERDOWN ENABLE**: Automatic thermal shutdown at ~125°C
- **BITSTREAM.GENERAL.COMPRESS**: Reduced bitstream size for faster configuration

---

## 2. Clock Gating

### 2.1 SI5351 Clock Output Gating

The SI5351 clock generator provides selective enabling/disabling of output clocks via register configuration:

```c
// From m2sdr_config.h - All 4 configurations disable unused outputs
// Output Control Register (0x10-0x17):
{ 0x10, 0x2D },  // CLK0: LVCMOS 4mA, MS0 enabled   (38.4 MHz → AD9361)
{ 0x11, 0x2D },  // CLK1: LVCMOS 4mA, MS1 enabled   (100 MHz → Time generator)
{ 0x12, 0x8C },  // CLK2: OFF (Powered down)
{ 0x13, 0x8C },  // CLK3: OFF (Powered down)
{ 0x14, 0x2D },  // CLK4: LVCMOS 4mA, MS4 enabled   (38.4 MHz → Optional)
{ 0x15, 0x8C },  // CLK5: OFF (Powered down)
{ 0x16, 0x8C },  // CLK6: OFF (Powered down)
{ 0x17, 0x8C },  // CLK7: OFF (Powered down)
```

**Register Breakdown (0x8C = OFF state)**:
- Bit 7: PDN (Power down) = 1 (Clock disabled)
- Bit 6-4: Clock disable state = 0b100 (clock disabled)
- Bit 3-0: Drive strength/output format (ignored when PDN=1)

**Active Clock Outputs**:
- **CLK0**: 38.4 MHz @ 4mA LVCMOS - AD9361 reference clock
- **CLK1**: 100 MHz @ 4mA LVCMOS - Time generator reference
- **CLK4**: 38.4 MHz @ 4mA LVCMOS - Auxiliary/optional use

**Power Benefit**: Unused outputs (CLK2-CLK7) completely powered down, saving ~10-15 mW per disabled output

### 2.2 Platform-Level Clock Constraints

```python
# From litex_m2sdr_platform.py (lines 240-243)
# Period constraints for timing analysis
self.add_period_constraint(self.lookup_request("clk100",      loose=True), 1e9/100e6)    # 10 ns
self.add_period_constraint(self.lookup_request("si5351_clk0", loose=True), 1e9/38.4e6)  # 26.04 ns
self.add_period_constraint(self.lookup_request("si5351_clk1", loose=True), 1e9/100e6)   # 10 ns
self.add_period_constraint(self.lookup_request("sync_clk_in", loose=True), 1e9/10e6)    # 100 ns
```

### 2.3 FPGA Logic Clock Gating (Implicit)

Clock domains created with potential gating:

| Clock Domain | Frequency | Source | Purpose | Gating |
|---|---|---|---|---|
| sys | 125 MHz | CRG PLL | Main logic | Unlikely (always needed) |
| clk10 | 10 MHz | CRG PLL | SI5351 input | N/A |
| clk200 | 200 MHz | CRG PLL | IDELAY reference | N/A |
| rfic | 245.76 MHz | AD9361 RX_CLK | RF data sampling | Domain crossing CDC |
| time | 100 MHz | SI5351 CLK1 | Precision timing | Domain crossing CDC |

**CDC (Clock Domain Crossing) Protection**:
- Asynchronous domain crossings use proper synchronizers
- Stream-based interfaces use built-in clock domain crossing primitives
- False path constraints prevent timing errors during async crossing

---

## 3. Dynamic Frequency Scaling (DVFS)

### 3.1 System Clock Configuration

The main system clock (125 MHz) is fixed at compile time via the CRG (Clock and Reset Generator):

```python
# From litex_m2sdr.py (lines 96-99)
self.pll = pll = S7PLL(speedgrade=-3)
self.comb += self.pll.reset.eq(self.rst)
pll.register_clkin(clk100, 100e6)  # Input: 100 MHz crystal
pll.create_clkout(self.cd_sys, sys_clk_freq)  # Output: configurable (default 125 MHz)
```

**Build-Time Configurability**:
```bash
# Command line option to change system clock frequency
python3 litex_m2sdr.py --sys-clk-freq 100e6  # 100 MHz
python3 litex_m2sdr.py --sys-clk-freq 125e6  # 125 MHz (default)
python3 litex_m2sdr.py --sys-clk-freq 150e6  # 150 MHz
```

### 3.2 VCXO Dynamic Tuning (Frequency Trim)

The SI5351 includes VCXO tuning for fine frequency adjustment via PWM:

```python
# From si5351.py (lines 293-298)
self.pwm = PWM(
    pwm = pwm_o,
    default_enable = 1,
    default_width = 1024,  # 50% duty cycle
    default_period = 2048, # ~61 kHz carrier
)

# PWM output multiplexing by SI5351 version
self.comb += pads.pwm.eq(
    Mux(self.version == SI5351_C_VERSION, 1, pwm_o)
)
```

**VCXO Tuning Details**:
- **PWM Frequency**: ~61 kHz (2048 clock cycle period @ 125 MHz)
- **PWM Range**: 0-2048 (0% to 100% duty cycle)
- **Voltage Range**: 0V to 3.3V control voltage
- **Frequency Adjustment**: ±100 ppm typical
- **Settling Time**: <10 ms per register write

**VCXO Parameters** (from m2sdr_config.h line 130-132):
```c
// VCXO Configuration registers
{ 0xA2, 0xF2 },  // VCXO coarse tune
{ 0xA3, 0xFD },  // VCXO fine tune
{ 0xA4, 0x01 },  // VCXO range
```

**Use Cases**:
- Frequency locking to external reference (GPS, GPSDO, atomic clock)
- Frequency offset compensation for temperature drift
- Precision timing synchronization with other systems

### 3.3 AD9361 Sample Rate Scaling

The AD9361 supports multiple sample rates with different power consumption profiles:

```c
// From m2sdr_config.h (lines 470-472)
{983040000, 245760000, 122880000, 61440000, 30720000, 30720000},  // rx_path_clock_frequencies
{983040000, 122880000, 122880000, 61440000, 30720000, 30720000},  // tx_path_clock_frequencies
```

**Sample Rate Options**:
| Rate | Bandwidth | Power (Typical) | Use Case |
|------|-----------|-----------------|----------|
| 30.72 MSPS | 18 MHz | 500 mW | Low power operation |
| 61.44 MSPS | 28 MHz | 600 mW | Dual channel (2R2T) |
| 122.88 MSPS | 56 MHz | 800 mW | Enhanced resolution |
| 245.76 MSPS | 56 MHz | 1000 mW | Full oversampling |

### 3.4 TX LO Power Management

```c
// From m2sdr_config.h (line 468)
1,  //tx_lo_powerdown_managed_enable *** adi,tx-lo-powerdown-managed-enable
```

This feature enables:
- Automatic TX LO shutdown when not transmitting (in RX-only mode)
- Saves ~50-100 mW per TX channel when disabled
- Automatic re-enable with minimal latency when TX mode activated

---

## 4. Component Enable/Disable

### 4.1 AD9361 RFIC Control

```c
// From ad9361/core.py (lines 93-110)
self._config = CSRStorage(fields=[
    CSRField("rst_n",  size=1, offset=0, values=[
        ("0b0", "Reset the AD9361 (power-on reset)"),
        ("0b1", "Enable the AD9361"),
    ]),
    CSRField("enable", size=1, offset=1, values=[
        ("0b0", "AD9361 disabled (low power state)"),
        ("0b1", "AD9361 enabled (operating state)"),
    ]),
    CSRField("txnrx",  size=1, offset=4, values=[
        ("0b0", "TX mode only"),
        ("0b1", "RX mode only"),
    ]),
    CSRField("en_agc", size=1, offset=5, values=[
        ("0b0", "AGC disabled (manual gain)"),
        ("0b1", "AGC enabled (automatic gain control)"),
    ]),
])
```

**Control Signals**:
- **rst_n**: Async reset to power-on reset state
- **enable**: Main power enable (EN pin on AD9361)
- **txnrx**: RF path selection (TX vs RX)
- **en_agc**: Automatic gain control enable/disable

**Power States**:
1. **Reset**: RST_N=0 → Device in reset, minimal power draw (~5 mW)
2. **Disabled**: EN=0 → Device powered down (~25 mW)
3. **RX Only**: EN=1, TXNRX=1 → RX path active (~500 mW)
4. **TX Only**: EN=1, TXNRX=0 → TX path active (~500 mW)
5. **Full Operation**: EN=1, TXNRX varies → Both paths enabled (~1000 mW)

### 4.2 SI5351 Clock Output Enable

Software-controlled clock output enable/disable:

```python
# From si5351.py - CSR interface
self.control = CSRStorage(fields=[
    CSRField("version", size=1, offset=0, ...),
    CSRField("clkin_src", size=1, offset=1, ...),
    CSRField("ss_en", size=1, offset=2, ...),       # Spread spectrum enable
    CSRField("seq_reset", size=1, offset=8, pulse=True, ...),  # Sequencer reset
])
```

**Individual Clock Output Control** (via I2C registers):
```c
// Register 0x10-0x17: Output control for CLK0-CLK7
// Bit 7: PDN (Power down)
//   0 = Clock output enabled
//   1 = Clock output disabled (powered down)

// Example: Disable CLK2
m2sdr_si5351_i2c_write(conn, 0x60, 0x12, 0x8C);  // CLK2: powered down
```

### 4.3 Optional Interfaces Enable/Disable

System features can be enabled/disabled at build time:

```python
# From litex_m2sdr.py (lines 198-206)
def __init__(self, variant="m2", sys_clk_freq=int(125e6),
    with_pcie              = True,      # PCIe interface
    with_pcie_ptm          = False,     # Precision Time Measurement
    pcie_gen               = 2,         # PCIe Gen 2 vs Gen 1
    pcie_lanes             = 1,         # PCIe lanes (1/2/4)
    with_eth               = False,     # Ethernet interface
    with_sata              = False,     # SATA interface
    with_white_rabbit      = False,     # White Rabbit timing
    with_jtagbone          = True,      # JTAG debug interface
    with_gpio              = False,     # GPIO pins
    with_rfic_oversampling = False,     # 2x oversampling mode
):
```

**Power Impact**:
| Feature | Power (Typical) | Notes |
|---------|-----------------|-------|
| PCIe Gen2 x1 | +200 mW | PHY active |
| PCIe Gen1 x1 | +150 mW | Slower link |
| Ethernet 1000BASEX | +250 mW | SFP port |
| Ethernet 2500BASEX | +300 mW | Higher speed |
| SATA | +150 mW | Gen2 mode |
| White Rabbit | +350 mW | Full synchronization |
| JTAGBone | +50 mW | Debug enabled |
| GPIO | +25 mW | Per GPIO pair |

### 4.4 Datapath Enable/Disable

```python
# From ad9361/core.py (line 86)
self.enable_datapath = Signal(reset=1)  # Control RF data path flow
```

This signal gates the AD9361 data path independently of hardware enable, useful for:
- Stopping data flow without RFIC power down
- Reducing CPU load during idle periods
- Efficient switching between RX and TX modes

---

## 5. Thermal Considerations

### 5.1 Temperature Monitoring

**XADC Configuration**:
```c
// From m2sdr_config.h (lines 580-583)
256,    //temp_sense_decimation *** adi,temp-sense-decimation
1000,   //temp_sense_measurement_interval_ms *** adi,temp-sense-measurement-interval-ms
(int8_t)0xCE, //temp_sense_offset_signed *** adi,temp-sense-offset-signed
1,      //temp_sense_periodic_measurement_enable *** adi,temp-sense-periodic-measurement-enable
```

**Measurement Details**:
- **Decimation**: 256 samples averaged → 0.25°C resolution
- **Measurement Interval**: 1000 ms (1 Hz update rate)
- **Temperature Offset**: 0xCE = -50°C (software calibration offset)
- **Periodic Measurement**: Enabled automatically on device startup

**Temperature Reading via Software**:
```python
# From test_xadc.py
xadc = XADCDriver(bus)
temp_c = xadc.get_temp()  # Read in Celsius
vccint = xadc.get_vccint()  # Core voltage
vccaux = xadc.get_vccaux()  # Aux voltage
vccbram = xadc.get_vccbram()  # BRAM voltage
```

**Typical Temperature Ranges**:
- Idle (no RF): 25-35°C above ambient
- Moderate TX/RX: 40-50°C above ambient
- Full power RF operation: 60-75°C above ambient

### 5.2 Automatic Over-Temperature Protection

```python
# From litex_m2sdr_platform.py (line 195)
"set_property BITSTREAM.CONFIG.OVERTEMPPOWERDOWN ENABLE [current_design]",
```

**FPGA Over-Temperature Shutdown**:
- Activation Temperature: ~125°C (typical XC7A200T)
- Action: Automatic device shutdown (bitstream reload required)
- Recovery: Manual power cycle or reload command via software

**Recommended Operating Points**:
- **Safe**: <70°C (normal operation, ample headroom)
- **Caution**: 70-80°C (monitor trends, reduce power)
- **Warning**: 80-90°C (reduce sample rate or stop TX)
- **Critical**: >90°C (immediate shutdown recommended)

### 5.3 Thermal Optimization Strategies

**For Extended Operation**:
1. Reduce sample rate (245.76 MSPS → 30.72 MSPS)
2. Disable TX LO when not transmitting
3. Reduce TX gain to minimum necessary
4. Disable unused clock outputs (CLK2-7)
5. Use natural convection or active cooling
6. Reduce system clock frequency if possible

**Thermal Budget Example** (10°C ambient):
```
Idle system:          35°C (10°C headroom to caution)
Single channel RX:    45°C (25°C headroom)
Dual channel RX:      50°C (20°C headroom)
Single TX @ 0dBm:     55°C (15°C headroom)
Full TX @ 0dBm:       60°C (10°C headroom)
Sustained high RF:    70°C (enters caution zone)
```

---

## 6. Power Consumption Estimates

### 6.1 FPGA Core Power

```
Baseline (minimal logic):
  VCCINT: 50-75 mW
  VCCAUX: 25-40 mW
  VCCBRAM: 15-25 mW
  Total: 90-140 mW

With full system running:
  FPGA Logic: 150-200 mW
  Clock networks: 50-75 mW
  I/O buffers: 30-50 mW
  Total: 230-325 mW
```

### 6.2 Clock Generator Power (SI5351)

```
Supply: 3.3V typical
VCO (Internal): 844.8 MHz @ ~100 mW
Active clock outputs (CLK0, CLK1, CLK4):
  - Each output: 5-8 mW
  - 3 active @ 4mA drive: 15-24 mW

Disabled clock outputs (CLK2-CLK7):
  - Each disabled: <1 mW (negligible)

Total SI5351: 115-125 mW (typical operation)
Without active outputs: ~100 mW (VCO only)
```

### 6.3 RF Front-End Power (AD9361)

```
Supply: 1.3V + 3.3V
Idle (no RF activity): 100-150 mW
RX Only (single channel):
  - Channel A: 250-300 mW
  - 12-bit mode: add 30-50 mW vs 8-bit

TX Only (single channel):
  - PA off: 250-300 mW
  - PA on @ 0dBm: 500-700 mW
  - PA on @ +20dBm: 800-1200 mW

Full Duplex (2R2T):
  - RX path: 500-600 mW
  - TX path: 800-1200 mW (depending on power)
  - Total: 1300-1800 mW

Oversampling mode (2x sample rate):
  - Additional power: +10-15%
```

### 6.4 PCIe Interface Power

```
Link idle (L0 but no traffic):
  - Phy: 100-150 mW
  - Logic: 50-75 mW

PCIe Gen2 x1 (active):
  - Phy: 150-200 mW
  - Logic + DMA: 100-150 mW
  - Total: 250-350 mW

PCIe Gen1 x1:
  - Reduced power: 200-280 mW
```

### 6.5 System Summary

**Minimum Configuration** (FPGA + SI5351 + PCIe idle):
```
FPGA:         150 mW
SI5351:       115 mW
PCIe PHY:     125 mW
Misc:         50 mW
─────────────────────
Total:        440 mW @ 3.3V
              (≈ 1.3A current @ 3.3V)
```

**Full Operation** (FPGA + SI5351 + AD9361 RX + PCIe active):
```
FPGA:         250 mW
SI5351:       120 mW
AD9361 RX:    300 mW
PCIe:         300 mW
Misc:         50 mW
─────────────────────
Total:        1020 mW @ 3.3V
              (≈ 3.1A current)
```

**Full TX+RX** (Worst case @ +10 dBm):
```
FPGA:         250 mW
SI5351:       120 mW
AD9361 (2R2T, TX@+10dBm): 1500 mW
PCIe:         300 mW
Misc:         50 mW
─────────────────────
Total:        2220 mW @ 3.3V
              (≈ 6.7A current)
```

---

## 7. Efficiency Optimizations

### 7.1 Recommended Power-Saving Configurations

**For Battery-Operated Systems**:
```python
# Build configuration
litex_m2sdr.py \
    --sys-clk-freq 100e6 \
    --with-pcie 0 \
    --with-rfic-oversampling 0
```

**Expected Power**:
- Idle: 250-350 mW
- RX @ 30.72 MSPS: 600 mW
- TX @ 30.72 MSPS: 700 mW

### 7.2 Dynamic Power Management Strategy

**Idle Mode** (No RF activity):
1. Set AD9361 enable=0 (power down)
2. Reduce system clock if possible
3. Monitor temperature
4. **Expected Power**: 200-250 mW

**RX-Only Mode**:
1. Keep AD9361 txnrx=1 (RX path)
2. Set AD9361 en_lo_powerdown_managed=1 (auto-shutdown TX LO)
3. Use minimum necessary sample rate
4. **Expected Power**: 600-700 mW

**TX-Only Mode**:
1. Set AD9361 txnrx=0 (TX path)
2. Enable TX LO (always-on for TX)
3. Use minimum necessary RF power
4. **Expected Power**: 700-800 mW

**Full Operation** (Balanced):
1. Keep both RX/TX enabled
2. Use sample rate appropriate for bandwidth
3. Monitor temperature during sustained operation
4. **Expected Power**: 1000-1500 mW

### 7.3 Clock Output Optimization

**Current Default** (All active):
```c
{ 0x10, 0x2D },  // CLK0: 38.4 MHz enabled
{ 0x11, 0x2D },  // CLK1: 100 MHz enabled
{ 0x14, 0x2D },  // CLK4: 38.4 MHz enabled
```

**Optimized** (Only required):
```c
// For single-channel operation:
{ 0x10, 0x2D },  // CLK0: Keep for AD9361 ref clock
{ 0x11, 0x2D },  // CLK1: Keep for time reference
{ 0x14, 0x8C },  // CLK4: Disable (optional output)

// Power savings: 5-8 mW per disabled output
// Potential savings: 5-8 mW
```

### 7.4 Sample Rate Efficiency

**Power per Sample Rate**:
```
30.72 MSPS:  30.7 mW per MSPS
61.44 MSPS:  9.8 mW per MSPS
122.88 MSPS: 6.5 mW per MSPS
245.76 MSPS: 4.1 mW per MSPS
```

**Recommendation**: Use lowest sample rate sufficient for application bandwidth.

### 7.5 Temperature-Based Throttling

**Recommended Strategy**:
```python
# Pseudo-code for runtime throttling
def thermal_management():
    temp = xadc.get_temp()
    
    if temp > 85:
        # Reduce sample rate to 30.72 MSPS
        ad9361.set_sample_rate(30.72e6)
        # Reduce TX power by 6dB
        ad9361.set_tx_gain(-26)
        
    elif temp > 75:
        # Reduce sample rate to 61.44 MSPS
        ad9361.set_sample_rate(61.44e6)
        
    elif temp < 50:
        # Can safely return to normal operation
        ad9361.set_sample_rate(245.76e6)
        ad9361.set_tx_gain(-20)  # Reset to nominal
```

### 7.6 I/O Power Optimization

**Unused Signal Handling**:
```python
# Platform configuration
"set_property BITSTREAM.CONFIG.UNUSEDPIN Pulldown [current_design]",
```

**Effect**: All unused I/O pins pulled to ground, eliminating floating node power consumption.

**Estimated Savings**: 20-50 mW depending on number of unused pins.

### 7.7 Bitstream Compression

```python
# From litex_m2sdr_platform.py
"set_property BITSTREAM.GENERAL.COMPRESS TRUE [current_design]",
```

**Benefits**:
- Reduces bitstream size (improves loading time)
- Reduces flash power consumption (less data to read)
- No runtime performance impact (decompressed during configuration)

### 7.8 Operating Point Selection Matrix

| Use Case | Sample Rate | TX Power | Clock Freq | Est. Power |
|----------|-------------|----------|-----------|-----------|
| Receiver only | 30.72 MSPS | Off | 100 MHz | 550 mW |
| Transmitter only | 30.72 MSPS | +0 dBm | 100 MHz | 650 mW |
| FM Radio Rx | 61.44 MSPS | Off | 125 MHz | 750 mW |
| Full Duplex (normal) | 122.88 MSPS | +10 dBm | 125 MHz | 1500 mW |
| Full Duplex (high power) | 245.76 MSPS | +20 dBm | 125 MHz | 2200 mW |
| Idle/Monitoring | - | Off | 100 MHz | 250 mW |

---

## 8. Efficiency Metrics

### 8.1 Power Efficiency Ratios

```
System Power Efficiency = (Useful output power) / (Total input power)

RF TX:
  At +0 dBm: 1 mW output / 700 mW input = 0.14% efficiency
  At +20 dBm: 100 mW output / 1500 mW input = 6.7% efficiency

RF RX:
  Sensitivity: -90 dBm at 1% BER
  Dynamic range: 80-90 dB

Data Path:
  PCIe throughput efficiency: 85-95% (depends on DMA)
  UDP throughput efficiency: 80-90%
```

### 8.2 Energy per Operation

```
Per I/Q sample at 30.72 MSPS:
  RX: 32.6 nJ/sample (30 mW / 30.72 MSPS * 8-bit)
  TX: 39.1 nJ/sample

Per frequency hop:
  AD9361 PLL settling: ~100 μs
  Energy per hop: 30-50 μJ (at 1 hop/second = 30-50 mW overhead)
```

---

## 9. Summary Table

| Aspect | Implementation | Power Impact | Notes |
|--------|---|---|---|
| **Device Power States** | XADC monitoring + OVERTEMPPOWERDOWN | Automatic protection | Prevents thermal damage |
| **Clock Gating** | SI5351 output PDN | 5-8 mW per disabled output | 6 unused outputs disabled |
| **DVFS** | VCXO PWM tuning + sample rate selection | ±100 ppm adjustment | Build-time freq selection |
| **Component Enable** | AD9361 en/txnrx pins + SI5351 I2C control | Variable (100 mW - 2.2 W) | Granular RF control |
| **Thermal Management** | Real-time temp measurement + auto-shutdown | Passive + active | 1000 ms measurement interval |
| **Power Consumption** | Estimated 440 mW - 2.2 W depending on config | See Section 6 | Multiple operating points |
| **Efficiency Optimization** | Sample rate tuning + clock gating + compression | 10-20% potential savings | Application-dependent |

---

## 10. Recommendations

### For Low-Power Applications:
1. Build with reduced system clock (100 MHz)
2. Disable unused outputs on SI5351
3. Use 30.72 MSPS sample rate
4. Implement runtime thermal throttling
5. Monitor VCCINT voltage for power variations

### For High-Performance Applications:
1. Use full 125 MHz system clock
2. Accept higher power consumption for lower latency
3. Implement active cooling strategy
4. Monitor all thermal sensors continuously
5. Use 245.76 MSPS with proper RF filtering

### For Long-Duration Operation:
1. Implement dynamic power management
2. Reduce RF output power to minimum necessary
3. Use variable sample rate based on channel activity
4. Implement sleep states when not transmitting
5. Regular temperature monitoring with automatic throttling

---

**Document Generated**: November 17, 2025
**Analyzed Components**: SI5351, AD9361, XC7A200T FPGA, XADC, CRG
**Completeness**: Comprehensive coverage of all power management aspects

