# LiteX-M2SDR: Comprehensive RF Signal Chain Analysis

**Document Date:** November 17, 2025
**Project:** LiteX-M2SDR (Xilinx 7-series FPGA-based Software Defined Radio)
**Primary RF IC:** AD9361 Dual-Channel Transceiver
**Local Oscillator:** SI5351 Programmable Clock Generator

---

## EXECUTIVE SUMMARY

The LiteX-M2SDR implements a complete RF signal chain with:
- **Frequency Range:** 47 MHz - 6 GHz (TX), 70 MHz - 6 GHz (RX)
- **Sample Rate:** 30.72 MSPS (configurable up to 61.44 MSPS)
- **Data Format:** 12-bit I/Q samples (convertible to 8-bit)
- **Full-Duplex Mode:** Simultaneous TX/RX with independent frequency synthesis
- **Gain Range:** TX -89 to 0 dB, RX 0 to 76 dB
- **Default Bandwidth:** 56 MHz (configurable)
- **Dual-Channel:** 1R1T or 2R2T capable

---

## 1. RX SIGNAL PATH ARCHITECTURE (Antenna to Digital Samples)

### 1.1 RX High-Level Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                        RX Signal Path                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  RF Input (RX1/RX2)                                            │
│     │                                                          │
│     └─► [AD9361 RF Frontend]                                   │
│          ├─ LNA (Low Noise Amplifier)                          │
│          ├─ Mixer (Heterodyne Down-Conversion)                │
│          ├─ VGA (Variable Gain Amplifier)                      │
│          └─ Low-Pass Filter                                    │
│     │                                                          │
│     └─► [AD9361 Baseband DSP]                                  │
│          ├─ LPF (Low Pass Filter - Analog)                     │
│          ├─ Baseband VGA (Manual/AGC Control)                  │
│          ├─ ADC (12-bit @ 245.76 MSPS)                         │
│          ├─ Decimation Filters (HB1, HB2, HB3)                │
│          └─ Output Rate Selection (30.72 MSPS default)         │
│     │                                                          │
│     └─► [FPGA PHY - LVDS Interface]                            │
│          ├─ RX_CLK (DATA_CLK from AD9361)                      │
│          ├─ RX_FRAME (Sample/Channel frame indicator)          │
│          └─ RX_D[5:0] (6-bit LVDS, DDR serialized)             │
│     │                                                          │
│     └─► [FPGA DSP Modules]                                     │
│          ├─ DDR Deserializer (6 bits × 2 edges = 12 bits)      │
│          ├─ I/Q Assembler (I_MSB, Q_MSB, I_LSB, Q_LSB)         │
│          ├─ Data Packer (4 × 16-bit IQ pairs → 64-bit)        │
│          └─ Clock Domain Crossing (rfic_clk → sys_clk)        │
│     │                                                          │
│     └─► [System Interface]                                     │
│          ├─ 64-bit DMA Stream                                  │
│          ├─ Bit Mode Converter (12-bit or 8-bit)               │
│          └─ To Host PCIe/Network                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 AD9361 RX Frontend Details

**LNA and Mixer:**
- Integrated low-noise amplifier with automatic/manual gain control
- Active mixer with carrier suppression
- Local oscillator injection at RF frequency

**VGA (Variable Gain Amplifier):**
- Gain control: 0 to 76 dB range
- Split gain table mode disabled (unified gain control)
- Manual Gain Control (MGC) mode: 2 dB/step (configurable 1-8 dB)
- Automatic Gain Control (AGC) modes:
  * Fast Attack mode (FAGC): 1 μs response time
  * Slow Attack mode: for weak signal detection
  * Hybrid mode: combination of fast and slow

**ADC Specifications:**
- Resolution: 12-bit
- Sampling rate: 245.76 MSPS (internal PLL rate: 983.04 MHz)
- Dynamic range: ~71 dB
- SNR: ~70 dB nominal
- SFDR: ~85 dB

### 1.3 RX Filtering Chain

**Analog Baseband Filters:**
```
┌─────────────────────────────────────────┐
│    Post-Mixer LPF                       │
│    (Programmable Bandwidth)             │
│    • Cutoff: 28 MHz nominal             │
│    • Roll-off: ~40 dB/decade            │
│    • Topology: Sallen-Key RC            │
└─────────────────────────────────────────┘
         │
         ├─► [Configurable Bandwidth Selection]
         │   └─ Range: 200 kHz - 56 MHz
         │
         └─► LPF Gain stages
             ├─ Input: -12 to 0 dB
             └─ Output impedance: 50 Ω
```

**Decimation Filter Chain:**
```
ADC Output (245.76 MSPS)
    │
    ├─► HB1 (Half-Band Filter 1)
    │   ├─ 2:1 Decimation
    │   ├─ Output: 122.88 MSPS
    │   └─ Stopband: > 60 dB
    │
    ├─► HB2 (Half-Band Filter 2)
    │   ├─ 2:1 Decimation
    │   ├─ Output: 61.44 MSPS
    │   └─ Stopband: > 60 dB
    │
    ├─► HB3 (Half-Band Filter 3)
    │   ├─ 2:1 Decimation
    │   ├─ Output: 30.72 MSPS (default)
    │   └─ Stopband: > 60 dB
    │
    └─► Optional FIR Filter
        ├─ 64-tap or 128-tap
        ├─ Programmable coefficients
        ├─ Decimate by 1, 2, or 4
        └─ Gain: -12, -6, 0, or 6 dB
```

**FIR Filter Specifications:**
- **Default Configuration:** 64-tap, decimate-by-1
- **Filter Type:** Lowpass with pass-band ripple < 0.125 dB
- **Stopband Attenuation:** > 85 dB
- **Pass-band Frequency:** 12.9 MHz (42% of 30.72 MSPS)
- **Stop-band Frequency:** 15.36 MHz (50% of 30.72 MSPS)
- **Alternative:** 128-tap, decimate-by-2 for 15.36 MSPS output

### 1.4 RX Timing and Clock Delays

```c
Configuration Parameters:
RX_CLK_DELAY = 2 taps       // Clock alignment delay
RX_DAT_DELAY = 3 taps       // Data alignment delay
LVDS_BIAS    = 150 mV       // LVDS input bias voltage
LVDS_TERM    = 100 Ω        // On-chip termination enabled
```

**Timing Calibration:**
- Clock-to-data skew correction via register 0x271-0x272
- Phase alignment handled by AD9361 internal circuit
- No FPGA-based phase alignment required (handled in silicon)

### 1.5 FPGA RX PHY Interface (LVDS/DDR)

**LVDS Pin Configuration:**
- 6 differential pairs for RX_D[5:0]
- Differential signaling (LVDS pairs)
- DDR sampling (data captured on both clock edges)
- SDR frame signal (RX_FRAME)

