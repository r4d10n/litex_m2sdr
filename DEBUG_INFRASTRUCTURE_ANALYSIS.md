# LiteX-M2SDR: Debugging and Development Infrastructure Analysis

## Executive Summary

LiteX-M2SDR provides a comprehensive debugging and development infrastructure based on LiteX frameworks with multiple layers of instrumentation, monitoring, and testing capabilities. The infrastructure leverages industry-standard tools (Vivado JTAG, LiteScope logic analyzer) combined with custom Python testing and automation frameworks.

---

## 1. DEBUG INTERFACES

### 1.1 JTAG Interface (JTAGBone)

**Implementation:** `/home/user/litex_m2sdr/litex_m2sdr.py` (lines 300-305)

```python
if with_jtagbone:
    self.add_jtagbone()
    platform.add_period_constraint(self.jtagbone.phy.cd_jtag.clk, 1e9/20e6)
    platform.add_false_path_constraints(self.jtagbone.phy.cd_jtag.clk, self.crg.cd_sys.clk)
```

**Capabilities:**
- JTAG-based bridge for host <-> FPGA communication
- 20MHz JTAG clock domain with proper CDC (Clock Domain Crossing) constraints
- Enabled by default in SoC initialization
- Provides remote register/memory access without PCIe dependency
- Used as fallback communication when PCIe unavailable

**CSR Map Integration:**
- Maps to CSR address 0 (control signals)
- Seamlessly integrated with LiteX remote client framework
- Supports both read and write operations to all CSR registers

---

### 1.2 LiteScope Logic Analyzer

**Implementation:** `/home/user/litex_m2sdr/litex_m2sdr.py` (lines 727-844)

LiteScope provides hardware-based logic analysis with 7 specialized probe configurations:

#### 1.2.1 PCIe Probe
**Location:** `add_pcie_probe()` method (lines 730-752)

**Signals Monitored:**
- PCIe Reset (pcie_rst_n)
- PCIe Reference Clock (pcie_refclk)
- PCIe Clock Counter (16-bit, increments on pcie clock)
- Link Status Fields:
  - Rate (PCIe generation: Gen1/Gen2/Gen3)
  - Width (x1/x2/x4 lane count)
  - LTSSM State (detailed link state machine state)

**Default Depth:** 4096 samples
**Clock Domain:** sys
**Output:** `test/analyzer.csv`

**Use Cases:**
- Monitor PCIe link negotiation and status
- Troubleshoot link failures
- Verify PCIe speed/width configuration

#### 1.2.2 PCIe DMA Probe
**Location:** `add_pcie_dma_probe()` method (lines 765-780)

**Signals Monitored:**
- PPS (Pulse Per Second) generator output
- DMA RX Stream (pcie_dma0.sink)
- DMA TX Stream (pcie_dma0.source)
- DMA Synchronizer status
- RX/TX Header Reset signals

**Default Depth:** 1024 samples
**Clock Domain:** sys

**Use Cases:**
- Monitor DMA data flow
- Detect data loss or synchronization errors
- Validate PPS timing alignment

#### 1.2.3 SI5351 I2C Probe
**Location:** `add_si5351_i2c_probe()` method (lines 783-808)

**Signals Monitored:**
- I2C SCL (clock output and output enable)
- I2C SDA (data output/input and output enable)
- I2C Master stream (source and sink)
- I2C Sequencer FSM state
- Sequencer done signal
- Sequencer bus transactions

**Default Depth:** 4096 samples
**Clock Domain:** sys

**Use Cases:**
- Debug SI5351 clock generator I2C configuration
- Monitor sequencer state transitions
- Verify I2C protocol compliance

#### 1.2.4 Ethernet TX Probe
**Location:** `add_eth_tx_probe()` method (lines 811-821)

**Signals Monitored:**
- Ethernet TX stream endpoint

**Default Depth:** 1024 samples
**Clock Domain:** sys

#### 1.2.5 AD9361 SPI Probe
**Location:** `add_ad9361_spi_probe()` method (lines 824-831)

**Signals Monitored:**
- Complete AD9361 SPI bus (CS, CLK, MOSI, MISO)

**Default Depth:** 4096 samples
**Clock Domain:** sys

#### 1.2.6 AD9361 Data Probe
**Location:** `add_ad96361_data_probe()` method (lines 833-844)

