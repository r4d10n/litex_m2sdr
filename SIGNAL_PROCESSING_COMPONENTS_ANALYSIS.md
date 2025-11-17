# LiteX-M2SDR: Signal Processing Components Analysis

**Analysis Date:** November 17, 2025
**Project:** LiteX-M2SDR (FPGA-based Software Defined Radio)
**Primary RF IC:** AD9361 Dual-Channel Transceiver
**Analysis Scope:** Complete signal processing pipeline

---

## 1. DIGITAL FILTERING (CIC, FIR)

### 1.1 Filtering Architecture Overview

The signal processing chain implements a multi-stage filtering approach with both analog and digital components:

**Location:** `/home/user/litex_m2sdr/RF_SIGNAL_CHAIN_ANALYSIS.md` (Lines 109-141)

#### RX Decimation Filter Chain

```
ADC Output (245.76 MSPS)
├─ HB1 (Half-Band Filter 1)
│  ├─ 2:1 Decimation
│  ├─ Output: 122.88 MSPS
│  └─ Stopband: > 60 dB
├─ HB2 (Half-Band Filter 2)
│  ├─ 2:1 Decimation
│  ├─ Output: 61.44 MSPS
│  └─ Stopband: > 60 dB
├─ HB3 (Half-Band Filter 3)
│  ├─ 2:1 Decimation
│  ├─ Output: 30.72 MSPS (default)
│  └─ Stopband: > 60 dB
└─ Optional FIR Filter
   ├─ 64-tap or 128-tap
   ├─ Programmable coefficients
   ├─ Decimate by 1, 2, or 4
   └─ Gain: -12, -6, 0, or 6 dB
```

#### TX Interpolation Filter Chain

```
Host Input (30.72 MSPS)
├─ Optional FIR Filter (64/128-tap)
│  └─ Interpolate by 1, 2, or 4
├─ HB3 (2:1 Interpolation → 61.44 MSPS)
├─ HB2 (2:1 Interpolation → 122.88 MSPS)
├─ HB1 (2:1 Interpolation → 245.76 MSPS)
└─ DAC (12-bit @ 245.76 MSPS)
```

### 1.2 FIR Filter Specifications

**Default Configuration (64-tap, Decimate-by-1):**
- Tap Count: 64
- Passband Frequency: 12.9 MHz (42% of 30.72 MSPS)
- Stopband Frequency: 15.36 MHz (50% of 30.72 MSPS)
- Passband Ripple: 0.125 dB
- Stopband Attenuation: 85 dB
- Filter Gain: -6 dB
- Roll-off Rate: ~100 dB/octave

**Alternative Configuration (128-tap, Decimate-by-2):**
- Tap Count: 128
- Passband Frequency: 6.91 MHz (45% of 15.36 MSPS)
- Stopband Frequency: 7.68 MHz (50% of 15.36 MSPS)
- Passband Ripple: 0.125 dB
- Stopband Attenuation: 85 dB
- Output Rate: 15.36 MSPS

### 1.3 Analog Baseband Filters

**Post-Mixer LPF Characteristics:**
- Cutoff: 28 MHz nominal
- Roll-off: ~40 dB/decade
- Topology: Sallen-Key RC
- Programmable Bandwidth Range: 200 kHz - 56 MHz
- Gain: -12 to 0 dB (input stage)

---

## 2. DECIMATION AND INTERPOLATION

### 2.1 Half-Band Filters (HB1, HB2, HB3)

**Implementation in AD9361:**

The AD9361 IC features three cascaded half-band filters for both RX and TX paths:

#### RX Path Decimation
- **HB1:** 245.76 → 122.88 MSPS (2:1 decimation)
- **HB2:** 122.88 → 61.44 MSPS (2:1 decimation)
- **HB3:** 61.44 → 30.72 MSPS (2:1 decimation)
- **Total Decimation Factor:** 8:1

#### TX Path Interpolation
- **HB3:** 30.72 → 61.44 MSPS (2:1 interpolation)
- **HB2:** 61.44 → 122.88 MSPS (2:1 interpolation)
- **HB1:** 122.88 → 245.76 MSPS (2:1 interpolation)
- **Total Interpolation Factor:** 8:1

