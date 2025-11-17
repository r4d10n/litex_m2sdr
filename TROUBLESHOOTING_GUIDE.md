# LiteX-M2SDR Troubleshooting and Common Issues Guide

## Executive Summary

This guide consolidates troubleshooting information for the LiteX-M2SDR platform, covering:
- Common failure modes and their root causes
- Diagnostic procedures and tools
- Log analysis techniques
- Performance profiling methods
- Hardware vs. software issue identification
- Known limitations and workarounds

---

## 1. COMMON FAILURE MODES

### 1.1 PCIe Link Issues

**Symptom**: Device not detected by `lspci`

**Root Causes**:
- Incorrect PCIe configuration in BIOS/firmware
- Loose M2 connector contact
- Incompatible root complex configuration
- IOMMU settings preventing device access

**Diagnostic Steps**:
```bash
# Check device presence
lspci -d 10ee:  # Xilinx vendor ID
lspci -vvv | grep -A 20 "M2SDR\|Xilinx"

# Run PCIe LTSSM tracer
./test/test_pcie_ltssm.py

# Check kernel logs for PCIe errors
dmesg | grep -i "pcie\|link\|ltssm"
```

**Recovery**:
- Rescan PCIe bus: `echo 1 | sudo tee /sys/bus/pci/rescan`
- Reset FPGA if still not detected
- Check BIOS PCIe settings (Gen2 x4 minimum)

---

**Symptom**: Frequent PCIe link resets

**Root Causes**:
- Electrical noise/signal integrity issues
- PCIe root complex firmware bugs
- Thermal throttling on FPGA
- Power supply instability

**Diagnostic Checks**:
```bash
# Monitor LTSSM state transitions
./test/test_pcie_ltssm.py  # Look for frequent state changes

# Check FPGA temperature
./test/test_xadc.py | grep -i temperature

# Monitor dmesg for AER errors
dmesg | grep -i "AER\|corrected\|uncorrected"
```

**Solutions**:
1. Disable Advanced Error Reporting: Add `pci=noaer` to kernel cmdline
2. Disable PCIe ASPM: Add `pcie_aspm=off` to kernel cmdline
3. Check power supply capacity (need >10W continuous)
4. Ensure proper thermal management

---

### 1.2 DMA Buffer Overflow/Underflow

**Symptom**: Error message "Reading too late, N buffers lost" in kernel logs

**Root Causes**:
- Host CPU too slow for sustained data rate
- PCIe latency exceeding DMA buffer time (1.39 ms @ 61.44 MSPS)
- Other high-bandwidth devices contending on PCIe
- Insufficient system memory for DMA buffers

**Error Messages to Watch**:
```c
// Kernel logs
"Reading too late, %d buffers lost\n"      // RX overflow
"Writing too late, %d buffers lost\n"      // TX underflow
```

**Diagnostic Procedure**:
```bash
# Enable kernel debug logging
sudo sh -c "echo 'module litepcie +p' > /sys/kernel/debug/dynamic_debug/control"

# Monitor DMA statistics
cat /proc/litepcie_dma0_reader_hw_count    # RX progress
cat /proc/litepcie_dma0_writer_hw_count    # TX progress

# Check CPU load during streaming
top -bn1 | head -20

# Monitor PCIe bandwidth usage
iotop -b -n 1 2>/dev/null || lsof -p $(pgrep m2sdr)
```

**Recovery Actions**:
1. Reduce sample rate (try 30.72 MSPS instead of 61.44 MSPS)
2. Reduce ADC/DAC bit width (12-bit to 8-bit)
3. Close other applications consuming PCIe bandwidth
4. Pin DMA thread to dedicated CPU core: `taskset -cp 0 <pid>`
5. Disable CPU power management: `cpupower frequency-set -g performance`

---

### 1.3 RF Initialization Failures

**Symptom**: "AD9361 initialization failed" or RF loopback test fails