**Signals Monitored:**
- AD9361 PHY TX sink (TX data path)
- AD9361 PHY RX source (RX data path)
- PRBS RX synchronization status

**Default Depth:** 4096 samples
**Clock Domain:** rfic (RFIC-specific clock domain for high-speed capture)

**Use Cases:**
- Monitor RF I/Q sample data
- Verify PRBS test patterns
- Debug RX/TX sample alignment

---

## 2. LOGGING MECHANISMS

### 2.1 Console/UART Logging

**Implementation:** LiteX standard UART CSR interface

**Available Logging Points:**
- `ctrl` CSR: Control/reset signals
- `identifier_mem`: Board identification string
- `ctrl_reset`: System reset control

**Message Types:**
- Build-time console output (through board identifier)
- JTAG/UART bridge messages
- Vivado synthesis/implementation logs

### 2.2 Hardware Counters and Status

**Time Generator Logging** (`test/test_time.py`):
```python
class TimeDriver:
    def read_ns(self):
        """Read current time in nanoseconds"""
        # Pulse read trigger (Bit1)
        ctrl = self._get_reg("control").read()
        self._get_reg("control").write(ctrl | 0b10)
        self._get_reg("control").write(ctrl & ~0b10)
        return self._get_reg("read_time").read()
```

**AGC Saturation Logging** (`test/test_agc.py`):
```python
class AGCDriver:
    def read_count(self):
        """Read the saturation count from the status register"""
        return self.status.read()
```

### 2.3 Python-based Logging (Remote Client)

**Framework:** LiteX RemoteClient
**Implementation:** All test scripts use Python logging via stdout

**Logged Information:**
- Clock frequencies (MHz)
- AGC saturation counts
- Temperature readings (°C)
- Voltage measurements (V)
- PCIe LTSSM state transitions
- Time synchronization status

---

## 3. PERFORMANCE COUNTERS

### 3.1 Clock Frequency Measurement Module

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/measurement.py`

**Architecture:**
```python
class MultiClkMeasurement(LiteXModule):
    def __init__(self, clks, with_csr=True, with_latch_all=True):
        # Clock Measurement Modules
        self.clk_modules = {}
        for name, clk in clks.items():
            self.clk_modules[name] = ClkMeasurement(clk, with_csr=with_csr)
```

**Measured Clocks (5 total):**
1. **clk0:** System Clock (125 MHz nominal)
2. **clk1:** PCIe Reference Clock
3. **clk2:** AD9361 Reference Clock (SI5351 CLK0)
4. **clk3:** AD9361 Data Clock (RFIC clock)
5. **clk4:** Time Reference Clock (SI5351 CLK1, 100 MHz nominal)

**Measurement Mechanism:**
- Free-running 64-bit counter per clock
- Latched counter capture via CSR write
- CDC synchronization for cross-domain measurement
- Resolution: Counter counts per sampling interval

**Python Interface** (`test/test_clks.py`):
```python
class ClkDriver:
    def update(self):
        """Latch and read a new counter value, computes frequency"""
        self.latch()
        current_value = self.read()
        current_time = time.time()
        elapsed = current_time - self.prev_time
        delta = current_value - self.prev_value
        frequency = delta / (elapsed * 1e6)  # Convert to MHz
        return frequency
```

**Usage:**
```bash
./test/test_clks.py --num 10 --delay 1.0
# Output: Measures each clock at 1-second intervals, 10 times
```

### 3.2 Temperature and Voltage Monitoring

**XADC Module** (`test/test_xadc.py`):

**Monitored Parameters:**
- **Temperature:** Xilinx 7-series FPGA die temperature
  - Conversion: `raw * 503.975 / 4096 - 273.15` °C
- **VCCINT:** Internal core voltage (nominal 1.0V)
  - Conversion: `raw * 3 / 4096` V
- **VCCAUX:** Auxiliary voltage (nominal 1.8V)
  - Conversion: `raw * 3 / 4096` V
- **VCCBRAM:** Block RAM voltage (nominal 1.0V)
  - Conversion: `raw * 3 / 4096` V

**Acceptable Ranges:**
- VCCINT: 0.9V - 1.1V (±10%)
- VCCAUX: 1.62V - 1.98V (±10%)
- VCCBRAM: 0.9V - 1.1V (±10%)

### 3.3 AGC Saturation Counters

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/agc.py`