### 2.2 Decimation Factor Selection

The system supports configurable decimation options:

**Supported Modes:**
```
RX Input Rate:  245.76 MSPS (ADC rate)
Output Rates:   30.72 MSPS (standard), 61.44 MSPS, 122.88 MSPS

FIR Decimate-by Options:
├─ Decimate-by-1 (no FIR decimation)
├─ Decimate-by-2 (with 128-tap FIR)
└─ Decimate-by-4 (alternative filter configuration)
```

### 2.3 Path Clock Frequencies

**Location:** `/home/user/litex_m2sdr/RF_SIGNAL_CHAIN_ANALYSIS.md` (Lines 723-745)

```c
RX Path Clock Tree:
- PLL rate: 983.04 MHz
- ADC rate: 245.76 MSPS
- After HB1: 122.88 MSPS
- After HB2: 61.44 MSPS
- After HB3: 30.72 MSPS (OUTPUT)
- FIR output: 30.72 MSPS

TX Path Clock Tree:
- PLL rate: 983.04 MHz
- HB1 input: 122.88 MSPS
- HB2 input: 61.44 MSPS
- HB3 input: 30.72 MSPS (INPUT)
- DAC rate: 245.76 MSPS
```

---

## 3. SAMPLE RATE CONVERSION

### 3.1 Clock Domain Crossing Implementation

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/core.py` (Lines 159-171)

```python
# TX Path: sys_clk → rfic_clk
self.tx_cdc = stream.ClockDomainCrossing(
    layout  = dma_layout(64),
    cd_from = "sys",     # Source: 100 MHz system clock
    cd_to   = "rfic",    # Destination: AD9361 clock domain
    with_common_rst = True
)

# RX Path: rfic_clk → sys_clk
self.rx_cdc = stream.ClockDomainCrossing(
    layout  = dma_layout(64),
    cd_from = "rfic",    # Source: AD9361 clock domain
    cd_to   = "sys",     # Destination: 100 MHz system clock
    with_common_rst = True
)
```

**Implementation Details:**
- Gray-coded synchronizers on handshake signals
- Word Transfer: Synchronized handshake, data transferred atomically
- Frequency Relationship: rfic_clk = 122.88 MHz (from AD9361 RX_CLK)

### 3.2 Sample Rate Mode Conversion

**12-bit to 8-bit Conversion:**

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/bitmode.py`

```
12-bit Mode (Native):
├─ 64-bit stream = 4 × 16-bit words (with sign extension)
├─ Each 16-bit: Sign-extended 12-bit value
└─ DMA Interface: Direct pass-through

8-bit Mode (Reduced Precision):
├─ 12-bit → 8-bit conversion (truncate lower 4 bits)
├─ 64-bit stream = 8 × 8-bit values
├─ Reduced SNR by ~4.77 dB
└─ Lower bandwidth requirement: 8/12 = 67% of 12-bit mode
```

### 3.3 Sample Rate Configuration

**Supported Output Rates:**
- 30.72 MSPS (default)
- 61.44 MSPS (HB3 bypassed)
- 122.88 MSPS (HB2 and HB3 bypassed)

**AD9361 Internal PLL:**
- PLL Rate: 983.04 MHz
- ADC Rate: 245.76 MSPS
- DAC Rate: 245.76 MSPS
- Reference Clock: 38.4 MHz (from SI5351)

---

## 4. DIGITAL MIXERS AND NCOs

### 4.1 AD9361 RF Mixing Architecture

**Location:** `/home/user/litex_m2sdr/RF_SIGNAL_CHAIN_ANALYSIS.md` (Lines 795-846)

The AD9361 features integrated RF mixing with on-chip Local Oscillator (LO) generation:

#### RX Heterodyne Down-Conversion
```
RF Input (47 MHz - 6 GHz)
    ↓
Low-Noise Amplifier (LNA)
    ↓
Active Mixer (with integrated LO)
    ├─ LO from on-chip synthesizer
    ├─ Quadrature outputs (I/Q)
    └─ IF output (baseband)
    ↓
Variable Gain Amplifier (VGA)
    ↓
Post-Mixer LPF (28 MHz nominal cutoff)
    ↓
Baseband Samples (I/Q)
```