**Data Format (12-bit I/Q per sample):**
```
Interleaved Format (1R1T mode):
Clock Edge 0: I_MSB[5:0]  (bits 11:6 of I)
Clock Edge 1: Q_MSB[5:0]  (bits 11:6 of Q)
Clock Edge 2: I_LSB[5:0]  (bits 5:0 of I)
Clock Edge 3: Q_LSB[5:0]  (bits 5:0 of Q)

2R2T Mode (Dual Receive):
Clock Edge 0: I1_MSB[5:0]
Clock Edge 1: Q1_MSB[5:0]
Clock Edge 2: I1_LSB[5:0]
Clock Edge 3: Q1_LSB[5:0]
Clock Edge 4: I2_MSB[5:0]
Clock Edge 5: Q2_MSB[5:0]
Clock Edge 6: I2_LSB[5:0]
Clock Edge 7: Q2_LSB[5:0]
```

**FPGA RX Processing:**
1. IBUFDS (Input Diff Buffer) - converts LVDS to LVCMOS
2. IDDR (Input DDR Register) - captures both clock edges
3. Sample Assembly - reconstructs 12-bit values
4. Sign Extension - maintains signed 2's complement
5. GPIO Packing - groups 4 × 12-bit samples into 64-bit word

### 1.6 RX Clock Recovery

```
┌──────────────────────────────────────┐
│   AD9361 RX_CLK (DATA_CLK)           │
│   Frequency: 122.88 MHz (@ 30.72 Ms) │
│   Provides: 4:1 oversampling         │
└──────────────────────────────────────┘
         │
         └─► IBUFDS (Differential Buffer)
             │
             └─► BUFG (Global Clock Buffer)
                 │
                 └─► rfic_clk (FPGA Clock Domain)
                     ├─ Drives PHY logic
                     ├─ Drives TX/RX CDC modules
                     └─ Feeds AsyncResetSynchronizer
```

**Clock characteristics:**
- No external oscillator required
- Frequency locked to AD9361 data rate
- Jitter: < 2.5 ps RMS (AD9361 typical)
- Multiplexed with FB_CLK for TX feedback

---

## 2. TX SIGNAL PATH ARCHITECTURE (Digital Samples to Antenna)

### 2.1 TX High-Level Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                        TX Signal Path                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Host/DMA Interface                                            │
│  (64-bit @ sys_clk)                                            │
│     │                                                          │
│     └─► [FPGA TX Path]                                         │
│          ├─ 64-bit DMA Stream                                  │
│          ├─ Bit Mode Converter (12-bit or 8-bit)               │
│          ├─ Clock Domain Crossing (sys_clk → rfic_clk)        │
│          ├─ GPIO Unpacker (64-bit → 4 × 12-bit IQ)           │
│          └─ Data Sign-Extension & Assembly                    │
│     │                                                          │
│     └─► [FPGA PHY - LVDS Interface]                            │
│          ├─ TX_CLK (Feedback clock to AD9361)                  │
│          ├─ TX_FRAME (Sample/Channel frame indicator)          │
│          ├─ TX_D[5:0] (6-bit LVDS, DDR serialized)             │
│          └─ Timing: TX samples every 4 rfic_clk cycles         │
│     │                                                          │
│     └─► [AD9361 PHY]                                           │
│          ├─ Parallel LVDS Deserializer                         │
│          ├─ I/Q Reassembly                                     │
│          └─ Data validation with frame signals                 │
│     │                                                          │
│     └─► [AD9361 TX DSP]                                        │
│          ├─ Interpolation Filters (HB1, HB2, HB3)              │
│          ├─ DAC Rate Adjustment (30.72 → 245.76 MSPS)          │
│          ├─ Optional FIR Filter (64 or 128 taps)               │
│          ├─ Baseband VGA (Manual Gain)                         │
│          └─ DAC (12-bit @ 245.76 MSPS)                         │
│     │                                                          │
│     └─► [AD9361 TX Frontend]                                   │
│          ├─ Baseband VGA Output                                │
│          ├─ Mixer (Heterodyne Up-Conversion)                   │
│          ├─ TX LPF (Low-Pass Filter)                           │
│          ├─ Power Amplifier Driver                             │
│          └─ RF Output (TX1/TX2)                                │
│     │                                                          │
│     └─► [TX RF Output]                                         │
│          ├─ Level: -89 to 0 dB (configurable attenuation)      │
│          ├─ Frequency: 47 MHz - 6 GHz                          │
│          └─ Impedance: 50 Ω                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 AD9361 TX Frontend Details

**DAC Specifications:**
- Resolution: 12-bit
- Sampling rate: 245.76 MSPS (internal PLL)
- Full-scale output: 0.5 V to 2.0 V (adjustable)
- Spurious: < -60 dBc (typical)

**Mixer and Power Stage:**
- Active mixer with IF-to-RF conversion
- Programmable TX attenuation: 0 to 89.75 dB
- Power Amplifier driver stage
- Class AB output configuration

**TX Output Characteristics:**
```
Output Power Levels:
├─ Input: -89 dB (minimum, ~1 mV)
├─ Default: -20 dB (moderate level)
├─ Maximum: 0 dB (full scale)
└─ Step Size: 0.25 dB typical

Phase Noise (at 2.4 GHz):
├─ 1 kHz offset: -100 dBc/Hz (typical)
├─ 10 kHz offset: -115 dBc/Hz
└─ 100 kHz offset: -130 dBc/Hz
```

### 2.3 TX Filtering Chain

**Interpolation Filter Chain:**
```
DAC Input (30.72 MSPS)
    │
    ├─► HB1 (Half-Band Filter 1)
    │   ├─ 2:1 Interpolation
    │   ├─ Output: 61.44 MSPS
    │   └─ Stopband: > 60 dB
    │
    ├─► HB2 (Half-Band Filter 2)
    │   ├─ 2:1 Interpolation
    │   ├─ Output: 122.88 MSPS
    │   └─ Stopband: > 60 dB
    │
    ├─► HB3 (Half-Band Filter 3)
    │   ├─ 2:1 Interpolation
    │   ├─ Output: 245.76 MSPS (DAC rate)
    │   └─ Stopband: > 60 dB
    │
    └─► Optional FIR Filter
        ├─ Programmable coefficients
        ├─ Interpolate by 1, 2, or 4
        ├─ Gain: -12, -6, 0, or 6 dB
        └─ Up to 128 taps
```

**TX LPF (Post-Mixer):**
```
Programmable Bandwidth:
├─ Minimum: 200 kHz
├─ Maximum: 56 MHz
├─ Center Frequency: Fixed (heterodyne offset)
└─ Topology: Sallen-Key or higher-order
```

### 2.4 FPGA TX PHY Interface (LVDS/DDR)