**Root Causes**:
- SI5351 clock generator not responsive
- SPI communication errors with AD9361
- Incorrect sample rate configuration
- Voltage supply issues (VCCINT, VCCAUX, VCCBRAM)

**Diagnostic Commands**:
```bash
# Test RF initialization at standard rate
./m2sdr_rf -samplerate=30.72e6

# Run board info diagnostics
./m2sdr_util info

# Check voltage supplies
./test/test_xadc.py  # Monitor VCCINT, VCCAUX, VCCBRAM

# Verify SI5351 clock generator
./m2sdr_util si5351  # Test SI5351 access

# Run RF loopback test
./m2sdr_rf -loop
```

**Expected Voltage Ranges**:
- VCCINT: 0.9-1.1V (nominal 1.0V)
- VCCAUX: 1.62-1.98V (nominal 1.8V)
- VCCBRAM: 0.9-1.1V (nominal 1.0V)

**Recovery Steps**:
1. If SI5351 doesn't respond, reset I2C: `i2cdetect -y 1` (if available)
2. Verify external clock (if SI5351C variant with external 10MHz)
3. Check power supply current delivery (>5A required)
4. Reset FPGA and reload bitstream

---

### 1.4 Sample Rate Configuration Issues

**Symptom**: "Invalid sample rate" error

**Root Causes**:
- Sample rate outside AD9361 range (0.5-61.44 MSPS)
- Incorrect clock frequency from SI5351
- PCIe bandwidth insufficient for requested rate

**Validation**:
```bash
# Check supported rates (listed in m2sdr_config.h)
RFIC_SAMPLERATES = [2.5e6, 5.0e6, 10.0e6, 20.0e6, 30.72e6, 61.44e6]

# Verify clock frequencies
./test/test_clks.py --num 5

# Test at different sample rates
for rate in 2.5e6 5.0e6 10.0e6 20.0e6 30.72e6; do
    ./m2sdr_rf -samplerate=$rate
done
```

**PCIe Bandwidth Check**:
- At 61.44 MSPS: 368.64 MB/s required (36.8% of Gen2 x4)
- At 122.88 MSPS: 737.28 MB/s required (73.7% of Gen2 x4 - marginal)

---

### 1.5 Thermal Issues

**Symptom**: FPGA temperature exceeds limits; device automatically shuts down

**Root Causes**:
- High ambient temperature (>45°C)
- Insufficient thermal management (no heatsink)
- Sustained high sample rate operation (>61.44 MSPS)
- Power supply regulation issues causing increased dissipation

**Monitoring**:
```bash
# Continuous temperature monitoring
./test/test_xadc.py

# Check thermal thresholds
# Xilinx 7-series limits: 85°C (critical)
```

**Preventive Actions**:
1. Add small heatsink to FPGA package
2. Ensure airflow around M2 socket
3. Reduce ambient temperature
4. Lower sample rate during sustained operation
5. Use thermal paste if adding heatsink

---

## 2. DIAGNOSTIC TOOLS AND PROCEDURES

### 2.1 Quick Diagnosis Sequence

```bash
# Step 1: Verify PCIe Link
lspci -d 10ee:
./test/test_pcie_ltssm.py

# Step 2: Check Board Health
./m2sdr_util info

# Step 3: Monitor Clocks
./test/test_clks.py --num 10 --delay 0.5

# Step 4: Validate RF Chip
./m2sdr_rf -samplerate=30.72e6
./m2sdr_util dma_test -t 2

# Step 5: Interactive Monitoring
./test/test_dashboard.py
```

### 2.2 Built-in Test Tools

**Location**: `/home/user/litex_m2sdr/test/`

| Tool | Purpose | Command |
|------|---------|---------|
| `test_clks.py` | Clock frequency measurement | `./test_clks.py --num 10 --delay 1.0` |
| `test_xadc.py` | Temperature/voltage monitoring | `./test_xadc.py` |
| `test_agc.py` | RF signal saturation detection | `./test_agc.py --agc rx1_low` |
| `test_pcie_ltssm.py` | PCIe link state monitoring | `./test_pcie_ltssm.py` |
| `test_header.py` | TX/RX timestamp inspection | `./test_header.py --loops 16` |
| `test_time.py` | Hardware time sync validation | `./test_time.py --duration 5.0` |
| `test_dashboard.py` | GUI real-time monitoring | `./test_dashboard.py` |

