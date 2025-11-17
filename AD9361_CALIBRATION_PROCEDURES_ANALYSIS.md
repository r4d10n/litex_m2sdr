# AD9361 RF Calibration and Tuning Procedures Analysis
## LiteX-M2SDR Implementation

**Analysis Date:** November 17, 2025
**Source:** `/home/user/litex_m2sdr/`

---

## EXECUTIVE SUMMARY

The AD9361 RF transceiver implements a comprehensive multi-stage calibration architecture covering DC offset correction, IQ imbalance compensation, filter tuning, gain calibration, and frequency accuracy. The implementation distinguishes between **factory/initial calibrations** (performed during device initialization) and **runtime tracking calibrations** (continuous operation).

---

## 1. AD9361 RF CALIBRATION ALGORITHMS OVERVIEW

### 1.1 Calibration Architecture

The AD9361 calibration system uses a hierarchical approach with controlled state machine transitions:

```
┌─────────────────────────────────────────────────┐
│         Calibration Control Hierarchy            │
├─────────────────────────────────────────────────┤
│                                                 │
│  Force ENSM_STATE_ALERT                         │
│         ↓                                       │
│  Disable Tracking Calibrations                  │
│         ↓                                       │
│  Execute Target Calibration                     │
│         ↓                                       │
│  Re-enable Tracking Calibrations                │
│         ↓                                       │
│  Restore Previous State                         │
│                                                 │
└─────────────────────────────────────────────────┘
```

### 1.2 Supported Calibration Types

**Register:** `REG_CALIBRATION_CTRL (0x016)`

| Calibration | Bit | Mask | Purpose |
|-------------|-----|------|---------|
| RX_BB_TUNE_CAL | 7 | 0x80 | RX Baseband Filter Calibration |
| TX_BB_TUNE_CAL | 6 | 0x40 | TX Baseband Filter Calibration |
| RX_QUAD_CAL | 5 | 0x20 | RX IQ Quadrature Calibration |
| TX_QUAD_CAL | 4 | 0x10 | TX IQ Quadrature Calibration |
| RX_GAIN_STEP_CAL | 3 | 0x08 | RX Gain Step Calibration (RSSI) |
| TXMON_CAL | 2 | 0x04 | TX Monitor Calibration |
| RFDC_CAL | 1 | 0x02 | RF DC Offset Calibration |
| BBDC_CAL | 0 | 0x01 | Baseband DC Offset Calibration |

---

## 2. DC OFFSET CORRECTION

### 2.1 Baseband DC Offset Calibration (BBDC_CAL)

**Function:** `ad9361_bb_dc_offset_calib()`
**Location:** `ad9361.c:2941`

Removes DC offset in the baseband analog path after mixing.

**Calibration Parameters:**
```c
ad9361_spi_write(spi, REG_BB_DC_OFFSET_COUNT, 0x3F);
ad9361_spi_write(spi, REG_BB_DC_OFFSET_SHIFT, BB_DC_M_SHIFT(0xF));
ad9361_spi_write(spi, REG_BB_DC_OFFSET_ATTEN, BB_DC_OFFSET_ATTEN(1));
```

- **Count:** 0x3F = 63 iterations
- **Shift:** 0xF = Maximum resolution
- **Attenuation:** 1 = Standard attenuation level

**Execution Flow:**
1. Configure count, shift, and attenuation registers
2. Trigger calibration via `ad9361_run_calibration(phy, BBDC_CAL)`
3. Poll `REG_CALIBRATION_CTRL[0]` until self-clears (timeout: 20ms)
4. Calibration automatically applies DC offset correction

**DC Offset Update Events Control:**
```
Register: REG_DC_OFFSET_CONFIG2 (0x18F)
Bit[1:0]: DC_OFFSET_UPDATE
Values:
  0 = Disabled
  1 = RX enabled
  2 = TX enabled
  3 = Both RX and TX enabled
```

### 2.2 RF DC Offset Calibration (RFDC_CAL)

**Function:** `ad9361_rf_dc_offset_calib()`
**Location:** `ad9361.c:2958`

Corrects DC offset at RF front-end (post-mixer, pre-ADC).

**Frequency-Dependent Configuration:**

**For RX Frequency ≤ 4 GHz (Low Band):**
```c
RF_DC_OFFSET_COUNT = phy->pdata->rf_dc_offset_count_low
RF_DC_OFFSET_CONFIG_1 = RF_DC_CALIBRATION_COUNT(4) | DAC_FS(2)
RF_DC_OFFSET_ATTEN = dc_offset_attenuation_low
```