**TX Feedback Clock Generation:**
```
┌──────────────────────────────────┐
│   rfic_clk (from RX_CLK)         │
│   Frequency: 122.88 MHz          │
└──────────────────────────────────┘
         │
         └─► ODDR (Output DDR)
             ├─ D1 = 1 (rising edge)
             ├─ D2 = 0 (falling edge)
             └─ Q = TX_CLK (50% duty cycle)
             
         └─► OBUFDS (Output Diff Buffer)
             └─ TX_CLK_P/N to AD9361 FB_CLK
```

**TX Data Serialization (DDR):**
```
12-bit I/Q Sample per TX clock cycle:
    I[11:6] (MSB) on rising edge  → TX_D[5:0]
    Q[11:6] (MSB) on falling edge → TX_D[5:0]
    I[5:0]  (LSB) on rising edge  → TX_D[5:0]
    Q[5:0]  (LSB) on falling edge → TX_D[5:0]

One 12-bit I/Q pair requires 4 TX clock cycles
Output frequency: 30.72 MSPS (4:1 serialization)
```

**TX Sample Timing:**
```
TX readiness: Every 4 rfic_clk cycles (tx_count == 0)
             ├─ Default to 0 output when no valid data
             ├─ Prevents RF spurs from idle states
             └─ Configurable via Sink input stream
```

### 2.5 TX Timing and Clock Delays

```c
Configuration Parameters:
TX_CLK_DELAY = 0 taps       // Feedback clock alignment
TX_DAT_DELAY = 5 taps       // Data alignment delay
LVDS_BIAS    = 150 mV       // LVDS output bias
```

**Phase Alignment:**
- No external phase alignment needed
- AD9361 internal timing matches FPGA output via FB_CLK feedback
- TX and RX clocks derived from single recovered clock

---

## 3. GAIN CONTROL AND AUTOMATIC GAIN CONTROL (AGC)

### 3.1 RX Gain Architecture

**Gain Components (0 to 76 dB):**
```
┌────────────────────────────────────────────┐
│         RX Gain Distribution                │
├────────────────────────────────────────────┤
│                                            │
│ 1. LNA Gain          : 0 to 30 dB          │
│    ├─ Off state (bypass)                   │
│    ├─ Low gain mode: 8 dB                  │
│    ├─ Mid gain mode: 19 dB                 │
│    └─ High gain mode: 30 dB                │
│                                            │
│ 2. VGA Gain          : 0 to 46 dB          │
│    ├─ Mixer output stage (integrated)      │
│    └─ Baseband signal amplification        │
│                                            │
│ 3. Baseband LPF Gain : -6 dB (fixed)       │
│    └─ Input matching network               │
│                                            │
│ Total Range: 0 to 76 dB                    │
│                                            │
│ Digital Gain         : 0 to 31 dB (optional)
│    └─ Post-ADC digital multiply            │
│    └─ Disabled by default (preserves SNR)  │
│                                            │
└────────────────────────────────────────────┘
```

**Gain Control Modes:**

1. **Manual Gain Control (MGC):**
   ```
   Mode: gc_rx1_mode = 0 (disabled in default config)
   Gain Step: 2 dB (configurable 1-8 dB per step)
   Decrement Step: 2 dB per command
   Increment Step: 2 dB per command
   Maximum Gain Index: 76 dB
   ```

2. **Automatic Gain Control (AGC) - Default (Mode 2: Fast Attack):**
   ```
   Mode: gc_rx1_mode = 2, gc_rx2_mode = 2
   
   AGC States:
   ├─ GAIN_LOCK_SETUP: Initial state
   ├─ GAIN_LOCK_STATE: Steady-state tracking
   ├─ DIGITAL_SATURATION_HANG: ADC overload recovery
   ├─ ADC_OVERLOAD_HANG: Large overload condition
   ├─ LMT_OVERLOAD_HANG: Mixer overload condition
   └─ GAIN_LOCK_EXIT: Transition out of RX
   
   Attack Time: < 1 μs (fast attack mode)
   Release Time: ~10-100 μs
   Settling Time: ~1 ms to stable state
   ```

### 3.2 AGC Parameters (Default Configuration)

**ADC Overload Thresholds:**
```c
gc_adc_large_overload_thresh  = 58    // Large overload detection
gc_adc_small_overload_thresh  = 47    // Small overload detection
gc_adc_ovr_sample_size        = 4     // Number of samples to check

Large Overload Increment: 2 steps
Large Overload Counter:   10 samples
Small Overload Counter:   10 samples
```

**Limiter (LMT) Overload Thresholds:**
```c
gc_lmt_overload_high_thresh   = 800   // Upper threshold (dB × 1000 / 64)
gc_lmt_overload_low_thresh    = 704   // Lower threshold
Hysteresis: 96 (12 dB difference)

Large Overload Increment: 2 steps
Small Overload Counter:   10 samples
Large Overload Counter:   10 samples
```

**AGC Inner Thresholds (Signal Level Tracking):**
```c
agc_inner_thresh_high  = 10    // Upper AGC target level
agc_inner_thresh_low   = 12    // Lower AGC target level
Hysteresis: 2 levels

High Decrement: 1 step
Low Increment:  1 step
Control Method: Continuous tracking
```

**AGC Outer Thresholds (Stability):**
```c
agc_outer_thresh_high  = 5     // Maximum allowed AGC level
agc_outer_thresh_low   = 18    // Minimum allowed AGC level
High Decrement: 2 steps
Low Increment:  2 steps
Purpose: Prevent extreme gain oscillations
```

**AGC Update Timing:**
```c
agc_gain_update_interval_us = 1000 μs  // 1 ms update rate
digagc_dig_gain_step_size   = 4        // 4 dB per step
agc_attack_delay_margin_us  = 1        // Extra delay margin
```

### 3.3 Fast AGC (FAGC) Configuration

**Fast AGC Specific Settings:**
```c
fagc_dec_pow_measurement_duration = 64  // Power measurement window
fagc_state_wait_time_ns           = 260 // State machine timing

/* Low Power Mode */
fagc_allow_agc_gain_increase = 0       // Prevent gain increase in low-power
fagc_lp_thresh_increment_time = 5      // Low-power threshold update interval
fagc_lp_thresh_increment_steps = 1     // Steps per update

/* Lock Level Control */
fagc_lock_level_lmt_gain_increase_en = 1      // Enable gain increase
fagc_lock_level_gain_increase_upper_limit = 5 // Max gain increase (dB)

/* Final Settling */
fagc_lpf_final_settling_steps = 1             // LPF settle steps
fagc_lmt_final_settling_steps = 1             // LMT settle steps
fagc_final_overrange_count    = 3             // Overrange tolerance

/* Gain Increase After Lock */
fagc_gain_increase_after_gain_lock_en = 0     // Disabled

/* Gain Unlock Mechanism */
fagc_use_last_lock_level_for_set_gain_en = 1 // Retain last gain state
fagc_rst_gla_stronger_sig_thresh_exceeded_en = 1
fagc_rst_gla_engergy_lost_goto_optim_gain_en = 1
fagc_optimized_gain_offset = 5                // Offset from optimal
```

