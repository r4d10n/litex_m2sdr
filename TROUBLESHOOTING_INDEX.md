# LiteX-M2SDR Troubleshooting Documentation Index

## Overview

This index provides comprehensive navigation to all troubleshooting, diagnostic, and common issues documentation for the LiteX-M2SDR platform. The documentation covers failure modes, diagnostic procedures, log analysis, performance profiling, and recovery strategies.

---

## Main Troubleshooting Documents

### 1. **TROUBLESHOOTING_GUIDE.md** (747 lines)
**Location**: `/home/user/litex_m2sdr/TROUBLESHOOTING_GUIDE.md`

Comprehensive practical guide covering:
- **Section 1**: Common failure modes with root causes
  - PCIe link issues and recovery
  - DMA buffer overflow/underflow
  - RF initialization failures
  - Sample rate configuration problems
  - Thermal management issues

- **Section 2**: Diagnostic tools and procedures
  - Quick diagnosis sequence (5-10 minutes)
  - Built-in test tool inventory (7 tools)
  - Kernel driver diagnostics
  - DMA buffer status inspection
  - Network-based remote diagnostics

- **Section 3**: Log analysis
  - Error message patterns (critical/warning/info)
  - Expected log sequences
  - Timeout analysis

- **Section 4**: Performance profiling
  - Throughput measurement
  - CPU profiling
  - Latency measurement
  - Clock stability verification

- **Section 5**: Hardware vs. software issues
  - Diagnostic decision tree
  - Hardware failure indicators
  - Software/configuration issues
  - Distinction matrix

- **Section 6**: Known limitations
  - Maximum data rates
  - Platform-specific constraints
  - Variant differences
  - Software limitations

- **Section 7**: Workarounds and solutions
  - IOMMU configuration
  - DMA performance degradation
  - Clock synchronization issues
  - RF gain adjustments
  - Bitstream update/reload
  - SoapySDR detection issues

- **Section 8**: Critical hardware failure recovery
  - Complete system reset procedures
  - FPGA bitstream recovery

- **Section 9**: Performance tuning checklist

**Use This Document When**: You need practical, step-by-step troubleshooting procedures for specific issues

---

### 2. **TROUBLESHOOTING_ANALYSIS_SUMMARY.txt** (400+ lines)
**Location**: `/home/user/litex_m2sdr/TROUBLESHOOTING_ANALYSIS_SUMMARY.txt`

Executive analysis covering:
- **Section 1**: Common failure modes and statistics
  - Categorized by frequency (35% DMA issues, 25% RF, 20% PCIe, 10% thermal, 10% sample rate)
  - Root cause analysis
  - Key performance statistics

- **Section 2**: Diagnostic tools and procedures
  - 5-step quick diagnosis sequence
  - 7 built-in test tool inventory
  - Kernel debug interface details
  - DMA status inspection methods

- **Section 3**: Log analysis
  - Error message taxonomy
  - Expected log sequences
  - Timeout analysis (SI5351, AD9361, DMA)

- **Section 4**: Performance profiling
  - Throughput characteristics at 61.44 MSPS
  - CPU profiling (interrupt vs. polling modes)
  - Latency breakdown (TX 28-33ns, RX 51-54ns)
  - Clock stability expectations

- **Section 5**: Hardware vs. software issue identification
  - Diagnostic decision trees
  - Hardware failure indicators
  - Software/configuration issues
  - Distinction probability matrix

- **Section 6**: Known limitations
  - Data rate specifications
  - Platform constraints (Intel, RPi5, ARM, Windows/macOS)
  - Variant differences (M2 vs Baseboard)
  - Software limitations

- **Section 7**: Workarounds and solutions
- **Section 8**: Performance tuning checklist
- **Section 9**: Quick reference summary table

**Use This Document When**: You need a high-level analysis, statistics, or executive summary of the troubleshooting landscape

---

## Referenced Documentation

### Error Handling Architecture
**File**: `/home/user/litex_m2sdr/ERROR_HANDLING_ARCHITECTURE.md`

Deep technical documentation on:
- Hardware error detection (XADC, AGC, bus errors)
- Link error detection (PCIe LTSSM, AD9361)
- Data overflow/underflow detection
- Software error handling strategies
- Logging and diagnostics
- Recovery procedures
- Health monitoring