**For RX Frequency > 4 GHz (High Band):**
```c
RF_DC_OFFSET_COUNT = phy->pdata->rf_dc_offset_count_high
RF_DC_OFFSET_CONFIG_1 = RF_DC_CALIBRATION_COUNT(4) | DAC_FS(3)
RF_DC_OFFSET_ATTEN = dc_offset_attenuation_high
```

**DC Offset Inversion Control:**
```
Register: REG_INVERT_BITS
- If RX1/RX2 phase inversion enabled: INVERT_RX1_RF_DC_CGOUT_WORD only
- Otherwise: Both RX1 and RX2 inversion bits set
```

**Timeout:** 20ms (may take longer due to DAC settling)

---

## 3. IQ IMBALANCE COMPENSATION

### 3.1 RX Tracking Calibration Configuration

**Function:** `ad9361_tracking_control()`
**Location:** `ad9361.c:3316`

Enables real-time IQ imbalance correction through tracking loops.

**Parameters:**
```c
int32_t ad9361_tracking_control(struct ad9361_rf_phy *phy, 
                                 bool bbdc_track,   // BBDC tracking enable
                                 bool rfdc_track,   // RFDC tracking enable
                                 bool rxquad_track) // RX IQ tracking enable
```

**Tracking Configuration Registers:**

| Register | Purpose | Values |
|----------|---------|--------|
| REG_CALIBRATION_CONFIG_2 | QEC Phase Correction | K_EXP_PHASE(0x15) |
| REG_CALIBRATION_CONFIG_3 | QEC Gain Correction | K_EXP_AMPLITUDE(0x15) |
| REG_DC_OFFSET_CONFIG2 | DC Tracking Enables | ENABLE_*_OFFSET_TRACKING |
| REG_RX_QUAD_GAIN2 | QEC Slow Mode | CORRECTION_WORD_DECIMATION_M |
| REG_CALIBRATION_CONFIG_1 | Tracking Mode | ENABLE_TRACKING_MODE_CH1/CH2 |

**RX IQ Tracking Modes:**
```
Single Channel (1R1T):
  - If RX1: ENABLE_TRACKING_MODE_CH1
  - If RX2: ENABLE_TRACKING_MODE_CH2

Dual Channel (2R2T):
  - ENABLE_TRACKING_MODE_CH1 | ENABLE_TRACKING_MODE_CH2
```

**QEC (Quadrature Error Correction) Settings:**
```
REG_CALIBRATION_CONFIG_1 Bits:
- ENABLE_PHASE_CORR (bit 5): Enable IQ phase correction
- ENABLE_GAIN_CORR (bit 4): Enable IQ gain correction
- FREE_RUN_MODE (bit 3): Continuous tracking
- ENABLE_CORR_WORD_DECIMATION (bit 2): Decimation of correction
- ENABLE_TRACKING_MODE_CH1/CH2 (bits 1:0): Channel selection
```

**Slow Mode Operation:**
```
When qec_tracking_slow_mode_en = true:
  CORRECTION_WORD_DECIMATION_M = 4 (slower convergence)
When qec_tracking_slow_mode_en = false:
  CORRECTION_WORD_DECIMATION_M = 0 (faster convergence)
```

### 3.2 TX Quadrature Calibration

**Function:** `ad9361_tx_quad_calib()` / `__ad9361_tx_quad_calib()`
**Location:** `ad9361.c:3061`

Calibrates TX IQ imbalance (phase and gain) using NCO (Numerically Controlled Oscillator).

**Parameters:**
```c
static int32_t __ad9361_tx_quad_calib(
    struct ad9361_rf_phy *phy,
    uint32_t phase,         // RX NCO phase offset
    uint32_t rxnco_word,    // RX NCO frequency word
    uint32_t decim,         // Decimation factor
    uint8_t *res)           // Calibration result pointer
```