### 3.4 FPGA AGC Saturation Monitoring

**Hardware AGC Counters:**
```
Four Independent Saturation Counters:
├─ RX1_Low:  Monitors RX1 I/Q for saturation
│           └─ Counts samples > threshold
├─ RX1_High: Separate high-threshold counter
├─ RX2_Low:  Monitors RX2 I/Q for saturation
└─ RX2_High: Separate high-threshold counter

Threshold Register: Configurable 16-bit value
Count Width: 32-bit saturation counter
```

**Module: AGCSaturationCount**
```python
Control Signals:
├─ enable: Enable/disable saturation counting
├─ clear: Reset counter to zero (pulse)
└─ threshold: 16-bit ABS value for detection

Operation:
├─ Compute: ABS(I) and ABS(Q)
├─ Compare: ABS >= threshold
├─ Count: Increment per sample when saturated
└─ Output: 32-bit saturation count
```

### 3.5 TX Gain Control

**TX Attenuation (Inverse Gain):**
```c
Default TX Attenuation: 10000 mdB = 10 dB
Range: -89 to 0 dB (displayed as -89 to 0, equivalent to +89 to 0 dB attenuation)
Step Size: 0.25 dB typical
Accuracy: ±1 dB

Actual TX Gain = 0 - Attenuation
├─ Attenuation 10 dB → TX Gain = -10 dB
├─ Attenuation 89 dB → TX Gain = -89 dB
└─ Attenuation 0 dB  → TX Gain = 0 dB (maximum)
```

**TX Monitoring:**
```c
Low Power Threshold: 37000 mdB (37 dB)
├─ Low Gain: 0 dB (used below threshold)
├─ High Gain: 24 dB (used above threshold)
├─ Tracking Enable: 0 (disabled)
└─ One-Shot Mode: 0 (continuous)
```

---

## 4. FILTERING AND DECIMATION/INTERPOLATION

### 4.1 RX Decimation Architecture

**Decimation Flow:**
```
ADC (245.76 MSPS) [0.245 Gsps]
    │ 12-bit @ 983.04 MHz (PLL rate)
    │
    ├─ [HB1] 2:1 Decimation
    │   └─ Output: 122.88 MSPS [0.122 Gsps]
    │
    ├─ [HB2] 2:1 Decimation
    │   └─ Output: 61.44 MSPS [0.061 Gsps]
    │
    ├─ [HB3] 2:1 Decimation
    │   └─ Output: 30.72 MSPS [0.030 Gsps] ← DEFAULT
    │
    └─ [FIR Filter] Optional 64/128-tap
        ├─ Decimate by 1 (or 2/4)
        └─ Output: 30.72 MSPS (or reduced)
```

### 4.2 RX FIR Filter Design

**Default FIR Configuration (64-tap, Decimate-by-1):**
```
Characteristics:
├─ Tap Count: 64
├─ Decimation: 1 (no decimation)
├─ Passband Frequency: 12.9 MHz (42% of 30.72 MSPS)
├─ Stopband Frequency: 15.36 MHz (50% of 30.72 MSPS)
├─ Passband Ripple: 0.125 dB
├─ Stopband Attenuation: 85 dB
├─ Filter Gain: -6 dB
└─ Roll-off Rate: ~100 dB/octave

Design Parameters:
├─ Data Rate: 30.72 MSPS
├─ PLL Rate: 983.04 MHz
├─ Converter Rate: 245.76 MSPS
├─ HB1/HB2/HB3: All active (8× total decimation)
├─ Phase Equalization: -1 (minimum phase)
└─ Normalized Frequency: 0.42
```

**Alternative FIR Configuration (128-tap, Decimate-by-2):**
```
Characteristics:
├─ Tap Count: 128
├─ Decimation: 2 (output 15.36 MSPS)
├─ Passband Frequency: 6.91 MHz (45% of 15.36 MSPS)
├─ Stopband Frequency: 7.68 MHz (50% of 15.36 MSPS)
├─ Passband Ripple: 0.125 dB
├─ Stopband Attenuation: 85 dB
├─ Filter Gain: -6 dB
└─ Roll-off Rate: ~100 dB/octave

Use Case: Narrow-band applications, improved alias suppression
```

### 4.3 TX Interpolation Architecture

**Interpolation Flow:**
```
Host Input (30.72 MSPS)
    │ 12-bit samples
    │
    ├─ [FIR Filter] Optional 64/128-tap
    │   ├─ Interpolate by 1 (or 2/4)
    │   └─ Output: 30.72 MSPS (or increased)
    │
    ├─ [HB3] 2:1 Interpolation
    │   └─ Output: 61.44 MSPS
    │
    ├─ [HB2] 2:1 Interpolation
    │   └─ Output: 122.88 MSPS
    │
    ├─ [HB1] 2:1 Interpolation
    │   └─ Output: 245.76 MSPS
    │
    └─ [DAC] 12-bit @ 245.76 MSPS
        └─ 983.04 MHz internal PLL
```

**TX FIR Design:**
```
Default: 64-tap, Interpolate-by-1
├─ Gain: -6 dB
├─ Filter Gain: -12, -6, 0, or 6 dB selectable
└─ Coefficients: Mirror of RX FIR

Alternative: 128-tap, Interpolate-by-2
├─ Gain: -6 dB
└─ Must pair with RX decimate-by-2 for proper bandwidth
```

### 4.4 Baseband LPF (Analog)

**Programmable Bandwidth Filter:**
```
Implementation:
├─ Topology: Fully-differential Sallen-Key
├─ Order: 2nd-order base, 4th-order with feedback
├─ Tuning: Capacitor bank selection (16-steps nominal)
├─ Bandwidth Range: 200 kHz to 56 MHz
├─ Gain: -6 dB nominal (input matching)
├─ DC Offset Correction: Integrated feedback loop
├─ Settling Time: ~1 μs for band change

Bandwidth Settings (Approximate):
├─ 200 kHz, 250 kHz, 300 kHz, 400 kHz
├─ 500 kHz, 750 kHz, 875 kHz, 1 MHz
├─ 1.25 MHz, 1.5 MHz, 1.75 MHz, 2.5 MHz
├─ 3 MHz, 4 MHz, 5 MHz, 6 MHz
├─ 7 MHz, 8 MHz, 9 MHz, 10 MHz
├─ 12 MHz, 15 MHz, 18 MHz, 20 MHz
├─ ... continuing to 56 MHz
└─ Selection via SPI register 0xFB
```