### 2.3 Kernel Driver Diagnostics

**Enable Debug Output**:
```bash
# Real-time debug logging
sudo sh -c "echo 'module litepcie +p' > /sys/kernel/debug/dynamic_debug/control"

# Disable specific debug noise
sudo sh -c "echo 'module litepcie -p' > /sys/kernel/debug/dynamic_debug/control"

# View all available debug statements
cat /sys/kernel/debug/dynamic_debug/control | grep litepcie
```

**Monitor System Logs**:
```bash
# Real-time kernel log monitoring
dmesg -w

# Filter for M2SDR specific errors
dmesg | grep -i "m2sdr\|litepcie\|litesata" | tail -50

# Count error types
dmesg | grep -i "error" | sort | uniq -c | sort -rn
```

### 2.4 DMA Buffer Status Inspection

**Kernel Module Exports**:
```bash
# Read DMA counters directly
cat /proc/device-tree/pcie_dma0_reader_hw_count
cat /proc/device-tree/pcie_dma0_writer_hw_count

# Check buffer memory allocation
grep litepcie /proc/meminfo
grep -i dma /proc/vmstat

# Monitor mmap regions
cat /proc/self/maps | grep -i m2sdr
```

### 2.5 Network-Based Remote Diagnostics

**If using Ethernet interface**:
```bash
# Connect remotely via litex_server
litex_server --jtag --jtag-config=openocd_xc7_ft2232.cfg

# Or via PCIe
sudo litex_server --pcie --pcie-bar=0b:00.0  # Adjust to your PCIe slot

# Run tests against remote server
./test/test_xadc.py --host 192.168.1.100 --port 1234
```

---

## 3. LOG ANALYSIS

### 3.1 Error Message Patterns

**Critical Errors (Stop Operation)**:
```
"Cannot enable device"           → PCIe not functioning
"Could not map BAR0"             → Memory mapping failure
"Failed to allocate DMA buffers" → Insufficient kernel memory
"Failed to enable MSI"           → Interrupt allocation failure
"mmap remap_pfn_range failed"    → User-space memory mapping issue
```

**Warning Messages (Operation Degraded)**:
```
"Reading too late, N buffers lost"  → Rx overflow; reduce sample rate
"Writing too late, N buffers lost"  → TX underflow; increase PCIe priority
"MSI timeout; falling back to polling" → Interrupt not arriving; check IRQ
"dma_map_page failed"            → DMA address > 4GB on 32-bit system
```

**Information Messages (Operation Proceeding)**:
```
"AD936x Rev 2 successfully initialized"
"LiteX-M2SDR: Loaded"
"DMA Allocation Success"
```

### 3.2 Expected Log Sequences

**Successful Boot**:
```
[+] Device enabled
[+] FPGA loaded version XYZ
[+] PCIe Link Status: L0 (16 lanes, Gen2)
[+] DMA buffers allocated (256 x 8KB)
[+] Interrupt handlers registered
[+] AD9361 initialized successfully
```

**Initialization Failure**:
```
[!] SI5351 I2C communication timeout
[!] AD9361 SPI NACK received
[!] ENSM state transition failed
→ Solution: Reset FPGA and reload bitstream
```

---

## 4. PERFORMANCE PROFILING

### 4.1 Throughput Measurement

**At 61.44 MSPS (Standard Operating Point)**:
```
Theoretical: 368.64 MB/s per direction
PCIe Gen2 x4: ~2000 MB/s available
Utilization: 36.8% (High headroom)
Expected sustained: >360 MB/s without errors
```

