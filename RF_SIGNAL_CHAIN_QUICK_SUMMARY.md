# RF Signal Chain - Quick Reference

## System Overview
- **RF Transceiver IC:** AD9361 (Analog Devices)
- **Local Oscillator:** SI5351 Programmable Clock Generator
- **FPGA Interface:** Xilinx 7-series (Dual Port Full Duplex LVDS)
- **Sample Rate:** 30.72 MSPS (default, up to 61.44 MSPS)
- **Data Format:** 12-bit I/Q (or 8-bit mode)

---

## 1. RX PATH (Antenna to Digital Samples)

### Signal Chain
```
RF Input → LNA (0-30 dB) → Mixer → VGA (0-46 dB) → 
Baseband LPF → ADC (245.76 MSPS, 12-bit) → 
Decimation (HB1/2/3: 8× reduction) → FIR Filter → 
FPGA PHY (LVDS/DDR) → 64-bit DMA Stream → Host
```

### Key Parameters
- **Frequency Range:** 70 MHz to 6 GHz
- **Gain:** 0 to 76 dB (combined LNA + VGA)
- **ADC Sampling:** 245.76 MSPS → decimated to 30.72 MSPS
- **Noise Figure:** 7-12 dB (frequency & gain dependent)
- **P1dB:** -10 dBm (LNA input)
- **IIP3:** 0 dBm (typical)

### Filtering
| Stage | Type | Function |
|-------|------|----------|
| **Analog LPF** | Programmable | 200 kHz - 56 MHz bandwidth |
| **HB1** | Half-Band 2:1 | 122.88 MSPS output |
| **HB2** | Half-Band 2:1 | 61.44 MSPS output |
| **HB3** | Half-Band 2:1 | 30.72 MSPS output |
| **FIR** | 64/128-tap | Spectral shaping (optional) |

---

## 2. TX PATH (Digital Samples to Antenna)

### Signal Chain
```
Host (64-bit) → DMA Stream → FPGA PHY (LVDS/DDR) → 
Interpolation (HB1/2/3: 8× expansion) → FIR Filter → 
DAC (245.76 MSPS, 12-bit) → Mixer → TX LPF → 
Power Stage → RF Output
```

### Key Parameters
- **Frequency Range:** 47 MHz to 6 GHz
- **Attenuation:** 0 to 89.75 dB (0.25 dB steps)
- **Output Power:** -2 to +8 dBm (without external PA)
- **DAC Sampling:** 245.76 MSPS
- **Phase Noise:** -105 dBc/Hz @ 1 kHz
- **EVM:** 1-2% RMS (QAM16)

### Filtering
| Stage | Type | Function |
|-------|------|----------|
| **FIR** | 64/128-tap | Pre-filter (optional) |
| **HB1** | Half-Band 2:1 | 122.88 MSPS |
| **HB2** | Half-Band 2:1 | 61.44 MSPS |
| **HB3** | Half-Band 2:1 | 30.72 MSPS |
| **Analog LPF** | Programmable | 200 kHz - 56 MHz |

---

## 3. GAIN CONTROL & AGC

### RX Gain Stages
```
LNA (0-30 dB) + VGA (0-46 dB) + Baseband (-6 dB fixed) = 0-76 dB total
```

### AGC Configuration (Default)
- **Mode:** Fast Attack (FAGC)
- **Attack Time:** < 1 μs
- **Release Time:** ~10-100 μs
- **Settling:** ~1 ms
- **Update Rate:** 1 ms intervals

### AGC Thresholds
| Parameter | Value | Purpose |
|-----------|-------|---------|
| ADC Large Overload | 58 | Heavy clipping detection |
| ADC Small Overload | 47 | Light clipping detection |
| LMT High Thresh | 800 | Mixer saturation upper limit |
| LMT Low Thresh | 704 | Mixer saturation lower limit |
| Inner High | 10 | AGC target (fast tracking) |
| Inner Low | 12 | AGC hysteresis |

### TX Gain Control
- **Default Attenuation:** 10 dB
- **Range:** -89 to 0 dB
- **Step:** 0.25 dB

---

