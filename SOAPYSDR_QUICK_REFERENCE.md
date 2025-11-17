# SoapySDR Integration - Quick Reference Guide

## File Structure

```
/home/user/litex_m2sdr/litex_m2sdr/software/soapysdr/
├── CMakeLists.txt                    # Build configuration
├── LiteXM2SDRDevice.hpp              # Device class header (1.5 KB)
├── LiteXM2SDRDevice.cpp              # Device implementation (1.7 MB)
├── LiteXM2SDRRegistration.cpp        # Plugin registration (5 KB)
├── LiteXM2SDRStreaming.cpp           # Streaming implementation (1.6 MB)
├── test_time.py                      # Hardware time test script
├── test_record.py                    # RX recording test script
├── test_play.py                      # TX playback test script
└── README.md                         # User documentation
```

## Core Architecture

### Main Classes
- **SoapyLiteXM2SDR** : Inherits from SoapySDR::Device
  - Implements 40+ virtual methods for device control
  - Manages RX/TX streams and data buffers
  - Thread-safe operations via std::mutex

### Data Structures
- **Stream** : Base class for streaming buffers
- **RXStream** : Receiver-specific state (gain, frequency, antenna, etc.)
- **TXStream** : Transmitter-specific state

## Transport Backends

| Feature | LitePCIe | LiteEth |
|---------|----------|---------|
| Interface | PCIe DMA | Ethernet/Etherbone |
| Device Node | /dev/m2sdrX | IP:Port |
| Buffer Management | Kernel mmap | User malloc |
| Bandwidth | Up to 61.44 Mbps | Up to 20 Mbps |
| Latency | Low | Moderate |
| Max Throughput | 16-bit above threshold | 8-bit above threshold |
| Compile Flag | USE_LITEPCIE=1 | USE_LITEETH=1 |

## Build System (CMake)

**Requirements**
- CMake 3.16+
- C++17 compiler
- SoapySDR 0.2.1+
- libm2sdr, liblitepcie, libliteeth headers
- AD9361 driver headers

**Build Options**
```bash
cmake .. -DUSE_LITEETH=OFF  # Default: PCIe backend
cmake .. -DUSE_LITEETH=ON   # Alternative: Ethernet backend
make -j$(nproc)
make install  # Install to SoapySDR plugin directory
```

## Device Discovery & Enumeration

```python
import SoapySDR

# Find all M2SDR devices
devices = SoapySDR.Device.enumerate("driver=LiteXM2SDR")

# Open first device
sdr = SoapySDR.Device({"driver": "LiteXM2SDR"})

# Open specific device
sdr = SoapySDR.Device({"driver": "LiteXM2SDR", "path": "/dev/m2sdr0"})
```

## Hardware Capabilities

| Capability | Value |
|------------|-------|
| Frequency Range | 0.27 - 6.0 GHz |
| Sample Rates | 0.5 - 61.44 Msps |
| Filter Bandwidth | 0.2 - 56 MHz |
| RX Gain Range | -5 to +73 dB |
| TX Gain Range | -20 to 0 dB |
| Channels | 1 (1T1R) or 2 (2T2R) |
| Native Format | CF32 (float32 I/Q) |
| RX Antennas | A_BALANCED |
| TX Antennas | A |

## API Quick Start

### Configuration
```python
# Set RX parameters
sdr.setSampleRate(SOAPY_SDR_RX, 0, 4e6)           # 4 Msps
sdr.setFrequency(SOAPY_SDR_RX, 0, 2.4e9)          # 2.4 GHz
sdr.setGain(SOAPY_SDR_RX, 0, 30)                  # 30 dB
sdr.setBandwidth(SOAPY_SDR_RX, 0, 56e6)           # 56 MHz

# Set TX parameters
sdr.setSampleRate(SOAPY_SDR_TX, 0, 4e6)
sdr.setFrequency(SOAPY_SDR_TX, 0, 2.4e9)
sdr.setGain(SOAPY_SDR_TX, 0, -10)                 # -10 dB
sdr.setBandwidth(SOAPY_SDR_TX, 0, 56e6)
```

### RX Streaming
```python
import numpy as np

# Create stream
rx_stream = sdr.setupStream(SOAPY_SDR_RX, SOAPY_SDR_CF32, [0])
sdr.activateStream(rx_stream)

# Read samples
samples = np.zeros(1024, dtype=np.complex64)
result = sdr.readStream(rx_stream, [samples], 1024)
print(f"Read {result.ret} samples, timestamp: {result.timeNs}")

# Cleanup
sdr.deactivateStream(rx_stream)
sdr.closeStream(rx_stream)
```

### TX Streaming
```python
# Create stream
tx_stream = sdr.setupStream(SOAPY_SDR_TX, SOAPY_SDR_CF32, [0])
sdr.activateStream(tx_stream)

# Transmit samples
samples = np.random.randn(1024) * 0.1  # Small amplitude to avoid clipping
sdr.writeStream(tx_stream, [samples], 1024)

# Cleanup
sdr.deactivateStream(tx_stream)
sdr.closeStream(tx_stream)
```

### Hardware Time
```python
import time

# Set to current system time
current_ns = int(time.time() * 1e9)
sdr.setHardwareTime(current_ns, "")

# Read hardware time
hw_ns = sdr.getHardwareTime("")
print(f"Hardware time: {hw_ns} ns")
```