**Calibration Setup:**
```c
// NCO Configuration
REG_QUAD_CAL_NCO_FREQ_PHASE_OFFSET = 
    RX_NCO_FREQ(rxnco_word) | RX_NCO_PHASE_OFFSET(phase)

// Calibration Control
REG_QUAD_CAL_CTRL = 
    SETTLE_MAIN_ENABLE | 
    DC_OFFSET_ENABLE | 
    QUAD_CAL_SOFT_RESET |  // Software reset (self-clearing)
    GAIN_ENABLE | 
    PHASE_ENABLE | 
    M_DECIM(decim)

// Second write (soft reset removed)
REG_QUAD_CAL_CTRL = 
    SETTLE_MAIN_ENABLE | 
    DC_OFFSET_ENABLE |
    GAIN_ENABLE | 
    PHASE_ENABLE | 
    M_DECIM(decim)
```

**Calibration Result:**
```
Register: REG_QUAD_CAL_STATUS_TX1 or TX2 (0x1BB/0x1BC)
Bits to check:
  TX1_LO_CONV (bit ?) = 1: LO leakage calibration converged
  TX1_SSB_CONV (bit ?) = 1: SSB (Single Sideband) calibration converged
```

---

## 4. FREQUENCY ACCURACY AND TCXO TUNING

### 4.1 DCXO (Digitally Controlled Crystal Oscillator) Tuning

**Function:** `ad9361_set_dcxo_tune()`
**Location:** `ad9361.c:3523`

Controls the on-chip DCXO for frequency accuracy adjustment.

**Parameters:**
```c
int32_t ad9361_set_dcxo_tune(struct ad9361_rf_phy *phy,
                              uint32_t coarse,   // Coarse tuning (6-bit)
                              uint32_t fine)     // Fine tuning (13-bit)
```

**Tuning Registers:**

| Register | Bits | Purpose | Range |
|----------|------|---------|-------|
| REG_DCXO_COARSE_TUNE (0x292) | [5:0] | Coarse frequency trim | 0-63 |
| REG_DCXO_FINE_TUNE_LOW (0x293) | [7:3] | Fine tuning LSBs | 0-31 |
| REG_DCXO_FINE_TUNE_HIGH (0x294) | [7:0] | Fine tuning MSBs | 0-255 |

**Frequency Tuning Resolution:**
```
Total Fine Bits: 13-bit (FINE_TUNE_HIGH[7:0] + FINE_TUNE_LOW[7:3])
Total Tuning Range: 
  Coarse: ±X ppm (frequency dependent)
  Fine: ±Y ppb (frequency dependent)
```

**Configuration Registers:**
```
REG_DCXO_CONFIG (0x295):
  DCXO_RTAIL[2:0] (bits [6:4]): Tail current calibration
  DCXO_RD[1:0] (bits [3:2]): Damping resistor
  DCXO_POWER_DOWN (bit [1]): Power control

REG_DCXO_TEMPCO_ADDR (0x298):
  DCXO_TEMPCO_EN (bit [7]): Temperature compensation enable
  DCXO_TEMPCO_CLK (bit [6]): Temperature compensation clock
  DCXO_TEMPERATURE_COEF_ADDRESS (bits [5:0]): Coefficient address
```

### 4.2 Configuration Parameters

**From AD9361_InitParam:**
```c
uint32_t dcxo_coarse_and_fine_tune[2];  // [0]=coarse, [1]=fine
uint8_t xo_disable_use_ext_refclk_enable; // Use external reference
uint32_t trx_synthesizer_target_fref_overwrite_hz; // Target reference freq
```

---

## 5. GAIN CALIBRATION

### 5.1 RX Gain Step Calibration (RSSI Gain Calibration)

**Function:** `ad9361_rssi_gain_step_calib()`
**Location:** `ad9361.c:7372`

Calibrates the Received Signal Strength Indicator (RSSI) gain tables for accurate power measurements.

**Procedure:**

1. **Frequency-Based LO Index Selection:**
   ```
   < 1.3 GHz  → lo_index = 0
   1.3-3.3 GHz → lo_index = 1
   3.3-4.1 GHz → lo_index = 2
   > 4.1 GHz  → lo_index = 3
   ```

2. **Force ALERT State:**
   ```c
   ad9361_ensm_force_state(phy, ENSM_STATE_ALERT);
   ```

3. **Configure Calibration Parameters:**
   ```c
   REG_MAX_MIXER_CALIBRATION_GAIN_INDEX = 0x0F (max 15)
   REG_MEASURE_DURATION = GAIN_CAL_MEAS_DURATION(0x0E)
   REG_SETTLE_TIME = SETTLE_TIME(0x3F)
   REG_RSSI_CONFIG = RSSI_MODE_SELECT(0x3) | DEFAULT_RSSI_MEAS_MODE
   REG_MEASURE_DURATION_01 = MEASUREMENT_DURATION_0(0x0E)
   REG_LNA_GAIN = gain_step_calib_reg_val[lo_index][0]
   ```