#### TX Heterodyne Up-Conversion
```
Baseband Samples (I/Q)
    ↓
DAC (12-bit @ 245.76 MSPS)
    ↓
Variable Gain Amplifier (VGA)
    ↓
Active Mixer (with integrated LO)
    ├─ LO from on-chip synthesizer
    ├─ IF input (baseband)
    └─ RF output
    ↓
TX LPF (56 MHz bandwidth programmable)
    ↓
Power Amplifier Driver
    ↓
RF Output (47 MHz - 6 GHz)
```

### 4.2 AD9361 Synthesizer (NCO) Details

**RX/TX PLL Architecture:**

```
Reference Clock (SI5351 CLK0 38.4 MHz)
    ↓
Reference Divider (÷4) → fREF = 9.6 MHz
    ↓
Phase Detector
    ↓
Loop Filter (2nd-order passive, BW ~500 kHz)
    ↓
VCO (Voltage Controlled Oscillator)
├─ RX VCO Range: 1.4-2.4 GHz
├─ TX VCO Range: 1.4-2.4 GHz
└─ Quadrature outputs
    ↓
Output Divider (÷2, ÷4, or ÷8)
    ↓
LO Output (47 MHz - 6 GHz)
```

**Frequency Tuning Range:**
- **RX Synthesizer:** 70 MHz - 6 GHz
- **TX Synthesizer:** 47 MHz - 6 GHz
- **Default Frequency:** 2400 MHz (2.4 GHz)
- **Step Size:** < 1 Hz (software programmable)
- **Lock Time:** ~5-10 ms typical
- **Fast Lock:** < 500 μs (with calibration data)

### 4.3 Mixer Characteristics

**RX Mixer Specifications:**
- Integrated low-noise amplifier with automatic/manual gain control
- Active mixer with carrier suppression
- Local oscillator injection at RF frequency

**TX Mixer Specifications:**
- Active mixer with IF-to-RF conversion
- Programmable TX attenuation: 0 to 89.75 dB (0.25 dB steps)
- Power Amplifier driver stage

### 4.4 SI5351 Reference Clock Generator

**Location:** `/home/user/litex_m2sdr/RF_SIGNAL_CHAIN_ANALYSIS.md` (Lines 751-884)

```
SI5351B/C Programmable Clock Generator
├─ Crystal Oscillator: 25 MHz XO (or 10 MHz external)
├─ PLLA and PLLB outputs
├─ MS0: 38.4 MHz (REFCLK to AD9361)
├─ MS1: 100 MHz (auxiliary)
├─ MS4: 38.4 MHz (backup)
├─ I2C Interface: Address 0x60
├─ Update Bandwidth: ~10 kHz
└─ Frequency Resolution: ~25 Hz/LSB
```

**VCXO Tuning via PWM:**
- Pin: W19 (LVCMOS33)
- Frequency Adjustment: ±50 ppm typical
- PWM Frequency: 1 kHz nominal
- Settling Time: ~1 second (RC filter dependent)

---

## 5. AGC ALGORITHMS

### 5.1 Automatic Gain Control Architecture

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/agc.py`

#### RX Gain Components (0 to 76 dB Total)

```
1. LNA Gain: 0 to 30 dB
   ├─ Off state (bypass)
   ├─ Low gain mode: 8 dB
   ├─ Mid gain mode: 19 dB
   └─ High gain mode: 30 dB

2. VGA Gain: 0 to 46 dB
   ├─ Mixer output stage (integrated)
   └─ Baseband signal amplification

3. Baseband LPF Gain: -6 dB (fixed)
   └─ Input matching network

4. Digital Gain: 0 to 31 dB (optional)
   └─ Post-ADC digital multiply (disabled by default)

Total Range: 0 to 76 dB
```

### 5.2 AGC Control Modes

**Manual Gain Control (MGC):**
```c
Mode: gc_rx1_mode = 0 (disabled in default config)
Gain Step: 2 dB (configurable 1-8 dB per step)
Decrement Step: 2 dB per command
Increment Step: 2 dB per command
Maximum Gain Index: 76 dB
```

**Automatic Gain Control (FAGC - Fast Attack Default):**
```c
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

### 5.3 AGC Configuration Parameters