**4 AGC Instances (Dual-channel, dual-gain):**
1. **rx1_low:** RX1 low-gain saturation
2. **rx1_high:** RX1 high-gain saturation
3. **rx2_low:** RX2 low-gain saturation
4. **rx2_high:** RX2 high-gain saturation

**Control Fields:**
```python
CONTROL_ENABLE_OFFSET     = 0   # Enable AGC measurement
CONTROL_ENABLE_SIZE       = 1
CONTROL_CLEAR_OFFSET      = 1   # Clear counter (pulse)
CONTROL_CLEAR_SIZE        = 1
CONTROL_THRESHOLD_OFFSET  = 16  # Saturation threshold
CONTROL_THRESHOLD_SIZE    = 16
```

**Status Fields:**
```python
STATUS_COUNT_OFFSET = 0   # Saturation count (32-bit)
STATUS_COUNT_SIZE   = 32
```

**Python Interface** (`test/test_agc.py`):
```python
agc = AGCDriver(bus, name="ad9361_agc_count_rx1_low")
agc.enable()
agc.set_threshold(1000)
count = agc.read_count()
```

### 3.4 PCIe LTSSM State Tracer

**Location:** LitePCIe PHY (ltssm_tracer_history register)

**Monitored States (64 total):**
- Detect, Polling, Configuration, Linkwidth, L0-L3, Recovery, Disabled, Loopback states

**Capture Method:**
```python
v = bus.regs.pcie_phy_phy_ltssm_tracer_history.read()
ltssm_new = (v >>  0) & 0x3f  # Current state
ltssm_old = (v >>  6) & 0x3f  # Previous state
overflow  = (v >> 30) & 1     # Overflow flag
valid     = (v >> 31) & 1     # Valid entry flag
```

**Test Script** (`test/test_pcie_ltssm.py`):
Reads historical LTSSM state transitions for link negotiation debugging

---

## 4. SIMULATION CAPABILITIES

### 4.1 Hardware-in-the-Loop Testing

LiteX-M2SDR uses hardware-based simulation through actual board testing:

**Test Infrastructure:**
- RemoteClient bridge for live hardware interaction
- No standalone simulation testbenches found
- Relies on hardware probes and monitors

### 4.2 Test Suites

All testing is performed on actual hardware via:
- JTAG/RemoteClient interface
- PCIe communication
- Direct register access

### 4.3 Limited Simulation

While full RTL simulation is not included in the test directory, simulation can be performed using:
- **LiteX Build System:** `--sim` flag (external capability)
- **Vivado:** ISIM simulator for post-implementation verification
- **Third-party tools:** Verilator/ModelSim (external, not integrated)

---

## 5. UNIT TESTING INFRASTRUCTURE

### 5.1 Test Suite Organization

**Location:** `/home/user/litex_m2sdr/test/`

**Test Files:**

| Test File | Purpose | Protocol |
|-----------|---------|----------|
| `test_agc.py` | AGC saturation counter validation | RemoteClient |
| `test_clks.py` | Clock frequency measurement | RemoteClient |
| `test_dashboard.py` | GUI-based real-time monitoring | RemoteClient + DearPyGUI |
| `test_header.py` | TX/RX header inspection | RemoteClient |
| `test_time.py` | Hardware timestamp synchronization | RemoteClient |
| `test_xadc.py` | FPGA thermal/power monitoring | RemoteClient |
| `test_pcie_ltssm.py` | PCIe link state transitions | RemoteClient |

### 5.2 Individual Test Implementations

#### AGC Saturation Test
```python
def test_agc(num_measurements=10, delay=1.0, threshold=1000, 
             enable=1, clear=False, agc_selection="rx1_low"):
    """Test AGC saturation counting on specified RX channel"""
    bus = RemoteClient()
    bus.open()
    agc = AGCDriver(bus, name=f"ad9361_agc_count_{agc_selection}")
    
    agc.enable() if enable else agc.disable()
    agc.set_threshold(threshold)
    if clear:
        agc.clear()
    
    for i in range(num_measurements):
        count = agc.read_count()
        print(f"Measurement {i+1}: Saturation Count = {count}")
        time.sleep(delay)
    
    bus.close()
```

**Command-line Usage:**
```bash
./test_agc.py --num 10 --delay 1.0 --threshold 1000 --agc rx1_low
```

