# LiteX-M2SDR: Debug Infrastructure Quick Reference

## 1-Page Overview

### Debug Interfaces

| Interface | Technology | Speed | Protocol |
|-----------|-----------|-------|----------|
| **JTAG (JTAGBone)** | Xilinx JTAG | 20 MHz | CSR Register Access |
| **LiteScope Analyzer** | On-chip Logic Analyzer | 125 MHz | 7 Configurable Probes |

### LiteScope Probe Configurations

| Probe Name | Clock Domain | Depth | Signals |
|-----------|---|---|---|
| `--with-pcie-probe` | sys | 4096 | PCIe Reset, Refclk, LTSSM, Rate, Width |
| `--with-pcie-dma-probe` | sys | 1024 | DMA TX/RX Streams, PPS, Headers |
| `--with-si5351-i2c-probe` | sys | 4096 | I2C SCL/SDA, I2C Master, Sequencer FSM |
| `--with-eth-tx-probe` | sys | 1024 | Ethernet TX Stream |
| `--with-ad9361-spi-probe` | sys | 4096 | AD9361 SPI Bus (CS, CLK, MOSI, MISO) |
| `--with-ad9361-data-probe` | rfic | 4096 | RF TX/RX Streams, PRBS Status |

### Performance Counters

| Counter | Channels | Resolution | Access |
|---------|----------|------------|--------|
| **Clock Frequency** | 5 (sys, pcie, ad9361_ref, rfic, time_ref) | 64-bit | test/test_clks.py |
| **Temperature** | 1 (FPGA die) | 12-bit ADC | test/test_xadc.py |
| **Voltage** | 3 (VCCINT, VCCAUX, VCCBRAM) | 12-bit ADC | test/test_xadc.py |
| **AGC Saturation** | 4 (rx1_low, rx1_high, rx2_low, rx2_high) | 32-bit | test/test_agc.py |
| **PCIe LTSSM State** | 1 (History FIFO) | 6-bit states | test/test_pcie_ltssm.py |

### Unit Tests

| Test Script | Purpose | Key Parameters |
|-----------|---------|---|
| `test_agc.py` | AGC saturation counters | --agc {rx1_low, rx1_high, rx2_low, rx2_high} |
| `test_clks.py` | Clock frequency measurement | --num, --delay |
| `test_dashboard.py` | Interactive GUI monitoring | --host, --port, --csr-csv |
| `test_header.py` | TX/RX header inspection | --header, --loops |
| `test_time.py` | Hardware time synchronization | --set, --duration, --interval |
| `test_xadc.py` | Temperature & voltage monitoring | --host, --port |
| `test_pcie_ltssm.py` | PCIe link state transitions | --csr-csv, --port |

### Integration Testing

| Test | Purpose | Duration | Thresholds |
|------|---------|----------|-----------|
| PCIe Device | Device presence & link speed | Instant | Gen2 5.0 GT/s |
| Board Info | Health check (VCC, Temp, ID) | Instant | ±10% margin |
| VCXO Stability | Clock frequency variation | Variable | 20 PPM max |
| RF Init | RF configuration @ 6 rates | Variable | 2.5-61.44 MSPS |
| DMA Loopback | Bandwidth & error-free transfer | 2 seconds | 10 Gbps (M2) / 2.5 Gbps (BB) |
| RFIC Loopback | End-to-end RF loop with DMA | 2 seconds | 1.4 Gbps, 0 errors |

### Build Commands

```bash
# Build with PCIe probe for link debugging
python3 litex_m2sdr.py --with-pcie-probe --build

# Build with SI5351 I2C probe for clock debugging
python3 litex_m2sdr.py --with-si5351-i2c-probe --build

# Build with AD9361 data probe for RF debugging
python3 litex_m2sdr.py --with-ad9361-data-probe --build

# Load bitstream
python3 litex_m2sdr.py --load

# Rescan PCIe bus
python3 litex_m2sdr.py --rescan
```

### Test Workflows

#### Quick Board Health Check
```bash
cd litex_m2sdr/software/user
./m2sdr_util info              # Board info & voltages/temps
./m2sdr_rf -samplerate=30.72e6 # RF initialization
cd ../../test
./test_pcie_ltssm.py           # PCIe link status
```

#### Detailed Diagnostics
```bash
cd test
./test_clks.py --num 20 --delay 0.5     # 10 seconds of clock monitoring
./test_xadc.py                           # Temperature & voltage
./test_agc.py --num 10 --agc rx1_low     # AGC monitoring
./test_header.py --loops 32              # Header/timestamp inspection
./test_time.py --duration 10.0           # Time synchronization check
```