4. **Program LNA Gain Step Table:**
   ```c
   for(i = 0; i < 4; i++) {
       // Write LNA gain differences to internal table
       ad9361_spi_write(REG_WORD_ADDRESS, i);
       ad9361_spi_write(REG_GAIN_DIFF_WORDERROR_WRITE,
                       gain_step_calib_reg_val[lo_index][i+1]);
       // Trigger table write
       ad9361_spi_write(REG_CONFIG, ... | WRITE_LNA_GAIN_DIFF | ...);
   }
   ```

5. **Execute Calibration:**
   ```c
   ad9361_run_calibration(phy, RX_GAIN_STEP_CAL);
   ```

6. **Read Calibration Results:**
   ```c
   // Read LNA error terms (4 entries)
   ad9361_spi_write(REG_CONFIG, CALIB_TABLE_SELECT(0x1) | READ_SELECT);
   for(i = 0; i < 4; i++) {
       lna_error[i] = ad9361_spi_read(REG_GAIN_ERROR_READ);
   }
   
   // Read Mixer error terms (15 entries)
   ad9361_spi_write(REG_CONFIG, CALIB_TABLE_SELECT(0x1));
   for(i = 0; i < 15; i++) {
       mixer_error[i] = ad9361_spi_read(REG_GAIN_ERROR_READ);
   }
   ```

7. **Write Calibration Results to Device:**
   ```c
   // Write LNA error table
   for(i = 0; i < 4; i++) {
       ad9361_spi_write(REG_WORD_ADDRESS, i);
       ad9361_spi_write(REG_GAIN_DIFF_WORDERROR_WRITE, lna_error[i]);
       ad9361_spi_write(REG_CONFIG, ... | WRITE_LNA_ERROR_TABLE | ...);
   }
   
   // Write Mixer error table
   for(i = 0; i < 15; i++) {
       ad9361_spi_write(REG_WORD_ADDRESS, i);
       ad9361_spi_write(REG_GAIN_DIFF_WORDERROR_WRITE, mixer_error[i]);
       ad9361_spi_write(REG_CONFIG, ... | WRITE_MIXER_ERROR_TABLE | ...);
   }
   ```

8. **Restore Previous State:**
   ```c
   ad9361_ensm_restore_prev_state(phy);
   ```

**Requirements:**
- Single tone within channel bandwidth
- Tone amplitude adjusted for few dB below full-scale (no overloading)
- Calibration performed in ALERT state

---

## 6. FILTER TUNING

### 6.1 RX Baseband Filter Calibration

**Function:** `ad9361_rx_bb_analog_filter_calib()`
**Location:** `ad9361.c:2717`

Calibrates RX analog baseband filter cutoff frequency.

**Bandwidth Clamping:**
```c
rx_bb_bw = clamp(rx_bb_bw, 200 kHz, 28 MHz);
```

**Filter Tuning Calculation:**
```c
// 1.4 * BBBW * 2PI / ln(2)
target = 126906UL * (rx_bb_bw / 10000UL);
phy->rxbbf_div = min_t(uint32_t, 511UL, DIV_ROUND_UP(bbpll_freq, target));
```

**Configuration:**
```c
REG_RX_BBF_TUNE_DIVIDE = phy->rxbbf_div
REG_RX_BBF_TUNE_CONFIG[0] = phy->rxbbf_div >> 8
REG_RX_BBBW_MHZ = rx_bb_bw / 1000000UL
REG_RX_BBBW_KHZ = DIV_ROUND_CLOSEST((rx_bb_bw % 1000000UL) * 128, 1000000UL)

// Mixer configuration
REG_RX_MIX_LO_CM = RX_MIX_LO_CM(0x3F)
REG_RX_MIX_GM_CONFIG = RX_MIX_GM_PLOAD(3)

// Enable tuning circuit
REG_RX1_TUNE_CTRL = RX1_TUNE_RESAMPLE
REG_RX2_TUNE_CTRL = RX2_TUNE_RESAMPLE
```