## 4. FILTERING & DECIMATION/INTERPOLATION

### RX Filtering Strategy
1. **Post-Mixer LPF:** Programmable (200 kHz - 56 MHz)
2. **Decimation:** 245.76 MSPS → 122.88 → 61.44 → 30.72 MSPS
3. **FIR Filter:** 64-tap (default) or 128-tap optional
4. **Passband:** 42% of sample rate (12.9 MHz @ 30.72 MSPS)
5. **Stopband Attenuation:** > 85 dB

### TX Filtering Strategy
1. **FIR Filter:** Mirror of RX (optional)
2. **Interpolation:** 30.72 MSPS → 61.44 → 122.88 → 245.76 MSPS
3. **Post-DAC LPF:** Programmable (200 kHz - 56 MHz)
4. **ACLR @ ±5 MHz:** -40 dBc (typical)

---

## 5. FREQUENCY TUNING & LO GENERATION

### SI5351 Clock Generator
- **Input:** Internal 25 MHz XTAL (or external 10 MHz via uFL)
- **Outputs:**
  - CLK0: 38.4 MHz → AD9361 REFCLK
  - CLK1: 100 MHz → Time reference
  - CLK4: 38.4 MHz (duplicate)

### AD9361 RF PLL
| Parameter | Value |
|-----------|-------|
| Reference | 38.4 MHz (from SI5351) |
| Reference Divider | ÷4 → 9.6 MHz |
| VCO Range | 1.4 - 2.4 GHz |
| RX Frequency | 70 MHz - 6 GHz |
| TX Frequency | 47 MHz - 6 GHz |
| Lock Time | 5-10 ms |

### VCXO Tuning (Optional)
- **PWM Input:** W19 (LVCMOS33)
- **Adjustment Range:** ±50 ppm
- **Settling Time:** ~1 second

---

## 6. CALIBRATION PROCEDURES

### Automatic Calibrations
1. **TX BB Filter Calib:** Baseband filter optimization (~100 ms)
2. **RX Quad Calib:** I/Q balance correction (~100 ms)
3. **TX Quad Calib:** TX I/Q error correction (~100 ms)
4. **RSSI Calib:** Gain measurement accuracy (~1-2 sec)
5. **DC Offset:** Continuous adaptive removal

### Timing Calibration
```c
RX_CLK_DELAY = 2 taps    // Clock phase alignment
RX_DAT_DELAY = 3 taps    // Data phase alignment
TX_CLK_DELAY = 0 taps    // Feedback clock alignment
TX_DAT_DELAY = 5 taps    // TX data phase alignment
```

### Gain Calibration (RSSI)
- **Measurement Points:** 13+ points across 76 dB range
- **Measurement Duration:** ~1 second per point
- **Total Time:** ~13-20 seconds
- **Result:** Lookup table for RSSI vs. dB conversion

---

## 7. DYNAMIC RANGE & NOISE FIGURE

### System Noise Figure (@ 2 GHz)
| Gain Setting | NF | SNR |
|--------------|-----|-----|
| 0 dB (bypass) | 16-18 dB | Poor |
| 15 dB | 12 dB | Moderate |
| 30 dB (nominal) | 8 dB | Good |
| 45 dB | 7.5 dB | Excellent |
| 76 dB (max) | 7 dB | Excellent |

### Dynamic Range Summary
| Metric | Value | Notes |
|--------|-------|-------|
| **ADC SNR** | 71 dB | 12-bit quantization |
| **ADC SFDR** | 85 dB | Typical across band |
| **RX SFDR** | 70-100 dB | Input level dependent |
| **Sensitivity** | -130 dBm | @ 20 MHz BW (worst case) |
| **IP3** | 0 dBm | 2-tone, 1 MHz spacing |
| **Blocking** | ±50-500 MHz | Frequency dependent |

### Temperature Effects
- **Frequency Drift:** ±2 ppm/°C (PLL tuning)
- **Gain Drift:** ±0.05 dB/°C
- **NF Drift:** ±0.02 dB/°C
- **Operating Range:** -40°C to +85°C

---

## 8. CLOCK DOMAIN ARCHITECTURE