**Use This Document When**: You need to understand the underlying error handling mechanisms and architecture

---

### Debug Infrastructure Analysis
**File**: `/home/user/litex_m2sdr/DEBUG_INFRASTRUCTURE_ANALYSIS.md`

Comprehensive guide covering:
- JTAG debug interface (JTAGBone)
- LiteScope logic analyzer (7 configurable probes)
- Logging mechanisms (UART, hardware counters)
- Performance counters (clock measurement, temperature, AGC, LTSSM)
- Simulation capabilities
- Unit testing infrastructure (7 tests, GUI dashboard)
- Integration test framework
- Development workflow
- CSR register map for debugging

**Use This Document When**: You need to set up or use advanced debugging interfaces

---

### Performance Characteristics Analysis
**File**: `/home/user/litex_m2sdr/PERFORMANCE_CHARACTERISTICS_ANALYSIS.md`

Technical performance specifications:
- Maximum sample rates (61.44 MSPS standard, 122.88 MSPS oversampling)
- Throughput limitations and PCIe bandwidth constraints
- Latency analysis (hardware and system)
- CPU usage patterns
- PCIe bandwidth utilization
- Real-time performance guarantees
- Bottleneck identification
- Performance optimization strategies

**Use This Document When**: You need to understand performance limits or optimize for specific data rates

---

## Diagnostic Tools Reference

### Quick Diagnosis Tools
All located in `/home/user/litex_m2sdr/test/`

| Tool | Purpose | Command |
|------|---------|---------|
| test_pcie_ltssm.py | PCIe link state monitoring | `./test/test_pcie_ltssm.py` |
| test_xadc.py | Temperature/voltage monitoring | `./test/test_xadc.py` |
| test_clks.py | Clock frequency measurement | `./test/test_clks.py --num 10` |
| test_agc.py | RF signal saturation detection | `./test/test_agc.py --agc rx1_low` |
| test_header.py | TX/RX timestamp inspection | `./test/test_header.py --loops 16` |
| test_time.py | Hardware time synchronization | `./test/test_time.py --duration 5` |
| test_dashboard.py | GUI real-time monitoring | `./test/test_dashboard.py` |

### Kernel-Level Diagnostics

```bash
# Enable kernel debug output
sudo sh -c "echo 'module litepcie +p' > /sys/kernel/debug/dynamic_debug/control"

# Monitor DMA status
cat /proc/litepcie_dma0_reader_hw_count
cat /proc/litepcie_dma0_writer_hw_count

# Real-time kernel logs
dmesg -w
dmesg | grep -i "m2sdr\|litepcie\|error"
```

### User-Space Utilities

Located in `/home/user/litex_m2sdr/litex_m2sdr/software/user/`

```bash
./m2sdr_util info          # Board health check
./m2sdr_util dma_test -t 2 # DMA performance test
./m2sdr_rf -samplerate=30.72e6  # RF initialization test
```

---

## Common Failure Mode Quick Reference

### PCIe Link Issues
**Symptoms**: Device not detected by `lspci`, frequent resets
**Diagnostics**: `lspci -d 10ee:`, `test_pcie_ltssm.py`
**Recovery**: IOMMU=pt, pcie_aspm=off, pci=noaer
**Documentation**: See Troubleshooting Guide Section 1.1

### DMA Buffer Problems
**Symptoms**: "Reading too late, N buffers lost" in kernel logs
**Diagnostics**: CPU load check, DMA counter monitoring
**Recovery**: Reduce sample rate, pin threads, close applications
**Documentation**: See Troubleshooting Guide Section 1.2

### RF Initialization
**Symptoms**: "SI5351 I2C timeout" or "AD9361 initialization failed"
**Diagnostics**: `test_xadc.py`, `test_clks.py`, voltage verification
**Recovery**: Reset I2C, verify power supply, reload gateware
**Documentation**: See Troubleshooting Guide Section 1.3

### Thermal Issues
**Symptoms**: Temperature >80°C, automatic shutdown
**Diagnostics**: `test_xadc.py` temperature monitoring
**Recovery**: Add heatsink, reduce sample rate, improve airflow
**Documentation**: See Troubleshooting Guide Section 1.5