**Calibration Execution:**
```c
ret = ad9361_run_calibration(phy, RX_BB_TUNE_CAL);

// Disable tuning circuit after calibration
REG_RX1_TUNE_CTRL = RX1_TUNE_RESAMPLE | RX1_PD_TUNE
REG_RX2_TUNE_CTRL = RX2_TUNE_RESAMPLE | RX2_PD_TUNE
```

### 6.2 TX Baseband Filter Calibration

**Function:** `ad9361_tx_bb_analog_filter_calib()`
**Location:** `ad9361.c:2774`

Calibrates TX analog baseband filter cutoff frequency.

**Bandwidth Clamping:**
```c
tx_bb_bw = clamp(tx_bb_bw, 625 kHz, 20 MHz);
```

**Filter Tuning Calculation:**
```c
// 1.6 * BBBW * 2PI / ln(2)
target = 145036 * (tx_bb_bw / 10000UL);
txbbf_div = min_t(uint32_t, 511UL, DIV_ROUND_UP(bbpll_freq, target));
```

**Configuration:**
```c
REG_TX_BBF_TUNE_DIVIDER = txbbf_div
REG_TX_BBF_TUNE_MODE[7:0] = txbbf_div >> 8
REG_TX_TUNE_CTRL = TUNER_RESAMPLE | TUNE_CTRL(1)
```

**Calibration Execution:**
```c
ret = ad9361_run_calibration(phy, TX_BB_TUNE_CAL);

// Post-calibration settings
REG_TX_TUNE_CTRL = TUNER_RESAMPLE
```

### 6.3 RX TIA (Transimpedance Amplifier) Calibration

**Function:** `ad9361_rx_tia_calib()`
**Location:** `ad9361.c:2659`

Tunes RX TIA capacitance values based on bandwidth.

**Bandwidth Clamping:**
```c
bb_bw_Hz = clamp(bb_bw_Hz, 200 kHz, 20 MHz);
```

**TIA Capacitance Calculation:**
```c
Cbbf = (reg1EB * 160) + (reg1EC * 10) + 140; // in fF
R2346 = 18300 * RX_BBF_R2346(reg1E6);
CTIA_fF = Cbbf * R2346 * 560ULL / 3500000UL;
```

**Bandwidth-Dependent Configuration:**
```
bb_bw_Hz ≤ 3 MHz   → reg1DB = 0xE0
3 MHz < bb_bw_Hz ≤ 10 MHz → reg1DB = 0x60
bb_bw_Hz > 10 MHz  → reg1DB = 0x20
```

**Capacitance-Based Calibration:**
```
If CTIA_fF > 2920:
    reg1DC = 0x40, reg1DE = 0x40
    reg1DD = min(127, (CTIA_fF - 400) / 320)
    reg1DF = reg1DD
Else:
    temp = ((CTIA_fF - 400) / 40) + 0x40
    reg1DC = temp, reg1DE = temp
    reg1DD = 0, reg1DF = 0
```

**Register Writes:**
```c
REG_RX_TIA_CONFIG = reg1DB
REG_TIA1_C_LSB = reg1DC
REG_TIA1_C_MSB = reg1DD
REG_TIA2_C_LSB = reg1DE
REG_TIA2_C_MSB = reg1DF
```

### 6.4 TX Secondary Filter Calibration

**Function:** `ad9361_tx_bb_second_filter_calib()`
**Location:** `ad9361.c:2810`

Tunes TX secondary (output) filter for stability and bandwidth.

---

## 7. FACTORY vs RUNTIME CALIBRATION

### 7.1 Factory/Initial Calibration (During Initialization)

**Executed During:** Device initialization via `ad9361_init()`

**Sequence:**
1. **Force ALERT State** → Disable RF activity
2. **DC Offset Calibrations:**
   - BBDC_CAL (Baseband DC)
   - RFDC_CAL (RF DC)
3. **Filter Tuning Calibrations:**
   - RX_BB_TUNE_CAL (RX baseband filter)
   - TX_BB_TUNE_CAL (TX baseband filter)
   - RX TIA tuning (analog algorithm)
   - TX secondary filter (analog algorithm)
4. **TX Quadrature Calibration:**
   - TX_QUAD_CAL with default parameters
5. **Charge Pump Calibration** (if enabled)
6. **Enable Tracking Loops:**
   - RX DC offset tracking
   - RX IQ (quadrature) tracking

### 7.2 Runtime Tracking Calibrations

**Enabled After Initialization:**