#### Clock Frequency Test
```python
def test_frequency(num_measurements=10, delay_between_tests=1.0):
    """Measure all 5 system clocks and compute frequencies"""
    bus = RemoteClient()
    bus.open()
    
    clk_drivers = {clk: ClkDriver(bus, clk, desc) 
                   for clk, desc in CLOCKS.items()}
    
    for meas in range(num_measurements):
        time.sleep(delay_between_tests)
        for clk, driver in clk_drivers.items():
            freq = driver.update()
            print(f"Measurement {meas+1}: {freq:.2f} MHz")
    
    bus.close()
```

#### XADC Monitoring Test
```python
def main():
    bus = RemoteClient(host=args.host, port=args.port, 
                       csr_csv=args.csr_csv)
    bus.open()
    
    xadc = XADCDriver(bus)
    print(f"Temperature: {xadc.get_temp():.2f} °C")
    print(f"VCCINT:      {xadc.get_vccint():.2f} V")
    print(f"VCCAUX:      {xadc.get_vccaux():.2f} V")
    print(f"VCCBRAM:     {xadc.get_vccbram():.2f} V")
    
    bus.close()
```

#### Time Synchronization Test
```python
def main():
    bus = RemoteClient(host=args.host, port=args.port, csr_csv=args.csr_csv)
    bus.open()
    
    time_driver = TimeDriver(bus, "time_gen")
    
    if args.set is not None:
        t_ns = parse_set_time(args.set)
        time_driver.write_ns(t_ns)
    
    steps = int(args.duration / args.interval)
    for i in range(steps):
        ts = time_driver.read_ns()
        print(f"{i+1:2d}> {ts} ns ({unix_to_datetime(ts)})")
        time.sleep(args.interval)
    
    bus.close()
```

#### Header Inspection Test
```python
def test_header(header="header", loops=16):
    """Monitor TX/RX headers and timestamps"""
    bus = RemoteClient()
    bus.open()
    
    header_driver = HeaderDriver(bus, name=header)
    
    for loop in range(loops):
        if (loop % 8) == 0:
            print("TX_HEADER TX_TIMESTAMP RX_HEADER RX_TIMESTAMP")
        
        tx_header = header_driver.last_tx_header.read()
        rx_header = header_driver.last_rx_header.read()
        tx_ts = header_driver.last_tx_timestamp.read()
        rx_ts = header_driver.last_rx_timestamp.read()
        
        print(f"{tx_header:016x} {tx_ts:016x} {rx_header:016x} {rx_ts:016x}")
        time.sleep(1)
    
    bus.close()
```

#### PCIe LTSSM Tracer Test
```python
def main():
    """Display PCIe link state transitions"""
    bus = RemoteClient(csr_csv=args.csr_csv, port=int(args.port))
    bus.open()
    
    while True:
        v = bus.regs.pcie_phy_phy_ltssm_tracer_history.read()
        
        ltssm_new = (v >>  0) & 0x3f
        ltssm_old = (v >>  6) & 0x3f
        overflow  = (v >> 30) & 1
        valid     = (v >> 31) & 1
        
        if not valid:
            break
        
        print(f"[0x{ltssm_old:02x}] {PCIE_LTSSM[ltssm_old]} -> "
              f"[0x{ltssm_new:02x}] {PCIE_LTSSM[ltssm_new]}")
```

### 5.3 Interactive Dashboard GUI

**Location:** `/home/user/litex_m2sdr/test/test_dashboard.py`

**Framework:** DearPyGUI (Dear ImGui Python binding)

**Components:**

1. **CSR Register Window:**
   - Real-time display of all accessible CSR registers
   - Filter search (include/exclude patterns)
   - Live value updates

2. **Clock Measurement Window:**
   - 5 clock frequencies with real-time updates
   - Formatted display (MHz units)
   - Adjustable measurement intervals

3. **XADC Monitoring Window:**
   - Temperature trend graph
   - VCC voltage plots (VCCINT, VCCAUX, VCCBRAM)
   - 10-second sliding window

4. **AGC Saturation Window:**
   - 4 AGC channel displays (rx1_low, rx1_high, rx2_low, rx2_high)
   - Auto-clear toggle per channel
   - Threshold adjustment sliders

5. **Time Synchronization Window:**
   - Current hardware timestamp (nanoseconds)
   - Human-readable datetime display
   - Set time function
   - Adjustment controls

6. **Header Inspection Window:**
   - Last TX/RX header values
   - Last TX/RX timestamp
   - Real-time refresh