**Location:** `/home/user/litex_m2sdr/RF_SIGNAL_CHAIN_ANALYSIS.md` (Lines 450-530)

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
gc_lmt_overload_high_thresh   = 800   // Upper threshold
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
```

**AGC Outer Thresholds (Stability):**
```c
agc_outer_thresh_high  = 5     // Maximum allowed AGC level
agc_outer_thresh_low   = 18    // Minimum allowed AGC level
High Decrement: 2 steps
Low Increment:  2 steps
```

**AGC Update Timing:**
```c
agc_gain_update_interval_us = 1000 μs  // 1 ms update rate
digagc_dig_gain_step_size   = 4        // 4 dB per step
agc_attack_delay_margin_us  = 1        // Extra delay margin
```

### 5.4 FPGA AGC Saturation Monitoring

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/agc.py` (Lines 23-61)

```python
class AGCSaturationCount(LiteXModule):
    def __init__(self, ce, iqs, inc=1):
        # Control Signals:
        # - enable: Enable/disable saturation counting
        # - clear: Reset counter to zero (pulse)
        # - threshold: 16-bit ABS value for detection
        
        # Operation:
        # 1. Convert I/Q to absolute values (magnitude)
        # 2. Compare: ABS(I) and ABS(Q) against threshold
        # 3. Count: Increment per sample if saturated
        # 4. Output: 32-bit saturation count
```

**Four Independent Saturation Counters:**
```
├─ RX1_Low:  Monitors RX1 I/Q for saturation
├─ RX1_High: Separate high-threshold counter
├─ RX2_Low:  Monitors RX2 I/Q for saturation
└─ RX2_High: Separate high-threshold counter

Threshold Register: 16-bit configurable value
Count Width: 32-bit saturation counter
```

### 5.5 TX Gain Control

**TX Attenuation (Inverse Gain):**
```c
Default TX Attenuation: 10000 mdB = 10 dB
Range: -89 to 0 dB (displayed as attenuation)
Step Size: 0.25 dB typical
Accuracy: ±1 dB

Actual TX Gain = 0 - Attenuation
├─ Attenuation 10 dB → TX Gain = -10 dB
├─ Attenuation 89 dB → TX Gain = -89 dB
└─ Attenuation 0 dB  → TX Gain = 0 dB (maximum)
```

---

## 6. PRBS GENERATION/CHECKING

### 6.1 PRBS Generator Implementation

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/prbs.py` (Lines 14-31)

```python
class AD9361PRBSGenerator(LiteXModule):
    def __init__(self, seed=0x0a54):
        self.ce = Signal(reset=1)  # Clock enable
        self.o  = Signal(16)        # 16-bit output
        
        # PRBS Generation:
        # Using 16-bit LFSR with feedback taps
        data = Signal(16, reset=seed)
        self.sync += If(self.ce, data.eq(Cat((
            data[1]  ^ data[2]  ^ data[4]  ^ data[5]  ^
            data[6]  ^ data[7]  ^ data[8]  ^ data[9]  ^
            data[10] ^ data[11] ^ data[12] ^ data[13] ^
            data[14] ^ data[15]),
            data[:-1]
        )))
```

**PRBS Specifications:**
- **Polynomial:** 16-bit LFSR with XOR feedback
- **Feedback Taps:** [1, 2, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15]
- **Default Seed:** 0x0a54
- **Output Width:** 16 bits
- **Sequence:** Pseudo-random pattern

### 6.2 PRBS Checker Implementation

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/prbs.py` (Lines 34-63)

```python
class AD9361PRBSChecker(LiteXModule):
    def __init__(self, seed=0x0a54):
        self.ce     = Signal(reset=1)   # Clock enable
        self.i      = Signal(12)        # 12-bit input (from RX)
        self.synced = Signal()          # Synchronization status
        
        # PRBS Reference (locally generated)
        prbs = AD9361PRBSGenerator(seed=seed)
        
        # PRBS Re-synchronization:
        # - Compares received data with reference PRBS
        # - Error triggers reset for re-synchronization
        
        # Sync Generation:
        # - Uses WaitTimer (1024 cycles)
        # - Wait for error-free period before declaring sync
```