These operate continuously during RX/TX operation.

**DC Offset Tracking:**
```
REG_DC_OFFSET_CONFIG2[1:0] = DC_OFFSET_UPDATE
- Tracks DC offset variations due to temperature/aging
- Updates applied adaptively during operation
- Separate thresholds for low/high frequency ranges
```

**RX IQ Tracking (QEC - Quadrature Error Correction):**
```
REG_CALIBRATION_CONFIG_1 bits [5:4]:
- ENABLE_PHASE_CORR: Corrects phase imbalance
- ENABLE_GAIN_CORR: Corrects amplitude imbalance
- FREE_RUN_MODE: Continuous monitoring
- ENABLE_CORR_WORD_DECIMATION: Controls update rate
```

**Convergence Control:**
```
REG_CALIBRATION_CONFIG_2: K_EXP_PHASE(0x15)
  → Convergence speed for phase correction
  
REG_CALIBRATION_CONFIG_3: K_EXP_AMPLITUDE(0x15)
  → Convergence speed for amplitude correction
  
REG_RX_QUAD_GAIN2: CORRECTION_WORD_DECIMATION_M
  → 0: Fast convergence
  → 4: Slow convergence (qec_tracking_slow_mode_en)
```

### 7.3 On-Demand Calibrations

**Frequency Change:**
When RX/TX frequency changes:
```c
ad9361_update_rf_bandwidth(phy, rf_rx_bw, rf_tx_bw)
{
    // 1. Disable tracking
    ad9361_tracking_control(phy, false, false, false);
    
    // 2. Force ALERT state
    ad9361_ensm_force_state(phy, ENSM_STATE_ALERT);
    
    // 3. Re-tune filters based on new bandwidth
    __ad9361_update_rf_bandwidth(phy, rf_rx_bw, rf_tx_bw)
    
    // 4. Re-calibrate TX quadrature
    ad9361_tx_quad_calib(phy, rf_rx_bw/2, rf_tx_bw/2, -1);
    
    // 5. Re-enable tracking
    ad9361_tracking_control(phy, bbdc_en, rfdc_en, quad_en);
    
    // 6. Restore previous state
    ad9361_ensm_restore_prev_state(phy);
}
```

**Bandwidth Change:**
```c
// RX bandwidth change triggers:
ad9361_rx_bb_analog_filter_calib()
ad9361_rx_tia_calib()

// TX bandwidth change triggers:
ad9361_tx_bb_analog_filter_calib()
ad9361_tx_bb_second_filter_calib()
```

### 7.4 Calibration Timing

**Timeout Values:**
```c
// General calibrations
timeout = 20000 iterations
udelay(120) per iteration
Total: ~2.4 seconds

// RF DC Offset calibration
timeout = 20000 iterations
udelay(1200) per iteration
Total: ~24 seconds (longer DAC settling)
```

---

## 8. CALIBRATION STATUS AND ERROR HANDLING

### 8.1 Calibration Completion Detection

**Function:** `ad9361_check_cal_done()`

```c
static int32_t ad9361_check_cal_done(struct ad9361_rf_phy *phy, 
                                      uint32_t reg,
                                      uint32_t mask, 
                                      uint32_t done_state)
{
    uint32_t timeout = 20000;
    uint32_t state;
    
    do {
        state = ad9361_spi_readf(phy->spi, reg, mask);
        if (state == done_state)
            return 0;  // Success
        
        if (reg == REG_CALIBRATION_CTRL)
            udelay(1200);  // RF DC timeout
        else
            udelay(120);   // Standard timeout
    } while (timeout--);
    
    return -ETIMEDOUT;  // Calibration timeout
}
```

**Timeout Behavior:**
- Polls calibration control register
- Waits for status bit to clear (done state = 0)
- Returns error on timeout
- Logs timeout with register and mask info

### 8.2 Error Recovery

**On Calibration Failure:**
1. Device state reverts to ALERT
2. Tracking loops remain disabled
3. Error logged via `dev_err()`
4. Function returns negative error code
5. Caller must handle error and retry

---

## 9. TEMPERATURE AND AGING COMPENSATION

### 9.1 Temperature-Dependent Calibration

**Frequency-Based Parameters:**
```c
if (rx_freq <= 4000000000ULL) {  // ≤ 4 GHz
    rf_dc_offset_count = rf_dc_offset_count_low
    dc_offset_attenuation = dc_offset_attenuation_low
} else {  // > 4 GHz
    rf_dc_offset_count = rf_dc_offset_count_high
    dc_offset_attenuation = dc_offset_attenuation_high
}
```