**Relationship to RF Bandwidth:**
```
RF Bandwidth ≠ Baseband Bandwidth
RF BW = Baseband BW (for homodyne)
RF BW = 2 × Baseband BW (for heterodyne after mixer)

Default Configuration:
├─ RF RX Bandwidth: 18 MHz
├─ RF TX Bandwidth: 18 MHz
├─ Baseband LPF: Programmable (tuned separately)
└─ Actual: Both set to 18 MHz in default config
```

### 4.5 Path Clock Frequencies

**RX Path Clock Tree:**
```c
rx_path_clock_frequencies[6] = {
    983040000,  // [0] PLL rate (983.04 MHz)
    245760000,  // [1] ADC rate (245.76 MSPS)
    122880000,  // [2] After HB1 (122.88 MSPS)
    61440000,   // [3] After HB2 (61.44 MSPS)
    30720000,   // [4] After HB3 (30.72 MSPS) ← DATA OUTPUT RATE
    30720000    // [5] FIR output rate (30.72 MSPS)
}
```

**TX Path Clock Tree:**
```c
tx_path_clock_frequencies[6] = {
    983040000,  // [0] PLL rate (983.04 MHz)
    122880000,  // [1] HB1 input (interpolate from 30.72 MSPS)
    122880000,  // [2] HB1 output (122.88 MSPS)
    61440000,   // [3] HB2 output (61.44 MSPS)
    30720000,   // [4] HB3 input (30.72 MSPS) ← DATA INPUT RATE
    30720000    // [5] FIR input rate (30.72 MSPS)
}
```

---

## 5. FREQUENCY TUNING AND LOCAL OSCILLATOR (LO) GENERATION

### 5.1 SI5351 Clock Generator Architecture

**SI5351 Overview:**
```
┌────────────────────────────────────────────┐
│       SI5351 Programmable Clock Generator  │
├────────────────────────────────────────────┤
│                                            │
│  Crystal Oscillator (25 MHz XO)            │
│  or                                        │
│  External Clock Input (10 MHz via uFL)     │
│         │                                  │
│         ├─► PLLA ─────┬─ MS0 ─ CLK0 38.4 MHz
│         │ (VCO ~850MHz)  │ (divider 22)
│         │             ├─ MS1 ─ CLK1 100 MHz
│         │             │ (divider 8.448)
│         └─► PLLB ─────┼─ MS4 ─ CLK4 38.4 MHz
│         (VCO ~845MHz)  │ (divider 22)
│                       └─ CLK2-3,5-7: OFF
│                                            │
│  I2C Slave Interface (0x60)                │
│  ├─ 35-byte register map                   │
│  ├─ ~10 kHz update bandwidth               │
│  └─ ~8-bit frequency resolution (25 Hz/LSB)
│                                            │
└────────────────────────────────────────────┘
```

**Supported Versions:**
```
SI5351B: Internal 25 MHz XTAL
├─ VCO Range: 600-900 MHz
├─ Phase Noise: -100 dBc/Hz @ 1 kHz
└─ Power: 90 mA typical @ 3.3V

SI5351C: Enhanced model
├─ VCO Range: 750-900 MHz (tighter spec)
├─ Phase Noise: -105 dBc/Hz @ 1 kHz
├─ External CLKIN option (10 MHz via uFL)
└─ Power: 85 mA typical @ 3.3V
```

### 5.2 AD9361 Frequency Synthesis

**RF PLL Architecture:**
```
┌────────────────────────────────────────────┐
│        AD9361 Internal RF PLL               │
├────────────────────────────────────────────┤
│                                            │
│ Reference Clock (SI5351 CLK0 38.4 MHz)    │
│         │                                  │
│         ├─ Reference Divider (÷4)          │
│         │  └─ fREF = 9.6 MHz              │
│         │                                  │
│         ├─ Phase Detector                  │
│         │                                  │
│         ├─ Loop Filter (2nd-order passive) │
│         │  └─ BW ~500 kHz typical         │
│         │                                  │
│         ├─ VCO (Voltage Controlled Osc)   │
│         │  └─ RX VCO: 1.4-2.4 GHz         │
│         │  └─ TX VCO: 1.4-2.4 GHz         │
│         │  └─ Quadrature outputs           │
│         │                                  │
│         ├─ Output Divider                  │
│         │  └─ Divide by: 2, 4, or 8       │
│         │                                  │
│         └─ LO Output (to Mixer)           │
│            ├─ RX LO: 47 MHz - 6 GHz       │
│            └─ TX LO: 47 MHz - 6 GHz       │
│                                            │
└────────────────────────────────────────────┘
```

**Frequency Tuning Range:**
```
RX Synthesizer:
├─ Minimum: 70 MHz
├─ Maximum: 6 GHz (6000 MHz)
├─ Default: 2400 MHz (2.4 GHz)
└─ Step Size: <1 Hz (software programmable)

TX Synthesizer:
├─ Minimum: 47 MHz
├─ Maximum: 6 GHz (6000 MHz)
├─ Default: 2400 MHz (2.4 GHz)
└─ Step Size: <1 Hz (software programmable)

Independent Tuning:
├─ Separate RX and TX PLLs
├─ FDD Mode (Frequency Division Duplex)
├─ Lock Time: ~5-10 ms typical
└─ Settling: <100 μs for fast switching
```

### 5.3 Reference Clock Configuration

**Default Reference Clock (SI5351):**
```c
SI5351 CLK0 Output: 38.4 MHz
├─ Source: Internal 25 MHz XTAL
├─ PLLB Multiplier: 33.792 (25 × 33.792 = 844.8 MHz)
├─ Output Divider: 22 (844.8 / 22 = 38.4 MHz)
├─ Phase Noise: Inherits from XTAL (~-120 dBc/Hz @ 1 MHz)
└─ Accuracy: ±100 ppm (crystal spec)

AD9361 REFCLK Input:
├─ Frequency: 38.4 MHz
├─ Level: ~0.8V differential LVDS
├─ Input Buffer: High-impedance (>10 kΩ)
└─ Jitter Tolerance: <2 ns RMS

Reference Divider:
├─ Internal: ÷4 (38.4 MHz → 9.6 MHz)
├─ Phase Detector Input: 9.6 MHz
├─ Loop Bandwidth: ~500 kHz (design dependent)
└─ Lock Indicator: Available via SPI register 0x050
```

**Alternative Reference (10 MHz External):**
```
SI5351C with External CLKIN:
├─ Input: 10 MHz via uFL connector
├─ Advantage: Better phase noise if 10M < internal XTAL
├─ PLLB Multiplier: 84.48 (10 × 84.48 = 844.8 MHz)
├─ Output Divider: 22 (844.8 / 22 = 38.4 MHz)
└─ Note: Requires different SI5351 register config

Selection Register:
├─ SI5351C_10MHZ_CLK_IN_FROM_PLL = 0b0 (internal XTAL)
├─ SI5351C_10MHZ_CLK_IN_FROM_UFL = 0b1 (external 10M)
└─ Configuration done at system startup
```