**PRBS Checker Features:**
- **Error Detection:** Continuous bit-by-bit comparison
- **Synchronization:** 1024-bit window for auto-sync
- **Output:** synced signal indicates lock status
- **Input Width:** 12 bits (from AD9361 ADC)
- **Reference:** Internal LFSR with same polynomial/seed

### 6.3 PRBS Integration in Core

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/core.py` (Lines 221-266)

```python
def add_prbs(self):
    # PRBS TX:
    # - Generates pseudo-random test pattern
    # - Injects into PHY TX path
    # - Controlled via prbs_tx CSR register
    
    prbs_generator = AD9361PRBSGenerator()
    self.comb += [
        prbs_generator.reset.eq(~self.prbs_tx.fields.enable),
        prbs_generator.ce.eq(phy.sink.ready),
        If(self.prbs_tx.fields.enable,
            phy.sink.valid.eq(1),
            phy.sink.ia.eq(prbs_generator.o),
            phy.sink.ib.eq(prbs_generator.o),
        )
    ]
    
    # PRBS RX:
    # - Monitors received data for PRBS pattern
    # - Checks I and Q channels independently
    # - Updates sync status in CSR
    
    for data in [phy.source.ia, phy.source.ib]:
        prbs_checker = AD9361PRBSChecker()
        self.comb += [
            prbs_checker.i.eq(data),
            prbs_checker.ce.eq(phy.source.valid),
            If(~prbs_checker.synced,
                self.prbs_rx.fields.synced.eq(0)
            ),
        ]
```

**PRBS Test Usage:**
```
1. Enable PRBS TX
2. Configure loopback (internal or external via antenna)
3. Monitor PRBS RX sync status
4. Check for bit errors (BER)
5. Indicates: PHY interface integrity
```

---

## 7. TEST SIGNAL GENERATION

### 7.1 Tone Generator Implementation

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/software/user/tone_gen.py`

```python
def tone_gen(filename, nchannels, nbits, frequency, amplitude, 
             samplerate, nsamples, frame_header, frame_size):
    """
    Generate complex-valued IQ tone samples and save to file.
    
    Parameters:
    - frequency: Tone frequency (Hz)
    - amplitude: Signal amplitude (0.0 to 1.0)
    - samplerate: Sample rate (Hz)
    - nbits: Bits per I/Q sample (12 or 8)
    - nchannels: Number of RF channels (1 or 2)
    - frame_header: Include frame header every frame_size bytes
    """
    
    omega = 2*pi*frequency/samplerate  # Angular frequency
    phi   = 0                           # Phase accumulator
    
    for i in range(int(nsamples)):
        # Generate I/Q samples using cosine/sine
        re = cos(phi) * amplitude * (2**(nbits - 1))
        im = sin(phi) * amplitude * (2**(nbits - 1))
        
        # Encode as two's complement
        re = two_complement_encode(int(re), 16)
        im = two_complement_encode(int(im), 16)
        
        # Write samples (16-bit I, 16-bit Q per channel)
        for j in range(nchannels):
            f.write(re.to_bytes(2, byteorder="little"))
            f.write(im.to_bytes(2, byteorder="little"))
        
        # Update phase
        phi += omega
        if (phi >= pi):
            phi -= 2*pi
```

**Command-Line Interface:**
```bash
tone_gen.py filename [options]

Options:
--nchannels    : Number of RF channels (default: 2)
--nbits        : Bits per I/Q sample (default: 12)
--frequency    : Tone frequency (default: 1e6 Hz = 1 MHz)
--amplitude    : Tone amplitude 0.0-1.0 (default: 1)
--samplerate   : Sample rate (default: 30.72e6 Hz)
--nsamples     : Number of samples (default: 1000)
--frame-header : Insert frame header with timestamps
--frame-size   : Frame size when header enabled (default: 246)
```

**Output Format:**
- 16-bit signed two's complement I values
- 16-bit signed two's complement Q values
- Little-endian byte order
- Repeating pattern for multiple channels