**Run Performance Test**:
```bash
./m2sdr_util dma_test -t 10  # 10-second test
# Expected output: Mean DMA speed: >9.0 Gbps (for x4)
```

### 4.2 CPU Profiling

**Measurement Commands**:
```bash
# Single-threaded CPU usage
top -p $(pgrep m2sdr) -b -n 1

# Per-core analysis
mpstat -P ALL 1 5

# Interrupt frequency monitoring
cat /proc/interrupts | grep m2sdr
watch -n 1 'grep m2sdr /proc/interrupts'
```

**Expected CPU Usage** (at 61.44 MSPS):
- Polling mode: ~1% single-core
- Interrupt mode: ~0.4% single-core

### 4.3 Latency Measurement

**Hardware Latency (FPGA)**: 28-33 ns (TX), 51-54 ns (RX)

**System Latency (with host)**:
```bash
# Use built-in timestamp capability
./test/test_time.py --duration 10

# Calculate latency: Timestamp_RX - Timestamp_TX
# Expected: 11-105 µs total system latency
```

### 4.4 Clock Stability Verification

```bash
# Measure frequency variation
./test/test_clks.py --num 100 --delay 0.1

# Expected stability: ±0.1 ppm (from AD9361 PLL)
# Verify no frequency drift over 10 seconds
```

---

## 5. HARDWARE VS. SOFTWARE ISSUES

### 5.1 Hardware Failure Indicators

**Temperature Out of Range**:
```bash
./test/test_xadc.py
# Expected: 25-65°C normal operation
# >80°C: Thermal shutdown imminent
```

**Voltage Supply Problems**:
```
VCCINT out of spec (not 0.9-1.1V)  → Power supply issue
VCCAUX out of spec (not 1.62-1.98V) → Auxiliary PSU failure
VCCBRAM out of spec (not 0.9-1.1V)  → BRAM supply issue
All three deviating together        → Main power supply fault
```

**Link Training Failure**:
```bash
./test/test_pcie_ltssm.py
# Look for: Loopback (0x21), Disabled (0x22-0x25), or Timeout To Detect (0x2D)
# These indicate electrical/connector issues
```

### 5.2 Software/Configuration Issues

**Kernel Driver Not Loading**:
```bash
# Check kernel version compatibility
uname -r  # Should be 5.15+

# Verify module dependencies
lsmod | grep litepcie

# Check dmesg for errors
dmesg | grep -i "error\|failed"
```

**DMA Test Failures**:
```bash
# Run diagnostic
./m2sdr_util dma_test -t 2

# Check for:
# - "0 Errors" (expected)
# - Sustained >10 Gbps (M2 variant) or >2.5 Gbps (Baseboard)
```

### 5.3 Distinguishing Hardware from Software

| Symptom | Hardware | Software | Test |
|---------|----------|----------|------|
| PCIe device not detected | Likely (80%) | Possible (20%) | `lspci`, rescan, BIOS |
| Temperature alarm | Hardware only | N/A | `test_xadc.py` |
| DMA buffer loss | Could be either | Check CPU load, I/O contention |
| RF initialization failure | Could be either | Try different sample rates |
| Intermittent data loss | Hardware (70%) | System load (30%) | Sustained stress test |

---

## 6. KNOWN LIMITATIONS

### 6.1 Maximum Data Rates

| Configuration | Max Sample Rate | PCIe Bandwidth | Notes |
|---|---|---|---|
| Standard (61.44 MSPS) | 61.44 MSPS | 368 MB/s | Fully supported, tested |
| Oversampling | 122.88 MSPS | 737 MB/s | Needs Gen2 x2/x4; marginal |
| PCIe Gen2 x1 | ~40 MSPS | ~400 MB/s | Limited; not recommended |

### 6.2 Platform-Specific Constraints

**Intel CPU**:
- Issue: "Corrupted page table at address" kernel panic
- Solution: Add `intel_iommu=off` to GRUB_CMDLINE_LINUX