### 5.4 VCXO Tuning via PWM

**PWM-Based VCXO Tuning:**
```
SI5351 PWM Input:
├─ Pin: W19 (LVCMOS33)
├─ Function: Control voltage for VCXO frequency trim
├─ Range: 0-3.3V
├─ Frequency Adjustment: ~±50 ppm typical
└─ Time Constant: ~1 second (external RC filter)

PWM Signal:
├─ Frequency: 1 kHz nominal
├─ Duty Cycle: 0-100% adjustable
├─ Voltage Output: LPF to DC voltage (~1.8V center)
└─ Resolution: Effective 8-10 bits

VCXO Tuning Characteristics:
├─ 0% PWM → Minimum frequency (-50 ppm)
├─ 50% PWM → Nominal frequency (0 ppm)
├─ 100% PWM → Maximum frequency (+50 ppm)
└─ Settling: ~1 second (RC filter dependent)
```

**Implementation in M2SDR:**
```c
/* VCXO Configuration */
{ 0xA2, 0xF2 },  // Tuning capacitance and range
{ 0xA3, 0xFD },  // Fine tuning control
{ 0xA4, 0x01 },  // Additional tuning bits
```

### 5.5 Phase Continuity and Fast Switching

**Fast Lock Capability:**
```
Fast Lock Enable: 0 (disabled by default)
├─ RX Fast Lock Delay: 0 ns (disabled)
├─ TX Fast Lock Delay: 0 ns (disabled)
└─ Fast Lock Pin Control: 0 (disabled)

When Enabled:
├─ Stores calibration data for known frequencies
├─ Quick PLL lock when re-tuning to same frequency
├─ Reduces lock time from ~5-10 ms to <500 μs
└─ Used in applications with frequency hopping
```

**Phase Tracking (Optional):**
```
QEC (Quadrature Error Correction):
├─ I/Q Phase Imbalance Correction: Enabled
├─ Slow-mode QEC Tracking: Disabled (default)
├─ Automatic DC Offset Tracking: Enabled
└─ Tracking Update Events: Every 8 symbols (default)
```

---

## 6. CALIBRATION PROCEDURES

### 6.1 Automatic Calibration Modes

**Available Calibrations:**
```c
ad9361_do_calib(phy, calibration_type, arg)

Calibration Types:
├─ TX BB FILTER CALIBRATION
│  ├─ Purpose: Optimize TX baseband filter response
│  ├─ Trigger: After major bandwidth change
│  ├─ Duration: ~100 ms
│  └─ Result: Internal coefficients updated
│
├─ RX QUAD FILTER CALIBRATION
│  ├─ Purpose: Balance I/Q quadrature signals
│  ├─ Frequency Dependent: Yes (per frequency)
│  ├─ Trigger: At each frequency change
│  └─ Duration: ~100 ms
│
├─ TX QUAD CALIBRATION
│  ├─ Purpose: TX I/Q phase/amplitude balance
│  ├─ Frequency Dependent: Yes
│  ├─ Trigger: At each frequency change
│  └─ Duration: ~100 ms
│
├─ RSSI GAIN STEP CALIBRATION
│  ├─ Purpose: Calibrate RSSI measurement accuracy
│  ├─ Measurement: Reference signal vs. known level
│  ├─ Duration: ~1-2 seconds
│  └─ Result: Gain steps table updated
│
├─ TX LOCAL OSCILLATOR LEAKAGE
│  ├─ Purpose: Minimize LO feedthrough
│  ├─ Adjustment: Mixer balance trimming
│  └─ Duration: ~100 ms
│
└─ RX/TX BB DC OFFSET
   ├─ Purpose: Remove zero-offset error
   ├─ Method: Continuous adaptive correction
   ├─ Trigger: Automatic every 8 symbols
   └─ Duration: Continuous
```

### 6.2 DC Offset Correction (Continuous)

**DC Offset Tracking:**
```c
Configuration:
dc_offset_tracking_update_event_mask = 5
dc_offset_attenuation_high_range     = 6
dc_offset_attenuation_low_range      = 5
dc_offset_count_high_range           = 0x28 (40 symbols)
dc_offset_count_low_range            = 0x32 (50 symbols)

Mechanism:
├─ Measures mean of I/Q samples
├─ Subtracts running average from samples
├─ Updates every N symbols (configurable)
├─ Two-level tracking (high/low bandwidth)
├─ Attenuation: 0-63 (logarithmic)
└─ Correction: ±0.5 dB steps typical
```

**Update Events:**
```
Update Trigger Modes:
├─ 0: Never (disabled)
├─ 1: On gain change
├─ 2: On gain change + every 8 RX samples
├─ 3: On gain change + on TX/RX switch
├─ 4: Every 4 RX symbols (for weak signal)
├─ 5: On frequency change + every symbol (default)
├─ 6: Reserved
└─ 7: Manual trigger via SPI command
```

### 6.3 Timing Calibration (LVDS Delay)

**Clock and Data Delay Adjustment:**
```c
RX Timing:
RX_CLK_DELAY = 2 taps          // Phase alignment of RX_CLK
RX_DAT_DELAY = 3 taps          // Phase alignment of RX_D[5:0]
                               // Adjustment range: 0-15 taps

TX Timing:
TX_CLK_DELAY = 0 taps          // Phase alignment of TX_CLK (FB_CLK)
TX_DAT_DELAY = 5 taps          // Phase alignment of TX_D[5:0]
                               // Adjustment range: 0-15 taps

Calibration Method:
├─ Default values from datasheet
├─ FPGA and PCB trace skew compensation
├─ Can be fine-tuned empirically
└─ Change requires system restart
```

**Typical Calibration Procedure:**
```
1. Enable BIST (Built-In Self-Test) mode
   └─ PRBS generator in TX, checker in RX

2. Sweep RX delay taps (0-15)
   ├─ Monitor PRBS error rate
   └─ Find minimum error window

3. Find optimal RX_CLK_DELAY
   └─ Center of eye pattern

4. Repeat for RX_DAT_DELAY
   └─ Usually 0-3 taps behind clock

5. Repeat same procedure for TX timing
   └─ Use loopback or external generator
```

### 6.4 Gain Table Calibration (RSSI)

**RSSI Calibration:**
```c
rssi_delay      = 1         // Measurement startup delay (symbols)
rssi_duration   = 1000      // Measurement period (symbols or ms)
rssi_restart_mode = 3       // Restart behavior (0-3)
rssi_wait       = 1         // Wait between measurements (units)
rssi_unit_is_rx_samples_enable = 0  // Time unit (0=ms, 1=RX samples)

Calibration Points:
├─ -6 dB steps across 76 dB range
├─ ~13 measurement points
├─ Each point: ~1 second measurement time
├─ Total procedure: ~13-20 seconds
└─ Result: Lookup table for dB vs. RSSI value
```