### 7.2 Tone Checker Implementation

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/software/user/tone_check.py`

```python
def tone_check(filename, nchannels, nbits, samplerate, 
               frame_header, frame_size, plot):
    """
    Analyze tone generator output and calculate signal quality metrics.
    
    Computes:
    - RMS level for each I/Q component
    - Optional waveform visualization
    - Frame header extraction if enabled
    """
    
    # Extract samples from file
    re = [[] for _ in range(nchannels)]
    im = [[] for _ in range(nchannels)]
    
    f = open(filename, "rb")
    i = 0
    while True:
        done = False
        if frame_header and ((8*i)%frame_size == 0):
            header, timestamp = extract_header_timestamp(f)
        
        for j in range(nchannels):
            _bytes = f.read(4)
            if _bytes == b"":
                done = True
                break
            _re = int.from_bytes(_bytes[0:2], "little")
            _im = int.from_bytes(_bytes[2:4], "little")
            re[j].append(two_complement_decode(_re, 16))
            im[j].append(two_complement_decode(_im, 16))
        i += 1
        if done:
            break
    f.close()
    
    # Calculate and print RMS values
    for j in range(nchannels):
        rms_re = calculate_rms(re[j])
        rms_im = calculate_rms(im[j])
        print(f"RMS of Re{j}: {rms_re}")
        print(f"RMS of Im{j}: {rms_im}")
    
    # Plot waveform if enabled
    if plot:
        import matplotlib.pyplot as plt
        for j in range(nchannels):
            plt.plot(re[j])
            plt.plot(im[j])
        plt.show()
```

**Command-Line Interface:**
```bash
tone_check.py filename [options]

Options:
--nchannels    : Number of RF channels (default: 2)
--nbits        : Bits per I/Q sample (default: 12)
--samplerate   : Sample rate (default: 30.72e6 Hz)
--frame-header : Extract frame header timestamps
--frame-size   : Frame size when header enabled (default: 246)
--plot         : Enable matplotlib visualization
```

**Output:**
- RMS values for each I/Q component
- Optional waveform plots
- Signal quality assessment

### 7.3 FM Radio Test Application

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/software/user/m2sdr_fm_radio.py`

**Advanced Test Signal Processing:**

The FM Radio application demonstrates complex signal processing:

```python
# FM Demodulation Parameters
IQ_SAMPLERATE   = 1_000_000  # 1 MSPS IQ sampling
AUDIO_RATE      = 44_100     // 44.1 kHz audio output
FM_DEVIATION    = 75_000     // ±75 kHz FM deviation
FM_BW_KHZ       = 12         // 12 kHz bandwidth

# Frequency Range
FREQ_MIN_MHZ    = 88.0       // FM band lower limit
FREQ_MAX_MHZ    = 108.0      // FM band upper limit

# Processing Pipeline
m2sdr_record (IQ capture)
    ↓
m2sdr_fm_rx (Demodulation)
    ├─ Complex I/Q processing
    ├─ FM demod with audio filtering
    └─ Stereo/Mono decoding
    ↓
ffmpeg (Audio output to ALSA)
    └─ Playback on system speakers
```

**Signal Processing Chain:**
1. **RF Tuning:** Adjustable 88-108 MHz
2. **Gain Control:** 0-73 dB receiver gain
3. **I/Q Capture:** 1 MSPS complex sampling
4. **FM Demodulation:** Narrowband FM detection
5. **De-emphasis:** Region-specific (EU/US/JP)
6. **Stereo Decoding:** Optional stereo separation
7. **Audio Output:** 44.1 kHz PCM playback

---

## 8. SIGNAL PROCESSING ARCHITECTURE SUMMARY

### 8.1 Complete Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    RX SIGNAL PATH                           │
├─────────────────────────────────────────────────────────────┤

[RF Input] → [LNA] → [Mixer + LO] → [VGA] → [LPF]
                                                   ↓
                                            [ADC 245.76 MSPS]
                                                   ↓
        [HB1 2:1] → [HB2 2:1] → [HB3 2:1] → [FIR Optional]
        ↓            ↓           ↓
    122.88 MSPS  61.44 MSPS  30.72 MSPS
                                   ↓
                            [12/8-bit Conversion]
                                   ↓
                            [Clock Domain Crossing]
                            (rfic_clk → sys_clk)
                                   ↓
                            [To Host via PCIe]

├─────────────────────────────────────────────────────────────┤
│                    TX SIGNAL PATH                           │
├─────────────────────────────────────────────────────────────┤