### Sample Rate Problems
**Symptoms**: Invalid sample rate errors, bandwidth exhaustion
**Diagnostics**: Verify 0.5-61.44 MSPS range, check PCIe lanes
**Recovery**: Use standard rates (2.5, 5.0, 10.0, 20.0, 30.72, 61.44 MSPS)
**Documentation**: See Troubleshooting Guide Section 1.4

---

## Performance Tuning Checklist

```markdown
Pre-Optimization
- [ ] ./m2sdr_util info
- [ ] ./test/test_xadc.py
- [ ] ./test/test_pcie_ltssm.py
- [ ] ./test/test_clks.py

Optimization
- [ ] CPU governor: performance
- [ ] Disable C-states
- [ ] Disable ASPM
- [ ] Pin DMA thread

Verification
- [ ] Re-run diagnostic tests
- [ ] Verify no regression
- [ ] Check temperatures
```

---

## Platform-Specific Issues

### Intel Systems
**Issue**: "Corrupted page table" kernel panic
**Solution**: Add `intel_iommu=off` to kernel cmdline

### Raspberry Pi 5
**Issue**: 32-bit DMA required
**Solution**: Enable `dtoverlay=pcie-32bit-dma-pi5`
**Reference**: `/home/user/litex_m2sdr/doc/hosts/raspberry-pi-5.md`

### ARM Systems (Jetson, OrangePI)
**Issue**: IOMMU not handling DMA
**Solution**: Add `arm-smmu.disable=1` to kernel cmdline
**Reference**: `/home/user/litex_m2sdr/doc/hosts/orangepi-5-max.md`

---

## Error Message Reference

**CRITICAL Errors** (stop operation):
- "Cannot enable device"
- "Could not map BAR0"
- "Failed to allocate DMA buffers"

**WARNING Errors** (degraded operation):
- "Reading too late, N buffers lost"
- "Writing too late, N buffers lost"
- "MSI timeout; falling back to polling"

**INFORMATIONAL** (expected):
- "AD936x Rev 2 successfully initialized"
- "PCIe Link Status: L0"
- "DMA buffers allocated"

See Error Message Taxonomy in TROUBLESHOOTING_ANALYSIS_SUMMARY.txt for complete list.

---

## Performance Specifications Summary

| Parameter | Value | Notes |
|-----------|-------|-------|
| Max Sample Rate | 61.44 MSPS | Fully validated |
| Oversampling Rate | 122.88 MSPS | Marginal PCIe headroom |
| Data Throughput | 368.64 MB/s | Per direction @ 61.44 MSPS |
| PCIe Utilization | 36.8% | Excellent headroom |
| TX Latency | 28-33 ns | Hardware only |
| RX Latency | 51-54 ns | Hardware only |
| System Latency | 11-105 µs | Including host |
| CPU Load | 0.4% | Interrupt mode @ 61.44 MSPS |
| Clock Stability | ±0.1 ppm | From AD9361 PLL |

---

## Document Navigation

```
TROUBLESHOOTING_INDEX.md (this file)
├── TROUBLESHOOTING_GUIDE.md (practical procedures)
├── TROUBLESHOOTING_ANALYSIS_SUMMARY.txt (executive analysis)
├── ERROR_HANDLING_ARCHITECTURE.md (technical deep-dive)
├── DEBUG_INFRASTRUCTURE_ANALYSIS.md (debug tools)
├── PERFORMANCE_CHARACTERISTICS_ANALYSIS.md (performance specs)
├── README.md (main project guide)
└── test/ (diagnostic tools)
    ├── test_pcie_ltssm.py
    ├── test_xadc.py
    ├── test_clks.py
    ├── test_agc.py
    ├── test_header.py
    ├── test_time.py
    └── test_dashboard.py
```

---

## Getting Help

1. **For Immediate Issues**: Start with Troubleshooting Guide (Section 1-2)
2. **For Performance Problems**: Consult Performance Tuning Checklist (Section 9)
3. **For Deep Technical Understanding**: Read Error Handling Architecture
4. **For Debug Setup**: Reference Debug Infrastructure Analysis
5. **For Platform-Specific Issues**: Check platform-specific documentation

---

**Generated**: November 17, 2025
**Status**: Complete
**Version**: 1.0

