# SoapySDR Integration Analysis: LiteX M2SDR Driver

## Executive Summary

The LiteX-M2SDR SoapySDR driver is a complete hardware abstraction layer that enables seamless integration of the M2SDR FPGA-based software-defined radio with the broader SDR software ecosystem. It bridges the AD9361 RF transceiver, PCIe/Ethernet streaming infrastructure, and SoapySDR's standardized device interface.

---

## 1. SoapySDR Driver Implementation Architecture

### 1.1 High-Level Architecture Overview

```
┌─────────────────────────────────────────────┐
│   SoapySDR Ecosystem Applications           │
│  (GNU Radio, GQRX, CubicSDR, Custom Apps)   │
└────────────────────┬────────────────────────┘
                     │
         ┌───────────▼──────────────┐
         │   SoapySDR C++ API       │
         │   (Device.hpp)           │
         └───────────┬──────────────┘
                     │
    ┌────────────────▼──────────────────┐
    │ SoapyLiteXM2SDR Device Class       │
    │ - Device initialization            │
    │ - Configuration management         │
    │ - Streaming setup                  │
    └────────┬──────────────────┬────────┘
             │                  │
    ┌────────▼────────┐ ┌──────▼──────────┐
    │  LiteXM2SDRDevice.cpp  │  LiteXM2SDRStreaming.cpp │
    │  - Identification      │  - Stream management    │
    │  - Gain control        │  - DMA/UDP handling     │
    │  - Frequency/BW        │  - Sample I/O           │
    │  - Sample rate         │  - Data interleaving    │
    │  - Hardware time       │                         │
    └────────┬────────┘ └──────┬──────────┘
             │                 │
    ┌────────▼────────────────▼──────────┐
    │  LiteXM2SDRRegistration.cpp        │
    │  - Device discovery & enumeration  │
    │  - SoapySDR plugin registration    │
    └────────┬────────────────────────────┘
             │
    ┌────────▼─────────────────────────────────────┐
    │        M2SDR Hardware Abstraction Layers      │
    ├──────────────────────────────────────────────┤
    │  • libm2sdr - M2SDR register/control access  │
    │  • liblitepcie - PCIe DMA streaming          │
    │  • libliteeth - Ethernet/Etherbone access    │
    │  • AD9361 driver - RF chip control (libad9361)│
    │  • SI5351 - Clock synthesizer configuration  │
    └──────────────────────────────────────────────┘
             │
    ┌────────▼─────────────────────────────────────┐
    │        M2SDR FPGA & Hardware                 │
    │  ┌──────────────┐     ┌──────────────┐      │
    │  │   AD9361     │     │   SI5351     │      │
    │  │  RF Chip     │     │   Clock      │      │
    │  └──────────────┘     └──────────────┘      │
    │  ┌──────────────┐     ┌──────────────┐      │
    │  │ PCIe Core    │     │ Ethernet     │      │
    │  │ + DMA        │     │ (Etherbone)  │      │
    │  └──────────────┘     └──────────────┘      │
    └──────────────────────────────────────────────┘
```

### 1.2 Core Class Hierarchy

**SoapyLiteXM2SDR : public SoapySDR::Device**

The main driver class that inherits from SoapySDR::Device and implements:

#### Public API Methods (organized by category):

**Identification API**
- `getDriverKey()` → "LiteX-M2SDR"
- `getHardwareKey()` → "R01"

**Channel Management**
- `getNumChannels(direction)` → Number of channels (1 or 2)
- `getFullDuplex(direction, channel)` → Full-duplex capability
- `channel_configure(direction, channel)` → Internal channel setup

**Stream API (Core functionality)**
- `setupStream(direction, format, channels, args)` → Create stream instance
- `closeStream(stream)` → Destroy stream instance
- `activateStream(stream, flags, timeNs, numElems)` → Enable streaming
- `deactivateStream(stream, flags, timeNs)` → Disable streaming
- `getStreamMTU(stream)` → Maximum transfer unit
- `getNativeStreamFormat(direction, channel, fullScale)` → CF32, fullScale=1.0

**Data I/O Methods**
- `readStream(stream, buffs, numElems, flags, timeNs, timeout)` → RX samples
- `writeStream(stream, buffs, numElems, flags, timeNs, timeout)` → TX samples
- `readStreamStatus(stream, chanMask, flags, timeNs, timeout)` → Status info

**Direct Access Buffer Methods (Zero-Copy)**
- `getNumDirectAccessBuffers(stream)` → Buffer count
- `getDirectAccessBufferAddrs(stream, handle, buffs)` → Get buffer pointers
- `acquireReadBuffer(stream, handle, buffs, flags, timeNs, timeout)` → RX acquire
- `releaseReadBuffer(stream, handle)` → RX release
- `acquireWriteBuffer(stream, handle, buffs, timeout)` → TX acquire
- `releaseWriteBuffer(stream, handle, numElems, flags, timeNs)` → TX release