#### Real-time Monitoring (GUI)
```bash
cd test
./test_dashboard.py --host localhost --port 1234 --csr-csv ../test/csr.csv
# Interactive windows:
#   - CSR Registers (real-time values)
#   - Clock Frequencies (all 5 clocks)
#   - XADC Monitoring (temp, VCC with history)
#   - AGC Saturation (4 channels, configurable threshold)
#   - Time Generator (ns timestamp, datetime)
#   - Header Inspection (TX/RX headers & timestamps)
```

#### Automated Testing
```bash
python3 litex_m2sdr/software/autotest.py
# Tests: PCIe device, board info, VCXO, RF init, DMA loopback, RFIC loopback
# Colors: GREEN=PASS, RED=FAIL, BLUE=INFO
# Exit code = number of failed tests
```

### Software Build

```bash
cd litex_m2sdr/software
python3 build.py --interface litepcie
# Builds: Kernel driver, utilities (m2sdr_util, m2sdr_rf, etc), SoapySDR driver
```

### CSR Register Access Examples

```python
from litex import RemoteClient

bus = RemoteClient(csr_csv="test/csr.csv")
bus.open()

# Temperature monitoring
temp_c = bus.regs.xadc_temperature.read() * 503.975 / 4096 - 273.15
print(f"Temperature: {temp_c:.2f} °C")

# Clock measurement
bus.regs.clk_measurement_clk0_latch.write(1)  # Latch sys clock
clk0_count = bus.regs.clk_measurement_clk0_value.read()

# AGC control
bus.regs.ad9361_agc_count_rx1_low_control.write(0x0001)  # Enable RX1 low AGC
agc_count = bus.regs.ad9361_agc_count_rx1_low_status.read()

# Time synchronization
current_ns = bus.regs.time_gen_read_time.read()
bus.regs.time_gen_write_time.write(int(1e12))  # Set time
bus.regs.time_gen_control.write(0x100)  # Trigger write

bus.close()
```

### Key Performance Characteristics

- **JTAG Clock:** 20 MHz (CSR register access)
- **System Clock:** 125 MHz (configurable)
- **PCIe Speed:** Gen2 x4 = ~14 Gbps theoretical
- **Clock Measurement Resolution:** 64-bit counters
- **Temperature Range:** FPGA die temperature (Celsius)
- **DMA Throughput:** 10 Gbps target (M2 variant)
- **RFIC Sample Rate:** 2.5 - 61.44 MSPS (oversampling possible)

### Troubleshooting Reference

**PCIe Link Issues:**
1. Check device presence: `lspci -d 10ee:`
2. Verify link state: `./test/test_pcie_ltssm.py`
3. Check link speed: `cat /sys/bus/pci/devices/0000:XX:XX.0/current_link_speed`
4. Use LiteScope: `python3 litex_m2sdr.py --with-pcie-probe --build --load`

**Clock Issues:**
1. Measure all clocks: `./test/test_clks.py --num 20`
2. Debug SI5351 I2C: `python3 litex_m2sdr.py --with-si5351-i2c-probe --build --load`
3. Check time sync: `./test/test_time.py --duration 5.0`

**Thermal/Power Issues:**
1. Monitor voltages: `./test/test_xadc.py`
2. Check temperature trends: `./test/test_dashboard.py` (XADC plot)
3. Verify VCC margins: `cd user && ./m2sdr_util info`

**RF Issues:**
1. Test RF init: `./m2sdr_rf -samplerate=30.72e6`
2. Monitor AGC: `./test/test_agc.py --num 100 --agc rx1_low`
3. Capture RF data: `python3 litex_m2sdr.py --with-ad9361-data-probe --build --load`
4. DMA loopback test: `./m2sdr_util dma_test -t 2`

### File Locations Summary

```
/home/user/litex_m2sdr/
  litex_m2sdr.py                    # Main build script
  litex_m2sdr_platform.py           # Platform definition
  test/
    test_agc.py                     # AGC counter test
    test_clks.py                    # Clock measurement test
    test_dashboard.py               # GUI monitoring tool
    test_header.py                  # Header inspection test
    test_time.py                    # Time sync test
    test_xadc.py                    # Temperature/voltage test
    test_pcie_ltssm.py              # PCIe link state test
    csr.csv                         # CSR register definitions
    analyzer.csv                    # LiteScope analyzer config
  litex_m2sdr/gateware/
    measurement.py                  # Clock measurement module
    ad9361/agc.py                   # AGC saturation counters
  litex_m2sdr/software/
    autotest.py                     # Automated test suite
    build.py                        # Software build script
    user/
      m2sdr_util.c                  # Main utility program
      m2sdr_rf.c                    # RF configuration
```

---

**Last Updated:** 2025-11-17  
**Version:** 1.0 - Complete Debug Infrastructure Analysis
