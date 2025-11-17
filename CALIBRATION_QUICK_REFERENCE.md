# AD9361 Calibration Procedures - Quick Reference Guide

## Calibration Types Summary

| Type | Register Bit | Location | Purpose | Timeout |
|------|--------------|----------|---------|---------|
| **BBDC** | 0x016[0] | ad9361.c:2941 | Baseband DC offset removal | 2.4s |
| **RFDC** | 0x016[1] | ad9361.c:2958 | RF DC offset removal (freq-dependent) | 24s |
| **RX_BB_TUNE** | 0x016[7] | ad9361.c:2717 | RX filter cutoff calibration | 2.4s |
| **TX_BB_TUNE** | 0x016[6] | ad9361.c:2774 | TX filter cutoff calibration | 2.4s |
| **RX_TIA** | N/A | ad9361.c:2659 | RX TIA capacitance tuning (analog) | N/A |
| **TX_SECONDARY** | 0x016[?] | ad9361.c:2810 | TX secondary filter tuning | 2.4s |
| **TX_QUAD** | 0x016[4] | ad9361.c:3061 | TX IQ imbalance calibration | 2.4s |
| **RX_QUAD_TRACK** | 0x018A | ad9361.c:3316 | RX IQ imbalance tracking | Continuous |
| **DCXO** | 0x292-294 | ad9361.c:3523 | Frequency accuracy adjustment | Immediate |
| **RSSI_GAIN** | 0x016[3] | ad9361.c:7372 | Gain table calibration | 2.4s |

---

## Initialization Sequence

```c
ad9361_init()
  │
  ├─ Force ENSM_STATE_ALERT
  │
  ├─ ad9361_bb_dc_offset_calib()           // BBDC_CAL
  │
  ├─ ad9361_rf_dc_offset_calib()           // RFDC_CAL
  │
  ├─ __ad9361_update_rf_bandwidth()
  │  ├─ ad9361_rx_bb_analog_filter_calib() // RX_BB_TUNE_CAL
  │  ├─ ad9361_tx_bb_analog_filter_calib() // TX_BB_TUNE_CAL
  │  ├─ ad9361_rx_tia_calib()
  │  └─ ad9361_tx_bb_second_filter_calib()
  │
  ├─ ad9361_tx_quad_calib()                // TX_QUAD_CAL
  │
  ├─ ad9361_tracking_control(true, true, true)
  │  └─ Enable DC and IQ tracking loops
  │
  └─ Restore previous state
```

---

## Key Functions

### DC Offset Correction

**BBDC (Baseband DC Offset):**
- Configuration: count=0x3F, shift=0xF, attenuation=1
- No frequency dependence
- Post-mixing DC removal

**RFDC (RF DC Offset):**
- Frequency-dependent:
  - ≤ 4 GHz: Low-band parameters
  - > 4 GHz: High-band parameters
- Longer timeout due to DAC settling
- Both RX channels or single channel

### IQ Imbalance Compensation

**RX Tracking (Continuous):**
```c
ad9361_tracking_control(phy, bbdc_track, rfdc_track, rxquad_track)
```
- ENABLE_PHASE_CORR: IQ phase correction
- ENABLE_GAIN_CORR: IQ amplitude correction
- FREE_RUN_MODE: Continuous operation
- Slow mode: 4x decimation (slower convergence)

**TX Quadrature (One-time):**
```c
ad9361_tx_quad_calib(phy, rx_bw/2, tx_bw/2, decimation)
```
- Uses NCO for precise frequency control
- Corrects both phase and gain imbalance
- Results stored in status register (convergence bits)

### Filter Tuning

**RX Baseband Filter:**
- Bandwidth range: 200 kHz - 28 MHz
- Calculation: target = 126906UL * (bw / 10kHz)
- Register: REG_RX_BBF_TUNE_DIVIDE

**TX Baseband Filter:**
- Bandwidth range: 625 kHz - 20 MHz
- Calculation: target = 145036 * (bw / 10kHz)
- Register: REG_TX_BBF_TUNE_DIVIDER

**RX TIA:**
- Bandwidth-dependent: 3MHz, 10MHz thresholds
- Capacitance-based algorithm
- Config registers: TIA1/TIA2 C_LSB/C_MSB