**Antenna API**
- `listAntennas(direction, channel)` → Available antenna choices
- `setAntenna(direction, channel, name)` → Select antenna
- `getAntenna(direction, channel)` → Get active antenna

**Gain Control API**
- `listGains(direction, channel)` → Available gain stages
- `hasGainMode(direction, channel)` → Auto-gain capability
- `setGainMode(direction, channel, automatic)` → Enable/disable auto-gain
- `getGainMode(direction, channel)` → Get auto-gain mode
- `setGain(direction, channel, value)` → Set overall gain
- `setGain(direction, channel, name, value)` → Set named gain stage
- `getGain(direction, channel)` → Get overall gain
- `getGain(direction, channel, name)` → Get named gain stage
- `getGainRange(direction, channel)` → Gain range
- `getGainRange(direction, channel, name)` → Named gain range

**Frequency API**
- `setFrequency(direction, channel, frequency, args)` → Set center frequency
- `setFrequency(direction, channel, name, frequency, args)` → Set tuner frequency
- `getFrequency(direction, channel, name)` → Get frequency
- `listFrequencies(direction, channel)` → Available frequency tuners
- `getFrequencyRange(direction, channel, name)` → Frequency range

**Sample Rate API**
- `setSampleRate(direction, channel, rate)` → Set sample rate
- `getSampleRate(direction, channel)` → Get sample rate
- `listSampleRates(direction, channel)` → Available sample rates
- `getSampleRateRange(direction, channel)` → Sample rate range

**Bandwidth API**
- `setBandwidth(direction, channel, bw)` → Set filter bandwidth
- `getBandwidth(direction, channel)` → Get filter bandwidth
- `getBandwidthRange(direction, channel)` → Bandwidth range

**Frontend Corrections API**
- `hasDCOffsetMode(direction, channel)` → DC offset correction capability

**Hardware Time API**
- `hasHardwareTime(name)` → Hardware timestamp support (true)
- `getHardwareTime(name)` → Get nanosecond timestamp
- `setHardwareTime(timeNs, name)` → Set nanosecond timestamp

**Sensor API**
- `listSensors()` → Available sensors
- `getSensorInfo(key)` → Sensor metadata
- `readSensor(key)` → Read sensor value

### 1.3 Internal Data Structures

#### Stream Objects
```cpp
struct Stream {
    bool opened;                    // Stream state
    void *buf;                      // Buffer pointer
    struct pollfd fds;              // File descriptor poll structure
    int64_t hw_count;               // Hardware counter
    int64_t sw_count;               // Software counter
    int64_t user_count;             // User/application counter
    
    int32_t remainderHandle;        // Partial buffer handling
    size_t remainderSamps;
    size_t remainderOffset;
    int8_t* remainderBuff;
    std::string format;             // Sample format (CF32, etc)
    std::vector<size_t> channels;   // Active channels
    
#if USE_LITEPCIE
    struct litepcie_dma_ctrl dma;   // DMA controller instance
#endif
};

struct RXStream: Stream {
    double gain[2];                 // Per-channel gain
    bool gainMode[2];               // Per-channel auto-gain
    double iqbalance[2];            // IQ balance correction
    double samplerate;              // Sample rate (Hz)
    double bandwidth;               // Filter bandwidth (Hz)
    double frequency;               // Center frequency (Hz)
    std::string antenna[2];         // Per-channel antenna selection
    
    bool overflow;                  // RX overflow flag
    bool burst_end;                 // Burst end detection
};

struct TXStream: Stream {
    double gain[2];
    double iqbalance[2];
    double samplerate;
    double bandwidth;
    double frequency;
    std::string antenna[2];
    
    bool underflow;                 // TX underflow flag
    bool burst_end;
    int32_t burst_samps;            // Burst sample count
};
```

### 1.4 Transport Backends (Compile-Time Selection)

#### LitePCIe Backend (USE_LITEPCIE=1)
- **DMA Path**: Direct PCIe DMA transfers via litepcie kernel driver
- **Buffer Management**: Linux kernel mmap for zero-copy access
- **Device Nodes**: `/dev/m2sdr0`, `/dev/m2sdr1`, etc.
- **Performance**: High-bandwidth, low-latency
- **Throughput**: Supports up to 61.44 Mbps before switching to 8-bit mode

#### LiteEth Backend (USE_LITEETH=1)
- **Transport**: UDP over Ethernet via Etherbone protocol
- **Buffer Management**: User-space malloc buffers
- **Network Config**: Configurable IP address and port
- **Performance**: Moderate bandwidth, suitable for remote/networked access
- **Throughput**: Supports up to 20 Mbps before switching to 8-bit mode
- **Default Settings**: IP=192.168.1.50, Port=1234 (Etherbone), 2345 (UDP)

### 1.5 Device Discovery & Registration