[Host Input 30.72 MSPS]
        ↓
[Clock Domain Crossing]
(sys_clk → rfic_clk)
        ↓
[12/8-bit Conversion]
        ↓
[FIR Optional] → [HB3 2:1] → [HB2 2:1] → [HB1 2:1]
                              ↓            ↓
                          61.44 MSPS   122.88 MSPS
                                          ↓
                                    [DAC 245.76 MSPS]
                                          ↓
                    [VGA] → [Mixer + LO] → [TX LPF]
                                          ↓
                                    [RF Output]

└─────────────────────────────────────────────────────────────┘

AGC Path (Parallel):
[RX Samples] → [AGC Saturation Monitors]
               ├─ RX1_Low Counter
               ├─ RX1_High Counter
               ├─ RX2_Low Counter
               └─ RX2_High Counter

PRBS Test Path (Optional):
[PRBS Generator] ← [TX Mode] → [PHY] → [AD9361]
                                  ↓
                            [PHY] ← [AD9361] ← [PRBS Checker]

Test Signal Path:
[Tone Generator] → [File I/O] → [tone_check] → [Metrics]
```

### 8.2 Performance Characteristics

**Dynamic Range:**
- RX Noise Figure: 7-12 dB (frequency/gain dependent)
- RX P1dB: -10 dBm (LNA input)
- RX IIP3: 0 dBm (typical)
- TX Power: -2 to 8 dBm (without external PA)

**Bandwidth:**
- RF Bandwidth: 200 kHz - 56 MHz (programmable)
- Default: 18 MHz (TX and RX)

**Frequency Accuracy:**
- Clock Accuracy: ±100 ppm (crystal spec)
- Frequency Step: < 1 Hz (software programmable)

**Latency:**
- FPGA Processing: < 1 μs (DDR interface)
- AGC Attack: < 1 μs (fast attack mode)
- PLL Lock: ~5-10 ms typical

---

## 9. KEY FILES REFERENCE

| Component | File Location | Lines |
|-----------|--------------|-------|
| AGC Controller | `/litex_m2sdr/gateware/ad9361/agc.py` | 23-61 |
| PRBS Generator | `/litex_m2sdr/gateware/ad9361/prbs.py` | 14-31 |
| PRBS Checker | `/litex_m2sdr/gateware/ad9361/prbs.py` | 34-63 |
| PHY Interface | `/litex_m2sdr/gateware/ad9361/phy.py` | 53-366 |
| AD9361 Core | `/litex_m2sdr/gateware/ad9361/core.py` | 83-286 |
| Tone Generator | `/litex_m2sdr/software/user/tone_gen.py` | 25-50 |
| Tone Checker | `/litex_m2sdr/software/user/tone_check.py` | 29-69 |
| FM Radio App | `/litex_m2sdr/software/user/m2sdr_fm_radio.py` | 39-460 |
| RF Chain Doc | `/RF_SIGNAL_CHAIN_ANALYSIS.md` | 1-1435 |

---

## 10. ANALYSIS CONCLUSION

The LiteX-M2SDR implements a comprehensive signal processing pipeline with:

1. **Sophisticated Digital Filtering:** Multi-stage HB filters with optional FIR for flexible rate selection
2. **Robust Decimation/Interpolation:** 8:1 total scaling with programmable modes
3. **Seamless Sample Rate Conversion:** CDC modules with synchronization for clock domain crossing
4. **Integrated Mixing:** On-chip RF synthesis with frequency tuning < 1 Hz resolution
5. **Advanced AGC:** Multi-threaded automatic and manual gain control with saturation monitoring
6. **Built-In PRBS:** Pattern generation and checking for PHY interface validation
7. **Flexible Test Generation:** Configurable tone generation and analysis tools

**Architecture Highlights:**
- Full-duplex dual-channel operation (1R1T, 2R2T configurable)
- 12-bit ADC/DAC with optional 8-bit mode
- 30.72 MSPS default output (configurable up to 122.88 MSPS)
- Programmable bandwidth 200 kHz to 56 MHz
- Fast AGC with < 1 μs attack time
- Complete FPGA integration with clock domain crossing

---

**End of Analysis Document**
