# LiteX M2SDR - Streaming Protocol Analysis Index

## Quick Navigation

This comprehensive streaming protocol analysis covers all aspects of data transport in the LiteX M2SDR platform.

### Main Document Location
- **Full Analysis:** `/home/user/litex_m2sdr/STREAMING_PROTOCOL_ANALYSIS.md` (919 lines)

---

## Analysis Sections

### 1. SAMPLE DATA FORMATS (I/Q ENCODING)
- 16-bit mode (native format): 12-bit ADC + sign extension
- 8-bit mode (compressed): 2:1 compression for high-speed operation
- GPIO integration: 4-bit GPIO packed into I/Q data
- SoapySDR format: CF32 (Complex Float 32-bit) support
- **Lines:** 1-225

### 2. METADATA AND TIMESTAMPS
- DMA header structure: 128-bit (sync word + timestamp)
- Header insertion/extraction pipeline: FSM-based state machine
- Timestamp configuration: Frame cycles and boundary signals
- Time synchronization: 100MHz reference clock from SI5351
- **Lines:** 226-330

### 3. PACKET STRUCTURE
- DMA layout definition: 64-bit payload + control signals
- PCIe DMA packet structure: Circular buffer organization
- Etherbone packet format: UDP payload with record structure
- Control signals and handshaking: AXI-Stream protocol
- **Lines:** 331-445

### 4. FLOW CONTROL MECHANISMS
- DMA counter-based flow control: Three-counter tracking system (hw/sw/user)
- Polling-based readiness: Event-driven notification with timeout
- FIFO-based buffering control: Hardware status monitoring
- Burst length control: Configurable frame cycles (0 to 2^32-1)
- **Lines:** 446-575

### 5. BURST MODE OPERATION
- Burst signaling protocol: SoapySDR flags (END_BURST, OVERFLOW, etc.)
- Burst end signaling: Explicit termination on RX/TX
- Burst sample counting: Per-stream sample tracking
- **Lines:** 576-680

### 6. CONTINUOUS STREAMING MODE
- Stream activation for continuous operation: Initialization sequence
- Continuous data flow: Circular buffer circulation
- Zero-copy operation: MMAP buffer setup
- Channel selection: 1T1R vs 2T2R modes
- Sample rate configuration: 61.44 MSPS base, 122.88 MSPS oversampling
- **Lines:** 681-815

### 7. PROTOCOL VERSIONING
- API version: "1.0" semantic versioning
- Feature capability flags: Hardware capability reporting
- DMA header version indicator: Compile-time toggles
- Build configuration variants: PCIe, Ethernet, Hybrid options
- **Lines:** 816-895

### 8. IMPLEMENTATION SUMMARY & PERFORMANCE
- Data path architecture: Complete signal flow diagram
- Key protocol features: Summary of all major capabilities
- Throughput limits: PCIe Gen2 x4 and Ethernet performance
- Latency characteristics: Timing analysis
- Memory usage: Buffer sizing guidelines
- **Lines:** 896-919

---

## Key Technical Specs

### Data Format Details
- **ADC Resolution:** 12-bit (AD9361)
- **Working Format:** 16-bit (sign-extended)
- **Compressed Format:** 8-bit (automatic selection above 61.44 MSPS)
- **DMA Word Width:** 64-bit
- **Header Size:** 16 bytes (sync word + timestamp)

### Throughput Specifications
- **PCIe Gen2 x4:** 3.932 Gbps (61.44 MSPS, 2T2R, 16-bit)
- **PCIe Oversampling:** 7.864 Gbps (122.88 MSPS, 2T2R, 16-bit)
- **Ethernet 1000BaseX:** 700-800 Mbps effective

### Protocol Features
- **Timestamp Resolution:** Nanosecond (64-bit)
- **Sync Word:** 0x5aa55aa55aa55aa5
- **Frame Cycles:** Default 1022 words, configurable
- **DMA Buffers:** Multiple circular buffers with zero-copy support
- **Channels:** 1T1R (single) or 2T2R (dual) selectable
- **Time Base:** 100 MHz SI5351 clock generator

---

## File Cross-References