The `LiteXM2SDRRegistration.cpp` module implements:

```cpp
// Device Discovery Function
std::vector<SoapySDR::Kwargs> findLiteXM2SDR(const SoapySDR::Kwargs &args);
// - Scans /dev/m2sdr0..7 for LiteX-M2SDR devices (LitePCIe)
// - Or attempts Etherbone connection to configured IP (LiteEth)
// - Returns enumerated devices with:
//   - device: "LiteX-M2SDR"
//   - serial: Device DNA ID (unique identifier)
//   - identification: FPGA identification string
//   - label: Human-readable device description
//   - path: Device node path
//   - eth_ip: Ethernet IP (LiteEth only)

// Device Factory Function
SoapySDR::Device *makeLiteXM2SDR(const SoapySDR::Kwargs &args);
// - Creates SoapyLiteXM2SDR instance

// Plugin Registration
static SoapySDR::Registry registerLiteXM2SDR(
    "LiteXM2SDR",
    &findLiteXM2SDR,
    &makeLiteXM2SDR,
    SOAPY_SDR_ABI_VERSION);
// - Registers driver with SoapySDR runtime
```

---

## 2. CMake Build System

### 2.1 Build Configuration

File: `/home/user/litex_m2sdr/litex_m2sdr/software/soapysdr/CMakeLists.txt`

**Language & Standards**
```cmake
cmake_minimum_required(VERSION 3.16)
project(SoapySDRLiteXM2SDR CXX C)
set(CMAKE_CXX_STANDARD 17)
```

### 2.2 Dependency Discovery

#### LitePCIe Discovery
```cmake
find_path(LITEPCIE_KERNEL_INCLUDE_DIR litepcie.h
          REQUIRED
          HINTS ${CMAKE_CURRENT_SOURCE_DIR}/../..
          PATH_SUFFIXES litex_m2sdr/kernel, software/kernel)

find_path(LITEPCIE_USER_INCLUDE_DIR liblitepcie.h
          REQUIRED
          PATH_SUFFIXES software/user/liblitepcie)

find_library(LITEPCIE_LIBRARY litepcie
             REQUIRED
             PATH_SUFFIXES software/user/liblitepcie)
```

#### LiteEth (Etherbone) Discovery
```cmake
find_path(LITEETH_INCLUDE_DIR etherbone.h
          REQUIRED
          PATH_SUFFIXES software/user/libliteeth)
```

#### AD9361 RF Driver Discovery
```cmake
find_path(AD9361_INCLUDE_DIR ad9361/ad9361.h
          REQUIRED
          PATH_SUFFIXES software/user)
```

#### M2SDR Configuration Discovery
```cmake
find_path(USER_INCLUDE_DIR m2sdr_config.h
          REQUIRED
          PATH_SUFFIXES software/user/libm2sdr)

find_path(LIBM2SDR_INCLUDE_DIR libm2sdr.h
          REQUIRED
          PATH_SUFFIXES software/user/libm2sdr)

find_library(LIBM2SDR_LIBRARY m2sdr
             REQUIRED
             PATH_SUFFIXES software/user/libm2sdr)
```

#### SoapySDR Library
```cmake
find_package(SoapySDR "0.2.1" REQUIRED)
```

### 2.3 Source Compilation

**Main Driver Sources**
```cmake
set(LITEXM2SDR_SOURCE
    ${CMAKE_CURRENT_SOURCE_DIR}/../../software/user/ad9361/ad9361_api.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../software/user/ad9361/ad9361.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../software/user/ad9361/ad9361_conv.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../software/user/ad9361/util.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../software/user/libliteeth/etherbone.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../software/user/libliteeth/liteeth_udp.c
)
```

**SoapySDR Module Compilation**
```cmake
SOAPY_SDR_MODULE_UTIL(
    TARGET SoapyLiteXM2SDR
    SOURCES 
        LiteXM2SDRDevice.cpp
        LiteXM2SDRStreaming.cpp
        LiteXM2SDRRegistration.cpp
        ${LITEXM2SDR_SOURCE}
    LIBRARIES 
        ${LIBM2SDR_LIBRARY}
        ${LITEPCIE_LIBRARY}
        m  # math library
)
```

### 2.4 Build Options

**Transport Selection**
```cmake
option(USE_LITEETH "Uses Ethernet interface for control and streaming" OFF)

if(USE_LITEETH)
    add_definitions(-DUSE_LITEPCIE=0 -DUSE_LITEETH=1)
else()
    add_definitions(-DUSE_LITEPCIE=1 -DUSE_LITEETH=0)
endif()
```

### 2.5 Compiler Flags

**Warning Suppression**
```cmake
if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
    target_compile_options(SoapyLiteXM2SDR PRIVATE
        -Wno-sign-compare
        -Wno-implicit-fallthrough
        -Wno-maybe-uninitialized
        -Wno-unused-parameter
    )
endif()
```

---