**RSSI Measurement:**
```
RSSI Register Readout:
├─ 16-bit result (2 upper, LSB lower)
├─ Data validity check required
├─ Units: Linear (0-0xFFFF represents signal level)
└─ Conversion to dB: 10*log10(RSSI/reference)

Get RSSI API:
ad9361_get_rx_rssi(phy, channel, &rssi);
└─ Returns: struct rf_rssi with
    ├─ preamble_duration (ms)
    ├─ symbol_duration (ms)
    ├─ multiplier (for unit conversion)
    └─ measurement value (linear)
```

### 6.5 Lo Leakage and Quadrature Correction

**LO Leakage Calibration:**
```
Purpose: Minimize local oscillator feedthrough
Range: ±40 dB typical suppression (post-cal)
Method: Automatic carrier suppression during calibration

RX I/Q Quadrature Error Correction:
├─ Phase Error: ±10° typical uncorrected
├─ Amplitude Error: ±3 dB typical uncorrected
└─ Correction: Automatic via calibration lookup

TX I/Q Quadrature Error Correction:
├─ Phase Error: ±10° typical uncorrected
├─ Amplitude Error: ±3 dB typical uncorrected
└─ Post-correction EVM: <2% (FDD mode)
```

---

## 7. DYNAMIC RANGE AND NOISE FIGURE

### 7.1 RX Dynamic Range Analysis

**ADC Dynamic Range:**
```
ADC Resolution: 12-bit (linear)
Full-Scale Voltage: 0.5V - 2.0V (programmable)
Default: 1.0V
Noise Floor (Quantization): -71 dBFS (theoretical)

Dynamic Range Components:
├─ Quantization Noise: -71 dBFS
├─ ADC Thermal Noise: -80 dBFS (typical)
├─ Aperture Jitter: -85 dBFS @ 1 GHz (typical)
├─ Combined ADC SNR: 71 dB SINAD
└─ Effective Bits: 11.5 ENOB
```

**RF Frontend Dynamic Range (Total System):**
```
Noise Figure (at 2 GHz, RX Gain = 30 dB):
├─ LNA NF: 2.5 dB (typical)
├─ Mixer NF: 7-9 dB (typical)
├─ VGA NF: <2 dB (at mid-gain)
├─ Baseband NF: <1 dB
└─ Total NF: ~7-9 dB (1 GHz), ~9-11 dB (3+ GHz)

System Noise Floor:
├─ Referenced to Antenna: -130 dBm @ 20 MHz BW (worst case)
├─ Referenced to Antenna: -110 dBm @ 20 MHz BW (nominal)
├─ Improves with narrower bandwidth
└─ Depends on gain setting and frequency
```

**1dB Compression Point:**
```
RX 1dB Compression:
├─ Typical Level: -10 dBm @ LNA input
├─ Occurs at: LNA stage saturation
├─ Frequency Dependent: 1-2 dB variation across band
├─ Gain Setting: Affects at various gain levels
└─ Recovery: <100 ns (AGC disabled)
```

**IP3 (Third-Order Intercept):**
```
RX IIP3:
├─ Typical: 0 dBm (two tones separated by 1 MHz)
├─ Frequency Band: 1-3 GHz (best performance)
├─ Frequency Band: 3-6 GHz (degraded 3-5 dB)
├─ Dependent on: Gain setting, temperature
└─ OIP3: IIP3 + Gain ≈ 25-30 dBm (at 30 dB gain)
```

**Blocking and Desensitization:**
```
Blocking Performance:
├─ -1 dB Blocking: ±50 MHz (in-band), ±500 MHz (out-of-band)
├─ Degradation: From LNA saturation
├─ Selectivity: From baseband LPF (56 MHz default)
└─ Recovery: ~10 μs via AGC

Desensitization (Two-Tone):
├─ Gain Reduction: <3 dB for -20 dBm tones @ ±5 MHz
├─ Saturation: Begins at LNA output
└─ AGC Impact: Reduces gain when saturated
```

### 7.2 TX Dynamic Range and Linearity

**TX Output Power Range:**
```
Programmable Attenuation: 0 to 89.75 dB
Step Size: 0.25 dB
Full-Scale Power @ 0 dB attenuation:
├─ Output: ~8-10 dBm (typical, 50 Ω load)
├─ Frequency Dependent: ±2 dB across band
├─ Temperature: ±0.5 dB / °C drift
└─ Not amplified by external PA

Common Configuration:
├─ Attenuation: 10 dB (system default)
├─ Output Power: -2 dBm (typical)
└─ For +20 dBm output, requires external PA
```

**TX ACLR (Adjacent Channel Leakage Ratio):**
```
ACLR Performance (20 MHz channel @ 2 GHz):
├─ ±5 MHz Offset: -40 dBc (typical)
├─ ±10 MHz Offset: -50 dBc (typical)
├─ ±25 MHz Offset: -60 dBc (typical)
├─ Depends on: FIR filter taps, bandwidth setting
└─ Improved with Decimate-by-2 filter option
```

**EVM (Error Vector Magnitude):**
```
TX EVM (QAM16 modulation @ -20 dB attenuation):
├─ Typical: 1-2% RMS
├─ Dominated by: Phase noise, I/Q imbalance
├─ Improves with: Quadrature correction
└─ Temperature: ±0.1% per °C

Phase Noise (SSB):
├─ 1 kHz offset: -105 dBc/Hz (typical)
├─ 10 kHz offset: -120 dBc/Hz (typical)
├─ 100 kHz offset: -130 dBc/Hz (typical)
└─ Dominated by: Reference clock SI5351
```

### 7.3 Noise Figure vs. Frequency

**RX Noise Figure (Single-Sideband):**
```
Measurement Conditions:
├─ RX Gain: 30 dB (mid-range)
├─ Bandwidth: 1 MHz
├─ Input: Noise source (290K)
└─ Averaging: 10 measurements minimum

Typical NF by Frequency Band:
├─ 100 MHz:  8 dB (LNA optimized for VHF)
├─ 400 MHz:  7 dB (L-band optimized)
├─ 700 MHz:  7.5 dB
├─ 1 GHz:    8 dB
├─ 2 GHz:    8.5 dB (main cellular band)
├─ 3 GHz:    9.5 dB
├─ 4 GHz:    10 dB
├─ 5 GHz:    11 dB (WiFi band)
└─ 6 GHz:    12 dB (upper limit)

NF vs. Gain (@ 2 GHz):
├─ Gain 0 dB (LNA bypass): 16-18 dB (poor)
├─ Gain 15 dB: 12 dB
├─ Gain 30 dB: 8 dB (nominal)
├─ Gain 45 dB: 7.5 dB
└─ Gain 76 dB (max): 7 dB (excellent, approaching LNA NF)
```