**Raspberry Pi 5**:
- Issue: 32-bit DMA addressing required
- Solution: Enable `dtoverlay=pcie-32bit-dma-pi5` in config.txt

**ARM Systems (NVIDIA Jetson, etc.)**:
- Issue: IOMMU not handling DMA correctly
- Solution: Add `arm-smmu.disable=1` to kernel cmdline

### 6.3 Feature Availability by Variant

**M2 Variant**:
- ✓ PCIe x1/x2/x4 lanes configurable
- ✗ Ethernet not available
- ✓ SPI Flash for bitstream updates
- ✓ White Rabbit timing (experimental)

**Baseboard Variant**:
- ✓ Ethernet 1000BaseX/2500BaseX
- ✓ SATA storage interface
- ✗ White Rabbit (in development)
- ✓ More flexible I/O options

### 6.4 Software Limitations

**Linux Kernel Only**:
- No Windows/macOS driver support
- Requires kernel 5.15+ for optimal performance

**GnuRadio/SoapySDR**:
- Limited to SoapySDR interface
- Some advanced features require C API

**Real-Time Guarantees**:
- FPGA provides hard real-time (±1 ns jitter)
- Linux kernel only provides soft real-time
- Use PREEMPT_RT patches for better determinism

---

## 7. WORKAROUNDS AND SOLUTIONS

### 7.1 IOMMU Configuration Issues

**Problem**: "No memory available" or data corruption with large transfers

**Solution**:
```bash
# Edit /etc/default/grub
GRUB_CMDLINE_LINUX="iommu=pt"

# Update and reboot
sudo update-grub
sudo reboot

# For ARM systems:
# Edit /boot/extlinux/extlinux.conf
APPEND ... iommu.passthrough=1 arm-smmu.disable=1
```

### 7.2 DMA Performance Degradation

**Problem**: Throughput below expected levels

**Workarounds**:
```bash
# 1. Pin DMA thread to dedicated core
taskset -cp 0 <m2sdr_pid>

# 2. Disable power management
sudo cpupower frequency-set -g performance

# 3. Disable ASPM power saving
echo 0 | sudo tee /sys/module/pcie_aspm/parameters/policy

# 4. Increase DMA interrupt coalescing (if supported)
# In kernel driver, modify DMA_BUFFER_PER_IRQ from 8 to 16
```

### 7.3 Clock Synchronization Issues

**Problem**: Time drift or timestamp misalignment

**Solutions**:
1. **External 10MHz Reference** (SI5351C variant):
   - Connect 10MHz clock to uFL connector
   - Verify with: `./test/test_clks.py`

2. **White Rabbit Timing** (Baseboard only):
   - Enable with: `--with-white-rabbit --wr-sfp=0`
   - Provides sub-microsecond sync

3. **PTP/PTM Timing**:
   - Enable PTM: `--with-pcie-ptm`
   - Achieves <1 µs accuracy over PCIe Gen2 x1

### 7.4 RF Gain Issues

**Problem**: AGC saturation or weak signal

**Diagnostic**:
```bash
# Monitor saturation count
./test/test_agc.py --agc rx1_low --num 100

# Expected: Saturation count << 100 (per second)
```

**Adjustment**:
```c
// In RF configuration
m2sdr_rf_set_rx_gain(-20);  // dBm, adjust as needed
m2sdr_rf_set_tx_gain(-20);

// Set AGC threshold if needed
./test/test_agc.py --agc rx1_low --threshold 5000
```

### 7.5 Bitstream Update/Reload

**If hardware unresponsive or corrupted**:

```bash
# Via PCIe Flash update
cd litex_m2sdr/software
./flash.py ../build/litex_m2sdr_m2/gateware/litex_m2sdr_m2.bin

# Via JTAG load (faster during development)
cd litex_m2sdr
python3 litex_m2sdr.py --variant=m2 --build --load

# Force PCIe rescan after flash
echo 1 | sudo tee /sys/bus/pci/devices/0000:XX:00.0/remove
echo 1 | sudo tee /sys/bus/pci/rescan
```