## 3. Test Applications

### 3.1 test_time.py - Hardware Clock Management

**Purpose**: Set and read nanosecond-precision hardware timestamps

**Key Features**:
- Parse arbitrary nanosecond values or "now" (current system time)
- Periodic hardware time readback
- Unix timestamp to local datetime conversion

**Usage Example**:
```bash
./test_time.py --set now --interval 0.2 --duration 5
# Output:
#  1> 1700299543123456789 ns  (2023-11-18 14:45:43.123)
#  2> 1700299543323456789 ns  (2023-11-18 14:45:43.323)
#  3> 1700299543523456789 ns  (2023-11-18 14:45:43.523)
```

**Implementation Details**:
```python
# Core operations:
1. sdr.setHardwareTime(nanoseconds, "")    # Set HW clock
2. sdr.getHardwareTime("")                 # Read HW clock
3. unix_to_datetime(nanoseconds)           # Format output
```

**Key Parameters**:
- `--set`: Clock initialization value (default: None, read-only mode)
- `--interval`: Seconds between reads (default: 0.2)
- `--duration`: Total test duration in seconds (default: 5.0)

### 3.2 test_record.py - RX Data Capture

**Purpose**: Record I/Q samples to disk and optionally analyze timestamps

**Key Features**:
- CF32 (complex float 32-bit) sample format
- Optional timestamp analysis and difference reporting
- Configurable duration and sample rate

**Usage Example**:
```bash
./test_record.py \
  --samplerate 4e6 \
  --bandwidth 56e6 \
  --freq 2.4e9 \
  --gain 20 \
  --channel 0 \
  --secs 5 \
  --check-ts output.bin
```

**Implementation Details**:
```python
# Workflow:
1. sdr.setupStream(SOAPY_SDR_RX, SOAPY_SDR_CF32, [channel])
2. sdr.activateStream(rx_stream)
3. Loop:
   - buf = np.empty(DMA_BUFFER_SIZE // 4, dtype=np.complex64)
   - sr = sdr.readStream(rx_stream, [buf], buf.size)
   - f.write(buf[:sr.ret].tobytes())
   - Check sr.timeNs for timestamp validation
4. sdr.deactivateStream(rx_stream)
5. sdr.closeStream(rx_stream)
```

**Sample Buffer Format**:
- 8192 bytes DMA buffer → 2048 complex samples
- Each sample: 4 bytes (32-bit I) + 4 bytes (32-bit Q) = 8 bytes
- Output file: Raw binary, no header, native endianness

**Timestamp Features**:
- Initial hardware timestamp on stream activation
- Per-chunk timestamp with nanosecond precision
- Timestamp difference tracking to detect gaps/overflows

### 3.3 test_play.py - TX Data Transmission

**Purpose**: Generate or playback I/Q samples for transmission

**Key Features**:
- Tone generation (sine wave at specified frequency)
- File playback from raw CF32 files
- Loop support for file playback
- PPS startup delay tolerance (1.0 second)

**Usage Examples**:

**Tone Generation**:
```bash
./test_play.py \
  --samplerate 4e6 \
  --bandwidth 56e6 \
  --freq 2.4e9 \
  --gain -20 \
  --channel 0 \
  --tone-freq 1e6 \
  --ampl 0.8 \
  --secs 5
```

**File Playback**:
```bash
./test_play.py \
  --samplerate 4e6 \
  --bandwidth 56e6 \
  --freq 2.4e9 \
  --gain -20 \
  --channel 0 \
  --filename samples.bin 10  # 10 loops
```

**Implementation Details**:

**Tone Generation**:
```python
def generate_tone(freq_hz, sample_rate, amplitude, length):
    t = np.arange(length) / sample_rate
    # Complex exponential: exp(j*2*pi*f*t)
    tone = amplitude * np.exp(1j * 2.0 * np.pi * freq_hz * t)
    return tone.astype(np.complex64)
```

**File Reading**:
```python
def read_file_cf32(path, amplitude, chunk_len):
    with open(path, "rb") as f:
        while True:
            data = f.read(chunk_len * 8)  # 8 bytes per sample
            if not data:
                break
            buf = np.frombuffer(data, dtype=np.complex64)
            yield buf * amplitude
```

**TX Stream Workflow**:
```python
1. sdr.setupStream(SOAPY_SDR_TX, SOAPY_SDR_CF32, [channel])
2. sdr.activateStream(tx_stream)
3. Loop:
   - samples = get_next_chunk()
   - sr = sdr.writeStream(tx_stream, [samples], len(samples))
   - Handle sr.ret == -1 during first 1s (PPS startup)
4. sdr.deactivateStream(tx_stream)
5. sdr.closeStream(tx_stream)
```

**Configuration Parameters**:

| Parameter | Type | Default | Range |
|-----------|------|---------|-------|
| `--samplerate` | float | 4e6 | Device dependent |
| `--bandwidth` | float | 56e6 | Device dependent |
| `--freq` | float | 2.4e9 | 0.27 - 6.0 GHz |
| `--gain` | float | -20.0 (TX) / 20.0 (RX) | -20 to 0 dB |
| `--channel` | int | 0 | 0, 1 |
| `--tone-freq` | float | - | Hz (tone mode) |
| `--ampl` | float | 0.8 | 0.0 - 1.0 |
| `--secs` | float | 5.0 | Duration in seconds |
| `--filename` | str | - | Path to CF32 file |
| `--loops` | int | 1 | Loop count |

---

## 4. API Mapping: M2SDR to SoapySDR

### 4.1 Hardware Capabilities Registration

The driver exposes M2SDR capabilities through SoapySDR interfaces:

#### Frequency Coverage
```
M2SDR → AD9361 RF Transceiver
├── RX: 0.27 GHz - 6.0 GHz
├── TX: 0.27 GHz - 6.0 GHz
└── Methods:
    ├── setFrequency(direction, channel, frequency)
    ├── getFrequency(direction, channel, name)
    └── getFrequencyRange(direction, channel, name)
```

#### Sample Rate Support
```
Typical Range: 0.5 Msps - 61.44 Msps
├── Common Rates: 4e6, 8e6, 16e6, 30.72e6, 61.44e6
├── Automatic 8-bit Mode Selection:
│   ├── LitePCIe: > 61.44 Mbps → 8-bit mode
│   └── LiteEth: > 20 Mbps → 8-bit mode
└── Methods:
    ├── setSampleRate(direction, channel, rate)
    ├── getSampleRate(direction, channel)
    └── getSampleRateRange(direction, channel)
```

#### Bandwidth/Filter Configuration
```
RX/TX Filter Bandwidth: 0.2 MHz - 56 MHz
└── Methods:
    ├── setBandwidth(direction, channel, bw)
    ├── getBandwidth(direction, channel)
    └── getBandwidthRange(direction, channel)
```

#### Gain Control
```
RX Gain (Receiver):
├── Type: Manual or Automatic
├── Range: -5 dB to +73 dB (AGC enabled can adjust automatically)
├── Stages:
│   ├── RF Gain (variable gain amplifier): 0 - 73 dB
│   └── Baseband Gain: -20 - 0 dB
└── Methods:
    ├── setGain(direction, channel, gain_dB)
    ├── getGain(direction, channel)
    ├── setGainMode(direction, channel, automatic)
    ├── getGainMode(direction, channel)
    ├── listGains(direction, channel)
    └── getGainRange(direction, channel, name)

TX Gain (Transmitter):
├── Type: Manual control
├── Range: -20 dB to 0 dB (AD9361 convention)
├── Stage: Baseband attenuation/gain
└── [Same methods as RX]
```

#### Antenna Selection
```
RX Antennas:
├── RX1: A_BALANCED (differential input)
├── RX2: A_BALANCED
└── Method: setAntenna(SOAPY_SDR_RX, channel, "A_BALANCED")

TX Antennas:
├── TX1: A (single-ended output)
├── TX2: A
└── Method: setAntenna(SOAPY_SDR_TX, channel, "A")
```

#### Channel Configuration
```
Dual-Channel Modes:
├── 1T1R (Single): 1 TX or RX channel
│   └── selectableChannel: [0] or [1]
├── 2T2R (Dual): 2 TX and RX channels simultaneously
│   └── selectableChannels: [0, 1]
└── Implementation:
    ├── _nChannels: 1 or 2 (set during setupStream)
    ├── Channel validation in setupStream()
    └── AD9361 mode control (1T1R vs 2T2R)
```

### 4.2 Sample Format Mapping

```cpp
// SoapySDR Formats → Internal Representation
SOAPY_SDR_CF32  // Default and primary format
├── Input (TX): float32 I, float32 Q (8 bytes per sample)
├── Output (RX): float32 I, float32 Q (8 bytes per sample)
├── Interleaving: [I0, Q0, I1, Q1, I2, Q2, ...]
├── Sample Scaling: ±1.0 range
└── Internal Processing:
    ├── 16-bit Mode (< threshold):
    │   ├── Format: int16_t I, int16_t Q (4 bytes/sample)
    │   ├── Scaling: ±2047 (11-bit effective)
    │   └── Conversion: CF32 ↔ CS16
    └── 8-bit Mode (> threshold):
        ├── Format: int8_t I, int8_t Q (2 bytes/sample)
        ├── Scaling: ±127
        └── Conversion: CF32 ↔ CS8
```