**NF and AGC Interaction:**
```
AGC State Impact on NF:
├─ Maximum Gain (76 dB): NF ≈ 7 dB (LNA-dominated)
├─ Medium Gain (30 dB): NF ≈ 8 dB (balanced)
├─ Minimum Gain (0 dB): NF ≈ 18 dB (VGA-dominated)
├─ During Overload: NF ≈ 10 dB (automatic gain reduction)
└─ AGC Settling: Overshoot ~5 dB for 1 μs before settling
```

### 7.4 Spurious-Free Dynamic Range (SFDR)

**SFDR Characteristics:**
```
Definition: Ratio of fundamental to largest spur
Measured: With 2-tone input (f1, f2 separated by 1 MHz)

SFDR by Input Level:
├─ At -60 dBm: > 100 dB (ADC-limited)
├─ At -40 dBm: > 90 dB (ADC-limited)
├─ At -20 dBm: > 80 dB (mixer spur-limited)
├─ At -10 dBm: > 70 dB (near compression)
└─ At 0 dBm: < 60 dB (at compression point)

Primary Spurs:
├─ Harmonic spurs: 2×f1, 2×f2 (ADC-related)
├─ IM3 spurs: 2×f1-f2, 2×f2-f1 (mixer non-linearity)
├─ 2×fLO - f (LO leakage products)
└─ Phase noise sidebands
```

### 7.5 Power Consumption and Temperature Effects

**Power Dissipation:**
```
AD9361 Current Consumption:
├─ RX Mode (full bandwidth): 250 mA @ 3.3V
├─ TX Mode (full bandwidth): 280 mA @ 3.3V
├─ FDD Mode (TX+RX simultaneous): 400 mA @ 3.3V
├─ Sleep Mode: 25 mA @ 3.3V
└─ Total Power: 0.8-1.3 W (typical FDD)

Temperature Coefficient:
├─ Frequency Drift: ±2 ppm / °C (PLL tuning)
├─ Gain Drift: ±0.05 dB / °C
├─ Phase Noise: ±0.5 dBc/Hz per °C @ 10 kHz offset
├─ NF Drift: ±0.02 dB / °C
└─ Operating Range: -40°C to +85°C
```

**Thermal Management:**
```
AD9361 Package: LQFP (Lead Quad Flat Pack)
├─ Size: 14×14 mm
├─ Pins: 160
├─ Thermal Resistance: ~80°C/W (junction-to-ambient, no heatsink)
├─ Recommended Heatsinking: Copper pour on PCB
└─ Temperature Sensor: Integrated (0.1°C resolution)

SI5351 Package: QFN (Quad Flat No-Lead)
├─ Size: 6×6 mm
├─ Pins: 20
├─ Thermal: Minimal (low current device)
└─ Power: 0.3 W typical
```

---

## 8. ADVANCED TOPICS

### 8.1 FPGA Integration Points

**Clock Domain Crossing:**
```python
# TX Path: sys_clk → rfic_clk
tx_cdc = stream.ClockDomainCrossing(
    layout  = dma_layout(64),
    cd_from = "sys",       # Source: system clock domain
    cd_to   = "rfic",      # Destination: RFIC clock domain
    with_common_rst = True
)

# RX Path: rfic_clk → sys_clk
rx_cdc = stream.ClockDomainCrossing(
    layout  = dma_layout(64),
    cd_from = "rfic",      # Source: RFIC clock domain
    cd_to   = "sys",       # Destination: system clock domain
    with_common_rst = True
)

# Implementation: Gray-coded synchronizers on handshake signals
# Word Transfer: Synchronized handshake, data transferred atomically
```

**Bit Mode Conversion:**
```
12-bit Mode (Native):
├─ 64-bit stream = 4 × 16-bit words (with sign extension)
├─ Each 16-bit: Sign-extended 12-bit value
└─ DMA Interface: Direct pass-through

8-bit Mode (Reduced Precision):
├─ 12-bit → 8-bit conversion (truncate lower 4 bits)
├─ 64-bit stream = 8 × 8-bit values
├─ Reduced SNR by ~4.77 dB
└─ Lower bandwidth requirement: 8/12 = 67% of 12-bit
```

### 8.2 Built-In Self-Test (BIST)

**PRBS Testing:**
```
PRBS Generator (TX Side):
├─ Polynomial: x^15 + x^14 + 1 (standard)
├─ Pattern: 32767-bit repeating sequence
├─ Output: Sent to AD9361 TX pins
└─ Enable: Via prbs_tx CSR register

PRBS Checker (RX Side):
├─ Synchronization: Automatic (waits for sync word)
├─ Output: prbs_rx.synced status bit
├─ Error Counting: Continuous during operation
└─ Lock Loss: Cleared on every error

Usage:
1. Enable PRBS TX
2. Configure loopback (internal or external via antenna)
3. Monitor PRBS RX sync status
4. Check for bit errors (BER)
5. Indicates: PHY interface integrity
```

### 8.3 AGC Saturation Monitoring

**Hardware Counters:**
```
Module: AGCSaturationCount
├─ Input: I/Q samples from RX CDC
├─ Threshold: 16-bit programmable register
├─ Operation:
│  ├─ Convert I/Q to absolute values (magnitude)
│  ├─ Compare: ABS(I) and ABS(Q) against threshold
│  ├─ Count: Increment per sample if saturated
│  └─ Output: 32-bit saturation count
│
└─ Purpose:
   ├─ Monitor clipping in ADC/baseband
   ├─ Indicator of AGC loop health
   ├─ Trigger for gain adjustment
   └─ Signal quality assessment
```

---

## SYSTEM SPECIFICATIONS SUMMARY

| Parameter | Value |
|-----------|-------|
| **Frequency Range (RX)** | 70 MHz - 6 GHz |
| **Frequency Range (TX)** | 47 MHz - 6 GHz |
| **Sample Rate** | 30.72 MSPS (configurable) |
| **Bandwidth (RF)** | 200 kHz - 56 MHz |
| **ADC Resolution** | 12-bit |
| **DAC Resolution** | 12-bit |
| **RX Gain Range** | 0 to 76 dB |
| **TX Gain Range** | -89 to 0 dB |
| **RX Noise Figure** | 7-12 dB (band & gain dependent) |
| **RX P1dB** | -10 dBm (LNA input) |
| **RX IIP3** | 0 dBm (typical) |
| **TX Power** | -2 to 8 dBm (no ext. PA) |
| **TX ACLR** | -40 dBc @ ±5 MHz |
| **TX EVM** | 1-2% RMS |
| **Phase Noise** | -105 dBc/Hz @ 1 kHz |
| **Temperature Range** | -40°C to +85°C |
| **Clock Accuracy** | ±100 ppm (XTAL) |

---

**End of Document**