## Test Scripts Usage

### test_time.py
```bash
# Set hardware time to now, read every 200ms for 5 seconds
./test_time.py --set now --interval 0.2 --duration 5

# Just read without setting
./test_time.py --interval 0.5 --duration 10
```

### test_record.py
```bash
# Record 5 seconds at 4 Msps, 2.4 GHz, with timestamp analysis
./test_record.py \
  --samplerate 4e6 \
  --freq 2.4e9 \
  --bandwidth 56e6 \
  --gain 20 \
  --secs 5 \
  --check-ts output.bin

# Simple recording without timestamp analysis
./test_record.py --samplerate 4e6 --freq 2.4e9 output.bin
```

### test_play.py
```bash
# Transmit 1 MHz tone for 5 seconds
./test_play.py \
  --samplerate 4e6 \
  --freq 2.4e9 \
  --bandwidth 56e6 \
  --gain -20 \
  --tone-freq 1e6 \
  --ampl 0.8 \
  --secs 5

# Playback file 3 times
./test_play.py \
  --samplerate 4e6 \
  --freq 2.4e9 \
  --filename samples.bin 3
```

## SoapySDR Utilities

```bash
# Find M2SDR devices
SoapySDRUtil --find="driver=LiteXM2SDR"

# Probe device capabilities
SoapySDRUtil --probe="driver=LiteXM2SDR"

# Test RX with SoapySDRUtil
SoapySDRUtil --rx-rate=4e6 --rx-freq=2.4e9 --rx-gain=30 \
             --rx-channels=0 --duration=5 \
             "driver=LiteXM2SDR"
```

## GNU Radio Integration

```python
# In GNU Radio Python code
import gr_soapy
import gnuradio.gr as gr

# Create RX source
sdr_source = gr_soapy.soapy_source(
    "driver=LiteXM2SDR",
    gr_soapy.SOAPY_SDR_RX,
    "CF32",  # Complex float 32-bit format
    ""       # Device arguments
)

# Configure
sdr_source.set_sample_rate(0, 4e6)
sdr_source.set_frequency(0, 2.4e9)
sdr_source.set_gain(0, 30)
```

## GQRX Integration

1. Launch GQRX
2. Set input device: SoapySDR
3. Device/Args: driver=LiteXM2SDR
4. Use frequency, gain, bandwidth controls

## API Categories

### Identification (2 methods)
- getDriverKey() → "LiteX-M2SDR"
- getHardwareKey() → "R01"

### Channel Management (3 methods)
- getNumChannels(direction)
- getFullDuplex(direction, channel)
- channel_configure(direction, channel)

### Stream Control (9 methods)
- setupStream, closeStream, activateStream, deactivateStream
- readStream, writeStream, readStreamStatus
- getStreamMTU, getStreamFormats

### Direct Buffer Access (5 methods)
- acquireReadBuffer, releaseReadBuffer
- acquireWriteBuffer, releaseWriteBuffer
- getDirectAccessBufferAddrs

### Antenna (3 methods)
- listAntennas, setAntenna, getAntenna

### Gain (8 methods)
- listGains, hasGainMode, setGainMode, getGainMode
- setGain (2), getGain (2), getGainRange (2)

### Frequency (4 methods)
- setFrequency (2), getFrequency, listFrequencies, getFrequencyRange

### Sample Rate (4 methods)
- setSampleRate, getSampleRate, listSampleRates, getSampleRateRange

### Bandwidth (3 methods)
- setBandwidth, getBandwidth, getBandwidthRange

### Hardware Time (3 methods)
- hasHardwareTime, getHardwareTime, setHardwareTime

### Sensors (3 methods)
- listSensors, getSensorInfo, readSensor

## Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| Device not found | Check `/dev/m2sdrX` exists, run with sudo |
| Compilation error | Ensure SoapySDR-dev headers installed |
| DMA timeout | Reduce sample rate or buffer size |
| Timestamp gaps | Check system clock synchronization |
| Underflow/Overflow | Reduce gains or use larger buffers |

## Performance Tuning

- **Buffer Size**: Increase DMA_BUFFER_SIZE for stability, decrease for latency
- **Sample Rate**: Higher rates require more PCIe bandwidth
- **Format**: CF32 standard, CS16 for lower bandwidth, CS8 for very high rates
- **Timeout**: Use appropriate readStream/writeStream timeouts
- **Channels**: 2T2R uses more bandwidth than 1T1R

## File Locations

```
Source Code:
  /home/user/litex_m2sdr/litex_m2sdr/software/soapysdr/

Compiled Module (after install):
  /usr/lib/x86_64-linux-gnu/SoapySDR/modules/

Headers:
  /usr/include/SoapySDR/

Device Nodes (LitePCIe):
  /dev/m2sdr0, /dev/m2sdr1, etc.
```

## References

- **Main Documentation**: /home/user/litex_m2sdr/litex_m2sdr/software/soapysdr/README.md
- **Detailed Analysis**: /home/user/litex_m2sdr/SOAPYSDR_INTEGRATION_ANALYSIS.md
- **SoapySDR Documentation**: https://github.com/pothosware/SoapySDR/wiki
- **LiteX M2SDR Project**: https://github.com/enjoy-digital/litex_m2sdr