**Conversion Functions**:
```cpp
// Defined in LiteXM2SDRDevice.hpp/cpp
void interleaveCF32(const void *src, void *dst, uint32_t len, size_t offset);
void deinterleaveCF32(const void *src, void *dst, uint32_t len, size_t offset);
void interleaveCS16(const void *src, void *dst, uint32_t len, size_t offset);
void deinterleaveCS16(const void *src, void *dst, uint32_t len, size_t offset);
void interleave(const void *src, void *dst, uint32_t len, 
                const std::string &format, size_t offset);
void deinterleave(const void *src, void *dst, uint32_t len,
                  const std::string &format, size_t offset);
```

### 4.3 Streaming Interface Mapping

```
SoapySDR Abstract Stream Interface → M2SDR Physical Streams

setupStream() → Configure DMA/UDP
├── Initialize buffer management
├── Set up polling for I/O readiness
├── Configure channel count and mode
└── Return opaque stream handle (RX_STREAM or TX_STREAM constant)

activateStream() → Enable DMA/Physical I/O
├── Apply channel configuration (frequency, bandwidth, gain)
├── Enable DMA engine (PCIe) or UDP (Ethernet)
├── Synchronize with AD9361 hardware
└── Reset sample counters

readStream() → Receive I/Q samples
├── Poll for available data (timeout-aware)
├── Transfer from DMA buffer to user buffer
├── Handle interleaving/format conversion
├── Return timestamp from packet header
└── Update hardware/software counters

writeStream() → Transmit I/Q samples
├── Obtain write buffer from DMA
├── Copy from user buffer to DMA
├── Handle format conversion/interleaving
├── Insert optional DMA header (timestamp, burst flags)
└── Update counters and return bytes written

deactivateStream() → Disable DMA/Physical I/O
├── Stop DMA engine
├── Flush pending data
└── Preserve internal state for restart

closeStream() → Clean up resources
├── Release DMA controllers
├── Free allocated buffers
├── Mark stream as closed
```

### 4.4 Hardware Time Management

```
getHardwareTime(name="") 
├── Reads 64-bit nanosecond timestamp from FPGA register
├── Synchronized with ADC/DAC sampling clock
└── Usage: Time-tagging received samples, scheduled transmission

setHardwareTime(timeNs, name="")
├── Writes nanosecond value to FPGA register
├── Synchronizes all subsequent RX/TX operations
└── Usage: PPS synchronization, network time protocol integration

Sample Timestamp Integration:
├── RX: sr.timeNs = packet timestamp from DMA header
├── TX: Supports future transmission time (scheduled TX)
└── Provides synchronized operation across multiple devices
```

---

## 5. Integration with SDR Software Ecosystem

### 5.1 SoapySDR Ecosystem Integration

The driver integrates seamlessly with SoapySDR-compatible applications:

#### 5.1.1 GNU Radio Integration

```
GNU Radio Application → SoapySDR Blocks
├── GrOsmoSDR Compat Layer: Translates osmocom device args → SoapySDR
└── Soapy Blocks:
    ├── Soapy Source (RX)
    │   ├── Device String: "driver=LiteXM2SDR"
    │   ├── Properties: freq, gain, samplerate, bandwidth, antenna
    │   └── Output: Stream of complex samples
    ├── Soapy Sink (TX)
    │   ├── Device String: "driver=LiteXM2SDR"
    │   ├── Input: Stream of complex samples
    │   └── Properties: freq, gain, samplerate, bandwidth, antenna
    └── Soapy Probe: Query device capabilities

GNU Radio usage:
    # Python code
    dev_args = "driver=LiteXM2SDR"
    sdr = gr_soapy.soapy_source("{}".format(dev_args), gr_soapy.SOAPY_SDR_RX,
                                 "SF32", "")
    sdr.set_frequency(2.4e9)
    sdr.set_gain(20)
    sdr.set_sample_rate(4e6)
```

#### 5.1.2 GQRX Integration

```
GQRX Radio Application
├── I/Q Input Source: SoapySDR
├── Device Selection: LiteXM2SDR
├── Control Interface:
│   ├── Frequency: Coarse & Fine tuning
│   ├── Gain: RF, IF, and BB sliders
│   ├── Filter: Bandwidth adjustment
│   └── Mode: USB, LSB, AM, FM, CW, etc.
└── Real-time Display:
    ├── Waterfall spectrogram
    ├── FFT magnitude
    ├── Audio demodulation
```

#### 5.1.3 CubicSDR Integration

```
CubicSDR Radio Application
├── Multi-threaded I/O streaming
├── SoapySDR device auto-discovery
├── Frequency-domain visualization
└── Real-time modulation analysis
```

#### 5.1.4 Custom Applications