**Usage:**
```bash
./test_dashboard.py --host localhost --port 1234 --csr-csv csr.csv
```

**Interactive Controls:**
- Real-time frequency updates
- Temperature/voltage monitoring
- AGC threshold configuration
- Time adjustment
- CSR register filtering/modification

---

## 6. INTEGRATION TEST FRAMEWORK

### 6.1 Comprehensive Autotest Suite

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/software/autotest.py`

**Purpose:** Automated system validation and health checks

### 6.2 Test Components

#### 6.2.1 PCIe Device Detection Test
```python
def pcie_device_autotest():
    """Verify PCIe device presence and link speed/width"""
    # Check FPGA PCIe device IDs (0x7021, 0x7022, 0x7024)
    # Verify nominal speeds: 5.0 GT/s PCIe Gen2
    # Verify link widths: M2 (x4), Baseboard (x1)
```

**Validation Checks:**
- Device ID verification (Xilinx Artix-7 FPGA)
- PCIe speed confirmation (5.0 GT/s for Gen2)
- PCIe lane width matching board variant

#### 6.2.2 Board Information Test
```python
def m2sdr_util_info_autotest():
    """Extract and validate board/RF configuration"""
    # Checks:
    # - LiteX-M2SDR identifier presence
    # - FPGA DNA readback
    # - Temperature within limits
    # - VCC voltages within ±10% margins:
    #   - VCCINT: 0.9-1.1V (nominal 1.0V)
    #   - VCCAUX: 1.62-1.98V (nominal 1.8V)
    #   - VCCBRAM: 0.9-1.1V (nominal 1.0V)
    # - AD9361 product ID (0x000a)
    # - AD9361 temperature readback
```

#### 6.2.3 VCXO Frequency Stability Test
```python
def m2sdr_util_vcxo_autotest():
    """Measure VCXO frequency variation under PWM control"""
    # Measures Hz and PPM variation from nominal
    # Validates PPM threshold (±20 PPM acceptable)
    # Tests DAC PWM control range
```

**Output Format:**
```
Hz Variation from Nominal (50% PWM): -XXX.XX Hz / +XXX.XX Hz
PPM Variation from Nominal (50% PWM): -X.XX PPM / +X.XX PPM
```

#### 6.2.4 RF Initialization Test
```python
def m2sdr_rf_autotest():
    """RF configuration validation at multiple sample rates"""
    # Tests initialization at 6 sample rates:
    RFIC_SAMPLERATES = [
        2.5e6,      # 2.5 MSPS
        5.0e6,      # 5.0 MSPS
        10.0e6,     # 10.0 MSPS
        20.0e6,     # 20.0 MSPS
        30.72e6,    # 30.72 MSPS
        61.44e6,    # 61.44 MSPS (full bandwidth)
    ]
    # Validates: "AD936x Rev 2 successfully initialized"
```

#### 6.2.5 DMA Loopback Test
```python
def m2sdr_dma_loopback_autotest():
    """DMA bandwidth and error-free data transfer validation"""
    # Test duration: 2 seconds
    # Speed thresholds:
    #   - M2 variant: >10 Gbps
    #   - Baseboard variant: >2.5 Gbps
    # Checks:
    #   - Sustained throughput
    #   - Zero data errors
    #   - Mean speed calculation
```

**Expected Output:**
```
M Gbps [x4 lanes reporting]
E Errors [x4 lanes, all should be 0]
Mean DMA speed: X.XX Gbps
Total DMA errors: 0
```

#### 6.2.6 RFIC Loopback Test
```python
def m2sdr_rfic_loopback_autotest():
    """End-to-end RF loopback with DMA validation"""
    # Configuration:
    #   - 30.72 MSPS sample rate
    #   - Internal RF loopback enabled
    #   - 12-bit sample width (-w 12)
    #   - Ethernet mode (-e)
    #   - All channels (-a)
    #   - 2-second duration
    # Speed threshold: >1.4 Gbps
    # Error checking: All must be 0