**Temperature Compensation Registers:**
```
REG_DCXO_TEMPCO_ADDR (0x298):
  DCXO_TEMPCO_EN: Temperature compensation enabled
  DCXO_TEMPCO_CLK: Temperature compensation clock
  DCXO_TEMPERATURE_COEF_ADDRESS: Coefficient table address
```

**Tracking Updates:**
```c
// Enabled during initialization
ad9361_tracking_control(phy, 
                        true,  // BBDC tracking (temperature dependent)
                        true,  // RFDC tracking (temperature dependent)
                        true); // RX IQ tracking
```

---

## 10. CALIBRATION PROCEDURES FLOWCHART

```
┌─────────────────────────────────────────────────┐
│      AD9361 Initialization Calibration Flow      │
└─────────────────────────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ 1. Force ENSM_STATE_ALERT   │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ 2. Disable Tracking Loops    │
        └─────────────────────────────┘
                      ↓
        ┌──────────────┬──────────────┐
        ↓              ↓              ↓
    ┌───────┐      ┌───────┐      ┌──────────┐
    │BBDC   │      │RFDC   │      │BB Filter │
    │Calib  │      │Calib  │      │Tuning    │
    └───────┘      └───────┘      └──────────┘
        ↓              ↓              ↓
        └──────────────┴──────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ 3. TIA Capacitor Tuning     │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ 4. TX Secondary Filter      │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ 5. TX Quadrature Calib      │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ 6. Enable Tracking Loops    │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ 7. Restore Previous State   │
        └─────────────────────────────┘
                      ↓
                   READY
```

---

## 11. IMPLEMENTATION SUMMARY TABLE

| Calibration Type | Function | Register | Timeout | Purpose |
|------------------|----------|----------|---------|---------|
| BBDC | ad9361_bb_dc_offset_calib() | 0x016[0] | 2.4s | Remove baseband DC offset |
| RFDC | ad9361_rf_dc_offset_calib() | 0x016[1] | 24s | Remove RF DC offset (freq-dependent) |
| RX_BB_TUNE | ad9361_rx_bb_analog_filter_calib() | 0x016[7] | 2.4s | Tune RX filter cutoff |
| TX_BB_TUNE | ad9361_tx_bb_analog_filter_calib() | 0x016[6] | 2.4s | Tune TX filter cutoff |
| RX_TIA | ad9361_rx_tia_calib() | (N/A) | N/A | Tune RX TIA capacitance (analog) |
| TX_SEC | ad9361_tx_bb_second_filter_calib() | 0x016[?] | 2.4s | Tune TX secondary filter |
| TX_QUAD | ad9361_tx_quad_calib() | 0x016[4] | 2.4s | Correct TX IQ imbalance |
| RX_QUAD_TRACK | ad9361_tracking_control() | 0x018A | Continuous | Track RX IQ imbalance |
| DCXO | ad9361_set_dcxo_tune() | 0x292-294 | Immediate | Adjust frequency accuracy |
| RSSI_GAIN | ad9361_rssi_gain_step_calib() | 0x016[3] | 2.4s | Calibrate gain tables |

---

## 12. KEY CONFIGURATION PARAMETERS

**From AD9361_InitParam:**

```c
// DC Offset Control
dc_offset_tracking_update_event_mask
dc_offset_attenuation_high_range
dc_offset_attenuation_low_range
dc_offset_count_high_range
dc_offset_count_low_range

// QEC (IQ) Tracking
qec_tracking_slow_mode_enable

// Synthesizer
trx_synthesizer_target_fref_overwrite_hz

// Reference Clock
dcxo_coarse_and_fine_tune[2]
xo_disable_use_ext_refclk_enable
```

---

## CONCLUSION

The AD9361 implements a sophisticated multi-level calibration architecture:

1. **Factory Calibration** (initialization) corrects systematic errors
2. **Runtime Tracking** continuously compensates for temperature/aging
3. **On-Demand Calibration** triggered by frequency/bandwidth changes
4. **Hierarchical Control** ensures clean state transitions and calibration sequencing
5. **Frequency-Dependent** parameters optimize for different operating bands

This approach provides excellent RF performance across the entire operational range while maintaining flexibility for real-time adaptations.