```python
# Example: Simple FM receiver in Python
import SoapySDR
import numpy as np

# Create device
sdr = SoapySDR.Device({"driver": "LiteXM2SDR"})

# Configure RX
sdr.setSampleRate(SoapySDR.SOAPY_SDR_RX, 0, 256e3)
sdr.setFrequency(SoapySDR.SOAPY_SDR_RX, 0, 88.5e6)
sdr.setGain(SoapySDR.SOAPY_SDR_RX, 0, 30)
sdr.setBandwidth(SoapySDR.SOAPY_SDR_RX, 0, 200e3)

# Stream data
rx_stream = sdr.setupStream(SoapySDR.SOAPY_SDR_RX, 
                             SoapySDR.SOAPY_SDR_CF32, [0])
sdr.activateStream(rx_stream)

# Receive samples
samples = np.zeros(1024, dtype=np.complex64)
for i in range(100):
    sr = sdr.readStream(rx_stream, [samples], 1024)
    # Process samples...

sdr.deactivateStream(rx_stream)
sdr.closeStream(rx_stream)
```

### 5.2 Device Discovery and Enumeration

```
SoapySDRUtil Probe Command
$ SoapySDRUtil --probe="driver=LiteXM2SDR"

Output includes:
├── Device Identification
│   ├── Driver: LiteXM2SDR
│   ├── Hardware: R01
│   ├── Serial: XXXXXXXXXXXXXXXX (DNA ID)
│   └── Identification: LiteX-M2SDR Rev1.0
├── RX Channel 0
│   ├── Full duplex: Yes
│   ├── Native format: CF32
│   ├── Antennas: A_BALANCED
│   ├── Frequency Range: 0.27 - 6.0 GHz
│   ├── Sample Rates: [list of supported rates]
│   ├── Bandwidth: 0.2 - 56 MHz
│   └── Gain: -5 to +73 dB (with mode info)
├── RX Channel 1
│   └── [Same as channel 0]
├── TX Channel 0
│   ├── [Similar to RX with TX-specific parameters]
├── TX Channel 1
│   └── [Similar to RX with TX-specific parameters]
└── Hardware time: Supported
```

**Multiple Device Support**:
```
Finding Multiple M2SDR Boards:
$ SoapySDRUtil --find="driver=LiteXM2SDR"

Output:
[0] Device 0
    ├── driver=LiteXM2SDR
    ├── device=LiteX-M2SDR
    ├── path=/dev/m2sdr0
    ├── serial=1234abcd56781234
    └── label=LiteX-M2SDR /dev/m2sdr0 1234abcd...

[1] Device 1
    ├── driver=LiteXM2SDR
    ├── device=LiteX-M2SDR
    ├── path=/dev/m2sdr1
    ├── serial=1234abcd56781235
    └── label=LiteX-M2SDR /dev/m2sdr1 1234abcd...

Device Selection:
sdr = SoapySDR.Device({"driver": "LiteXM2SDR", "path": "/dev/m2sdr0"})
```

### 5.3 Remote/Networked Access

#### Etherbone/Ethernet Transport

```
Network Topology (LiteEth backend):
PC (LiteX-M2SDR Driver)
└── Ethernet
    └── M2SDR FPGA (Etherbone Server)

Configuration:
$ cmake -DUSE_LITEETH=ON ..
$ make

Driver Initialization:
sdr = SoapySDR.Device({"driver": "LiteXM2SDR", 
                       "eth_ip": "192.168.1.50"})

Etherbone Protocol:
├── Reliable packet delivery over UDP
├── Remote register read/write
├── Streaming data via custom UDP protocol
└── Default streaming ports: 1234 (Etherbone), 2345 (UDP)
```

### 5.4 Synchronization Capabilities

#### Network Time Protocol Integration

```
Hardware Time Features:
├── 64-bit nanosecond counters
├── Synchronized to ADC/DAC clock
├── Accessible via SoapySDR getHardwareTime() API
└── Use Cases:
    ├── PPS (1 PPS) synchronization for precise timing
    ├── Multi-board coherent operation
    ├── IEEE 1588 Precision Time Protocol (future)
    └── Time-tagged data recording

Example Synchronization:
import time
import SoapySDR

sdr = SoapySDR.Device({"driver": "LiteXM2SDR"})

# Synchronize to current system time
current_ns = int(time.time() * 1e9)
sdr.setHardwareTime(current_ns, "")

# Read back for verification
hw_ns = sdr.getHardwareTime("")
print(f"Hardware time: {hw_ns} ns")
```

### 5.5 Command-Line Integration

#### SoapySDR Utilities

```bash
# List all LiteXM2SDR devices
SoapySDRUtil --find="driver=LiteXM2SDR"

# Probe a specific device (show capabilities)
SoapySDRUtil --probe="driver=LiteXM2SDR,path=/dev/m2sdr0"

# Test RX capabilities
SoapySDRUtil --rx-rate=4e6 --rx-freq=2.4e9 --rx-gain=30 \
             --duration=5 --rx-channels=0 \
             "driver=LiteXM2SDR"

# Test TX capabilities
SoapySDRUtil --tx-rate=4e6 --tx-freq=2.4e9 --tx-gain=-10 \
             --duration=5 --tx-channels=0 \
             "driver=LiteXM2SDR"
```

### 5.6 Software Stack Compatibility