```

### 6.3 Autotest Summary

**Color-coded Results:**
- GREEN: PASS
- RED: FAIL
- BLUE: Information/measurements

**Exit Codes:**
- 0: All tests passed
- >0: Number of failed tests

**Selective Test Execution:**
```bash
./autotest.py --disable-pcie    # Skip PCIe check
./autotest.py --disable-info    # Skip board info
./autotest.py --disable-vcxo    # Skip VCXO test
./autotest.py --disable-rf      # Skip RF init
./autotest.py --disable-dma     # Skip DMA test
./autotest.py --disable-rfic    # Skip RFIC loopback
```

---

## 7. DEVELOPMENT WORKFLOW

### 7.1 Build System

**Main Build Script:** `/home/user/litex_m2sdr/litex_m2sdr.py`

**Build Invocation:**
```bash
python3 litex_m2sdr.py --build --load
```

**Build Options:**

**Board Configuration:**
```
--variant {m2, baseboard}
```

**PCIe Configuration:**
```
--with-pcie                 # Enable PCIe (default)
--with-pcie-ptm             # Enable PTM support
--pcie-gen {1, 2}           # Gen1 or Gen2
--pcie-lanes {1, 2, 4}      # Lane count
```

**Ethernet Configuration:**
```
--with-eth                  # Enable Ethernet (baseboard only)
--eth-sfp {0, 1}           # SFP port selection
--eth-phy {1000basex, 2500basex}
--eth-local-ip <IP>        # Local IP address
--eth-udp-port <PORT>      # UDP port (default: 2345)
```

**Storage/Serial:**
```
--with-sata                 # Enable SATA (baseboard only)
--sata-gen {1, 2, 3}       # SATA generation
```

**Synchronization:**
```
--with-white-rabbit         # Enable White Rabbit timing
--wr-sfp {0, 1}            # White Rabbit SFP selection
```

**GPIO Support:**
```
--with-gpio                 # Enable GPIO module
```

**LiteScope Probes (mutually exclusive):**
```
--with-pcie-probe           # PCIe link analyzer
--with-pcie-dma-probe       # DMA data flow analyzer
--with-si5351-i2c-probe     # Clock generator I2C
--with-eth-tx-probe         # Ethernet TX stream
--with-ad9361-spi-probe     # RF SPI bus
--with-ad9361-data-probe    # RF I/Q sample data
```

**Load/Flash Operations:**
```
--load                      # Load bitstream via JTAG
--flash                     # Flash to SPI-Flash
--flash-multiboot           # Flash fallback + operational
--reset                     # Reset FPGA after flash
--rescan                    # Perform PCIe bus rescan
```

**Output:**
- Bitstream: `build/litex_m2sdr_{variant}.bit`
- CSR Export: `test/csr.csv`
- Analyzer CSV: `test/analyzer.csv` (if probe enabled)

### 7.2 Software Build System

**Location:** `/home/user/litex_m2sdr/litex_m2sdr/software/build.py`

**Build Command:**
```bash
python3 build.py --interface {litepcie, liteeth}
```

**Components Built:**

1. **Kernel Driver:**
   - LitePCIe kernel module (PCIe interface only)
   - Device registration: `/dev/m2sdr*`

2. **User-space Utilities:**
   - m2sdr_util: General-purpose utility (info, temp, voltage, DMA test)
   - m2sdr_rf: RF configuration and loopback
   - m2sdr_record: Record IQ samples to file
   - m2sdr_play: Playback IQ samples
   - m2sdr_gpio: GPIO control
   - m2sdr_gen: Tone generation utility

3. **SoapySDR Driver:**
   - CMake-based build
   - Installation to `/usr` prefix
   - Enables compatibility with GnuRadio, CubicSDR, GQRX

**Build Flags:**
```
-DUSE_LITEETH=ON/OFF        # Ethernet vs PCIe
-DCMAKE_INSTALL_PREFIX=/usr # Installation path
```

### 7.3 Remote Access and Testing

**Remote Client Architecture:**

**JTAG Bridge:**
- Server-side: `add_jtagbone()` in SoC
- Client-side: LiteX RemoteClient Python library
- 20MHz JTAG clock
- Works independently of PCIe

**PCIe Bridge:**
- High-speed communication (Gen2 x4 = ~14 Gbps)
- MMAP-capable device
- Used for bulk data transfer

**Network Access:**
- RemoteClient supports TCP/IP bridging
- Server daemon on FPGA system
- Port 1234 (default) for remote connections

**Example Usage:**
```python
from litex import RemoteClient

# Connect to FPGA (localhost or remote)
bus = RemoteClient(host="192.168.1.100", port=1234, csr_csv="csr.csv")
bus.open()