### Gain Calibration

**RSSI Gain Step:**
1. Select LO index based on frequency band
2. Configure measurement duration and settle time
3. Program LNA gain difference table
4. Execute calibration
5. Read LNA error (4 entries) + Mixer error (15 entries)
6. Write error tables back to device

---

## Frequency Accuracy (DCXO)

**Tuning Resolution:**
- Coarse: 6-bit (0-63)
- Fine: 13-bit (0-8191)

**Registers:**
```
0x292: DCXO_COARSE_TUNE [5:0]
0x293: DCXO_FINE_TUNE_LOW [7:3]
0x294: DCXO_FINE_TUNE_HIGH [7:0]
```

**Temperature Compensation:**
```
0x298: DCXO_TEMPCO_ADDR
  - Bit [7]: TEMPCO enable
  - Bit [6]: TEMPCO clock
  - Bits [5:0]: Coefficient address
```

---

## Runtime vs Factory Calibration

### Factory (Initialization)
- Forced ALERT state
- All DC offset calibrations
- All filter tunings
- TX quadrature calibration
- Charge pump calibration (optional)
- ~30-40 seconds total

### Runtime (Continuous)
- DC offset tracking (adaptive)
- RX IQ tracking (adaptive)
- Temperature compensation active
- No impact on data path

### On-Demand (Frequency/BW Change)
- Disable tracking → ALERT → Recalibrate → Enable tracking
- Filter re-tuning
- TX quadrature re-calibration
- ~5-10 seconds per change

---

## Error Handling

**Calibration Timeout:**
```c
ad9361_check_cal_done(phy, reg, mask, done_state)
{
    // Poll for ~2.4-24 seconds
    // Return 0 if successful
    // Return -ETIMEDOUT if failed
}
```

**Timeout Action:**
1. Device stays in ALERT state
2. Tracking loops disabled
3. Error logged via dev_err()
4. Caller must handle and retry

---

## Performance Notes

- **Total Init Time:** 30-40 seconds
- **Frequency Change:** 5-10 seconds
- **RFDC Timeout:** 10x longer than other calibrations
- **Continuous Tracking:** <1 µs per update (adaptive)

---

## Configuration Parameters

```c
// From AD9361_InitParam
dc_offset_tracking_update_event_mask      // Track enable mask
dc_offset_attenuation_high_range          // >4 GHz attenuation
dc_offset_attenuation_low_range           // ≤4 GHz attenuation
dc_offset_count_high_range                // >4 GHz count
dc_offset_count_low_range                 // ≤4 GHz count
qec_tracking_slow_mode_enable             // Slow mode (4x decimation)
dcxo_coarse_and_fine_tune[2]              // DCXO initial values
xo_disable_use_ext_refclk_enable          // External reference
```

---

## Implementation Files

- **Main Driver:** `/home/user/litex_m2sdr/litex_m2sdr/software/user/ad9361/ad9361.c`
- **API Header:** `/home/user/litex_m2sdr/litex_m2sdr/software/user/ad9361/ad9361_api.h`
- **Register Map:** `/home/user/litex_m2sdr/litex_m2sdr/software/user/ad9361/ad9361.h`
- **RF Control:** `/home/user/litex_m2sdr/litex_m2sdr/software/user/m2sdr_rf.c`

---

## Key Registers

| Register | Address | Purpose |
|----------|---------|---------|
| CALIBRATION_CTRL | 0x016 | Calibration trigger and status |
| DC_OFFSET_CONFIG2 | 0x18F | DC tracking enables |
| CALIBRATION_CONFIG_1 | 0x18A | QEC tracking configuration |
| CALIBRATION_CONFIG_2 | 0x18B | Phase correction K value |
| CALIBRATION_CONFIG_3 | 0x18C | Amplitude correction K value |
| RX_QUAD_GAIN2 | 0x16F | QEC decimation control |
| DCXO_COARSE_TUNE | 0x292 | Coarse frequency trim |
| DCXO_FINE_TUNE_LOW | 0x293 | Fine tuning LSBs |
| DCXO_FINE_TUNE_HIGH | 0x294 | Fine tuning MSBs |
| DCXO_TEMPCO_ADDR | 0x298 | Temperature coefficient address |