```
Application Layer
├── GNU Radio (via gr-osmosdr or gr-soapy)
├── GQRX (osmocom device support)
├── CubicSDR (SoapySDR native)
├── CSP+ (C++ API)
├── MATLAB/Simulink (via Comm Toolbox)
└── Custom Python/C++ Applications

SoapySDR Abstraction Layer
├── Device discovery
├── Configuration API
├── Streaming API
└── Hardware time API

Driver Implementation (SoapyLiteXM2SDR)
├── Device enumeration (findLiteXM2SDR)
├── Hardware initialization
├── AD9361 RF control
├── DMA/UDP streaming management
└── Sample format conversion

Hardware Abstraction
├── libm2sdr (M2SDR register access)
├── liblitepcie (PCIe DMA kernel interface)
├── libliteeth (Ethernet/Etherbone)
├── libad9361 (AD9361 RF chip driver)
└── SI5351 clock synthesizer control

FPGA Gateware
├── AD9361 RFIC interface
├── PCIe streaming core
├── Ethernet streaming core
├── DMA engine
└── Sample rate converter / filter banks

Hardware
├── M2SDR FPGA board
├── AD9361 transceiver
├── SI5351 clock generator
├── PCIe interface
└── Ethernet interface (optional)
```

### 5.7 Interoperability Notes

**Cross-Platform Support**:
- Linux: Primary development platform
- Windows: Via MinGW or WSL
- macOS: Limited (requires compatible FPGA interface)

**Python Compatibility**:
- SoapySDR 0.2.1+
- NumPy for array handling
- Python 3.6+

**C++ Compatibility**:
- GCC/Clang with C++17 support
- SoapySDR development headers

**Standard Protocols**:
- Etherbone (RFC-ORG-OPEN-DEVICES-0009)
- Standard IEEE 754 floating-point (CF32)
- PCIe Gen3 (via LitePCIe)
- Ethernet (1 Gbps via LiteEth)

---

## 6. Key Integration Points

### 6.1 Init/Config Flow

```
Application
    ↓
SoapySDR::Device("driver=LiteXM2SDR")
    ↓
findLiteXM2SDR() → Device enumeration
    ↓
makeLiteXM2SDR() → Constructor
    ├── Open PCIe device (/dev/m2sdrX) or Etherbone connection
    ├── Initialize AD9361 RF chip via SPI
    ├── Configure SI5351 clock synthesizer
    ├── Set up DMA/UDP streaming infrastructure
    └── Initialize default configuration (1T1R, 30.72 Msps)
    ↓
Application can now call device configuration methods
```

### 6.2 Streaming Flow

```
setupStream()
    ├── Allocate DMA controller (PCIe) or UDP socket (Ethernet)
    ├── Initialize buffer management
    └── Return stream handle

activateStream()
    ├── Apply RF configuration to AD9361
    ├── Enable DMA/UDP data path
    └── Start hardware I/O

readStream() / writeStream()
    ├── Poll for I/O readiness
    ├── Transfer data with format conversion
    ├── Manage partial samples (remainder buffer)
    └── Track hardware time via packet headers

deactivateStream()
    ├── Flush remaining data
    ├── Disable DMA/UDP engines
    └── Preserve state

closeStream()
    ├── Clean up DMA controllers
    ├── Free allocated memory
    └── Mark stream as closed
```

### 6.3 Configuration State Management

```
SoapyLiteXM2SDR maintains caches:
├── _cachedSampleRates[direction] → Current sample rate
├── _cachedFreqValues[direction][channel][name] → Frequencies
├── _cachedGainValues[direction][channel][name] → Gains
├── _cachedAntValues[direction][channel] → Antenna selections
├── _rx_stream / _tx_stream → Stream state
└── _mutex → Thread synchronization

Configuration propagation:
App → setFrequency() → Cache update → AD9361 register write
   → ad9361_set_tx_lo_freq() or ad9361_set_rx_lo_freq()
   → SPI transaction via m2sdr_ad9361_spi_write()
   → RF chip synthesizer update
```

---

## Summary

The LiteX-M2SDR SoapySDR driver represents a complete, production-grade integration of a high-performance FPGA-based SDR platform into the open-source SDR software ecosystem. Its architecture provides:

1. **Abstraction**: Clean separation between hardware specifics and standard SoapySDR APIs
2. **Flexibility**: Dual transport backends (PCIe for local, Ethernet for remote)
3. **Performance**: Direct DMA streaming with zero-copy buffer access
4. **Compatibility**: Works seamlessly with GNU Radio, GQRX, and custom applications
5. **Precision**: Hardware time stamping for synchronized multi-board operation
6. **Configurability**: Compile-time transport selection and runtime parameter flexibility

The driver successfully bridges the gap between the sophisticated M2SDR hardware platform and the diverse ecosystem of SDR software applications, making the board accessible to engineers and researchers worldwide.