### Gateware (Hardware Protocol Implementation)
- **gpio.py:** I/Q data format and GPIO packing/unpacking
- **bitmode.py:** 12-bit to 8-bit format conversion
- **header.py:** DMA header insertion/extraction FSM
- **ad9361/core.py:** Complete RFIC pipeline with stream endpoints

### Software (Host Interface)
- **LiteXM2SDRStreaming.cpp:** SoapySDR streaming API implementation
- **litepcie_dma.c:** PCIe DMA buffer management
- **litepcie_dma.h:** DMA library public interface
- **etherbone.h:** Ethernet protocol packet definitions
- **csr.h:** Hardware register map and CSR definitions

### Build Configuration
- **litex_m2sdr.py:** SoC architecture and capability definition
- **build.py:** Build system with feature flags

---

## Usage Scenarios

### Streaming from Device (RX)
1. Initialize stream with `setupStream(SOAPY_SDR_RX, ...)`
2. Activate with `activateStream(stream)`
3. Read buffers with `acquireReadBuffer(stream, ...)`
4. Process data
5. Release buffers and deactivate

**Data Path:** AD9361 → PHY → BitMode → CDC → Header → DMA → Host

### Transmitting to Device (TX)
1. Initialize stream with `setupStream(SOAPY_SDR_TX, ...)`
2. Activate with `activateStream(stream)`
3. Acquire write buffer with `acquireWriteBuffer(stream, ...)`
4. Fill with samples
5. Release with `releaseWriteBuffer(stream, ...)`

**Data Path:** Host → DMA → Header → CDC → BitMode → PHY → AD9361

### Burst Operation
- Set `SOAPY_SDR_END_BURST` flag on last sample
- On RX: Hardware signals `END_BURST` when stream deactivated
- Enables synchronized TX/RX measurement and testing

### Continuous Operation
- No burst flags used
- Circular buffers continuously filled/consumed
- Supports indefinite streaming until deactivation
- Zero-copy for optimal throughput

---

## Key Data Structures

### I/Q Sample Layout (RX)
```
64-bit word = [QB:16 | IB:16 | QA:16 | IA:16]
- IA: Channel A In-phase (RX1 or TX1)
- QA: Channel A Quadrature
- IB: Channel B In-phase (RX2 or TX2)
- QB: Channel B Quadrature
Range: -2048 to +2047 (12-bit signed)
```

### DMA Header (16 bytes)
```
Bytes 0-7:   Sync Word = 0x5aa55aa55aa55aa5
Bytes 8-15:  Timestamp = 64-bit nanoseconds
```

### Frame Structure
```
Header (64-bit)
Timestamp (64-bit)
Data Cycle 0 (64-bit)
Data Cycle 1 (64-bit)
...
Data Cycle N (64-bit) [frame_cycles determines N]
```

---

## Performance Characteristics

### Throughput
- **Max RX:** 61.44 MSPS × 4 samples/word × 16-bit = 3.932 Gbps
- **PCIe Headroom:** 6 Gbps available, ~40% overhead margin
- **Oversampling:** 122.88 MSPS possible with 8-bit mode

### Latency
- Frame Processing: 1-10 μs (per 64-bit word)
- DMA Transaction: 10-100 μs (buffer dependent)
- Poll Timeout: Up to 100 ms (configurable)
- Timestamp Resolution: 10 ns

### Buffer Sizing
- Typical DMA Buffers: 4-16 MB each (RX + TX)
- Frame Count: 2-32 selectable
- Total Memory: ~8-32 MB for DMA region

---

## Compatibility Notes

- **API Version:** 1.0 (stable)
- **Transport Options:** PCIe (primary), Ethernet (experimental)
- **Backward Compatible:** Via feature flags and capability reporting
- **SoapySDR Compatible:** Full SDR API support

---

## Related Documentation

- Main README: `/home/user/litex_m2sdr/README.md`
- SoapySDR Analysis: `/home/user/litex_m2sdr/README_SOAPYSDR_ANALYSIS.md`
- Clock Architecture: `/home/user/litex_m2sdr/README_CLOCK_ANALYSIS.md`
- Hardware Details: Visit [Enjoy-Digital Shop](https://enjoy-digital-shop.myshopify.com/)

---

**Last Updated:** 2025-11-17
**Analysis Scope:** Complete gateware and software streaming protocol implementation