# Read/write CSR registers
value = bus.regs.xadc_temperature.read()
bus.regs.some_control_reg.write(0x1234)

# Access memory
data = bus.read(address, length)
bus.write(address, data)

bus.close()
```

### 7.4 Continuous Integration / Testing Workflow

**Command Sequence for Full Validation:**

```bash
# 1. Build gateware
python3 litex_m2sdr.py --build

# 2. Load to FPGA
python3 litex_m2sdr.py --load

# 3. Rescan PCIe bus
python3 litex_m2sdr.py --rescan

# 4. Build software
cd litex_m2sdr/software && python3 build.py --interface litepcie

# 5. Run autotest suite
python3 litex_m2sdr/software/autotest.py

# 6. Run individual diagnostics
./test/test_clks.py --num 5
./test/test_xadc.py
./test/test_agc.py --agc rx1_low
./test/test_pcie_ltssm.py
./test/test_header.py --loops 16
./test/test_time.py --duration 5.0

# 7. Start GUI dashboard
./test/test_dashboard.py
```

---

## 8. CSR REGISTER MAP FOR DEBUGGING

**Key Debug/Monitor CSR Addresses:**

| Address | Name | Purpose |
|---------|------|---------|
| 0x00 | ctrl | System control/reset |
| 0x04 | ctrl_reset | Reset trigger |
| 0x08 | xadc_temperature | FPGA die temp |
| 0x0c | xadc_vccint | Core voltage |
| 0x10 | xadc_vccaux | Aux voltage |
| 0x14 | xadc_vccbram | BRAM voltage |
| 0x1c | timer0 | System timer |
| 0x30 | clk_measurement_* | Clock counters |
| 0x78 | time_gen_* | Time generator |
| 0x60 | header_last_*_* | TX/RX headers |
| 0x88 | pcie_phy_phy_ltssm_tracer_history | LTSSM state |
| 0xc4 | ad9361_agc_count_* | AGC counters |
| 0x7c | analyzer_* | LiteScope analyzer |

---

## 9. SUMMARY TABLE

| Category | Capability | Technology | Access Method |
|----------|------------|-----------|---|
| **Debug Interfaces** | JTAG/JTAGBone | LiteX | 20MHz JTAG clock |
| | LiteScope Analyzer | 7 configurable probes | CSR-based control |
| **Logging** | UART Console | Standard LiteX | Serial/JTAG |
| | Hardware Counters | 64-bit free-running | CSR read |
| **Performance Counters** | Clock Measurement | 5 clocks measured | 64-bit latched counter |
| | Temp/Voltage (XADC) | 4 channels | 12-bit ADC readings |
| | AGC Saturation | 4 channels x2 gain | 32-bit counters |
| | PCIe LTSSM Tracer | State history | History FIFO |
| **Testing** | Unit Tests | 7 individual tests | RemoteClient Python |
| | Integration Tests | Autotest suite | Shell script automation |
| | GUI Dashboard | Real-time monitoring | DearPyGUI |
| **Development** | Build System | LiteX + Vivado | Python + Make |
| | Software Build | CMake + Make | Cross-compilation |
| | Remote Access | JTAG/PCIe bridges | Network or USB |

---

## 10. DEBUGGING BEST PRACTICES

### Quick Diagnosis Sequence:

1. **Verify PCIe Link:**
   ```bash
   lspci -d 10ee: # Check device presence
   ./test/test_pcie_ltssm.py # Verify link training
   ```

2. **Check Board Health:**
   ```bash
   cd litex_m2sdr/software/user && ./m2sdr_util info
   ```

3. **Monitor Clocks:**
   ```bash
   ../../test/test_clks.py --num 10 --delay 0.5
   ```

4. **Validate RF Chip:**
   ```bash
   ./m2sdr_rf -samplerate=30.72e6
   ./m2sdr_util dma_test -t 2
   ```

5. **Launch Interactive Dashboard:**
   ```bash
   ../../test/test_dashboard.py
   ```

### Probe Selection Guidelines:

- **PCIe Issues:** Use `--with-pcie-probe` or `--with-pcie-dma-probe`
- **Clock Issues:** Use `--with-si5351-i2c-probe`
- **RF Issues:** Use `--with-ad9361-spi-probe` or `--with-ad9361-data-probe`
- **Data Flow:** Use `--with-pcie-dma-probe`

---