### Clock Domains
```
System Clock (sys_clk)
    ↓ (@ system frequency, e.g., 200 MHz)
    
    ├─ TX Path: sys_clk → CDC → rfic_clk
    └─ RX Path: rfic_clk → CDC → sys_clk

RFIC Clock (rfic_clk)
    ↓ (Recovered from AD9361 RX_CLK)
    
    ├─ Frequency: 122.88 MHz (@ 30.72 MSPS)
    ├─ Jitter: < 2.5 ps RMS
    └─ Used for: PHY logic, TX/RX timing
```

### Clock Domain Crossing
- **Implementation:** Gray-coded synchronizers
- **Synchronization:** Handshake on valid/ready signals
- **Data Transfer:** Atomic 64-bit transfers

---

## 9. FPGA PHYSICAL LAYER

### LVDS Interface (AD9361 ↔ FPGA)
| Signal | Type | Direction | Pins | Purpose |
|--------|------|-----------|------|---------|
| RX_CLK | LVDS | AD9361→FPGA | 1 pair | Data clock (122.88 MHz) |
| RX_FRAME | LVDS | AD9361→FPGA | 1 pair | Sample frame indicator |
| RX_D[5:0] | LVDS | AD9361→FPGA | 6 pairs | 12-bit I/Q data (DDR) |
| TX_CLK | LVDS | FPGA→AD9361 | 1 pair | Feedback clock (50% duty) |
| TX_FRAME | LVDS | FPGA→AD9361 | 1 pair | Sample frame indicator |
| TX_D[5:0] | LVDS | FPGA→AD9361 | 6 pairs | 12-bit I/Q data (DDR) |

### Data Format (12-bit I/Q per Sample)
```
1R1T Mode (Single RX/TX):
├─ Clock Edge 0: I[11:6]   (I MSBs)
├─ Clock Edge 1: Q[11:6]   (Q MSBs)
├─ Clock Edge 2: I[5:0]    (I LSBs)
└─ Clock Edge 3: Q[5:0]    (Q LSBs)

2R2T Mode (Dual RX/TX):
├─ Same as above for Channel 1
└─ Repeated for Channel 2 (edges 4-7)
```

---

## 10. KEY DESIGN FEATURES

### Strengths
- **Full-Duplex:** Simultaneous TX/RX on independent frequencies
- **Wide Tuning Range:** 47 MHz to 6 GHz
- **Flexible Sample Rates:** 30.72 MSPS default, up to 61.44 MSPS
- **Excellent AGC:** < 1 μs attack time
- **Low Phase Noise:** -105 dBc/Hz @ 1 kHz
- **Programmable Filtering:** 64-128 tap FIR filters
- **Clock Recovery:** No external oscillator required (clock from RX path)

### Considerations
- **Without External PA:** TX power limited to ~+8 dBm
- **ADC Noise Floor:** ~71 dB (12-bit)
- **Reference Accuracy:** ±100 ppm (crystal dependent)
- **Settling Time:** ~1 ms for AGC, ~5-10 ms for PLL lock
- **Jitter Sensitive:** Phase noise critical for wideband signals

---

## File Locations

| File | Purpose |
|------|---------|
| `/litex_m2sdr/gateware/ad9361/core.py` | Main RF IC controller |
| `/litex_m2sdr/gateware/ad9361/phy.py` | LVDS PHY interface |
| `/litex_m2sdr/gateware/ad9361/agc.py` | AGC saturation counter |
| `/litex_m2sdr/gateware/si5351.py` | Clock generator interface |
| `/litex_m2sdr/software/user/ad9361/ad9361.c` | AD9361 driver (7500+ lines) |
| `/litex_m2sdr/software/user/libm2sdr/m2sdr_config.h` | System configuration |

---

## Related Documents
- `AD9361_COMPREHENSIVE_ANALYSIS.md` - Detailed AD9361 architecture
- `SI5351_ANALYSIS.md` - Clock generator deep-dive
- `CLOCK_ARCHITECTURE_ANALYSIS.md` - System timing/clocking
- `AD9361_DATA_FLOW_DIAGRAMS.md` - Signal flow diagrams