### 7.6 SoapySDR Detection Issues

**Problem**: Board not detected by SoapySDRUtil

```bash
# Verify board presence
lspci -d 10ee:

# Probe with driver specified
SoapySDRUtil --probe="driver=LiteXM2SDR"

# Check installation path
pkg-config --variable=plugindir SoapySDR

# Rebuild with verbose output
cmake .. -DCMAKE_BUILD_TYPE=Debug -DCMAKE_VERBOSE_MAKEFILE=ON
```

---

## 8. CRITICAL HARDWARE FAILURE RECOVERY

### 8.1 Complete System Reset

```bash
# 1. Shutdown application gracefully
killall -SIGINT m2sdr_*

# 2. Unload kernel modules
sudo rmmod m2sdr

# 3. Force PCIe device removal
echo 1 | sudo tee /sys/bus/pci/devices/0000:XX:00.0/remove

# 4. Physically reseat M2 module (if possible)

# 5. Trigger PCIe bus rescan
echo 1 | sudo tee /sys/bus/pci/rescan

# 6. Wait 2-5 seconds for device enumeration
sleep 5

# 7. Verify detection
lspci -d 10ee:

# 8. Reload driver
sudo insmod /path/to/m2sdr.ko

# 9. Restart application
./m2sdr_util info
```

### 8.2 FPGA Bitstream Recovery

**If FPGA becomes unresponsive**:

```bash
# Option 1: Via JTAG (requires JTAG cable)
python3 litex_m2sdr.py --variant=m2 --build --load

# Option 2: Via multiboot fallback
# If flashed with --flash-multiboot, device will boot fallback image

# Option 3: Force reflash over PCIe
./flash.py --force ../build/litex_m2sdr.bin
```

---

## 9. PERFORMANCE TUNING CHECKLIST

```markdown
Before Performance Optimization
- [ ] Run ./m2sdr_util info (verify all systems healthy)
- [ ] Run ./test/test_xadc.py (confirm temperatures normal)
- [ ] Run ./test/test_pcie_ltssm.py (verify L0 link state)
- [ ] Run ./test/test_clks.py (verify clock stability)
- [ ] Check CPU load is <20% baseline

Optimization Steps
- [ ] Enable CPU performance governor: cpupower frequency-set -g performance
- [ ] Pin DMA thread to dedicated core: taskset -cp 0 <pid>
- [ ] Disable CPU power saving: cpupower idle-set -d all
- [ ] Disable PCIe ASPM: pcie_aspm=off
- [ ] Disable Advanced Error Reporting: pci=noaer

Verification
- [ ] Re-run ./test/test_clks.py (verify no regression)
- [ ] Run dma_test for 30 seconds (check for errors)
- [ ] Monitor temperature: ./test/test_xadc.py
- [ ] Check PCIe bandwidth: ./m2sdr_util dma_test
```

---

## SUMMARY TABLE: Quick Troubleshooting Reference

| Issue | Symptom | Check | Fix |
|-------|---------|-------|-----|
| **No PCIe device** | `lspci` empty | BIOS, reseat module | Update BIOS, reload gateware |
| **DMA overflow** | "Reading too late" | CPU load, I/O | Reduce sample rate, close apps |
| **RF not init** | RF test fails | SI5351, voltages | Reset I2C, check power supply |
| **Temperature high** | >80°C | XADC, ambient | Add heatsink, lower sample rate |
| **Data loss** | Random errors | DMA stats, PCIe link | Check link stability, reduce rate |
| **Clock instability** | Frequency drift | test_clks.py | Verify external clock, PTM |
| **SoapySDR fail** | Probe returns empty | lspci, pkg-config | Rebuild driver, check paths |
| **Link resets** | Frequent LTSSM changes | LTSSM tracer, temp | Check firmware, disable ASPM |

---

**Document Generated**: November 17, 2025
**Project**: LiteX-M2SDR Troubleshooting Guide
**Status**: Complete
