# LiteX-M2SDR Comprehensive Data Flow Analysis

## Executive Summary
The LiteX-M2SDR system implements a sophisticated data flow architecture for streaming RF samples from an AD9361 RFIC to the host via PCIe/Ethernet. Data flows through multiple clock domains with careful synchronization, undergoes format conversions, and leverages DMA for efficient host access.

---

## 1. RF Signal Path from AD9361 to Host

### 1.1 Complete RX Data Flow Path

```
┌──────────────┐
│   AD9361     │ (RFIC Domain - ~245.76MHz rfic_clk)
│   Receiver   │
│   12-bit I/Q │
└──────┬───────┘
       │ RX_D[5:0] DDR + RX_FRAME + RX_CLK
       ▼
┌──────────────────────────────────────────────────────────┐
│ AD9361PHY (Physical Layer)                               │
│ - IBUFDS input buffers for LVDS signals                  │
│ - IDDR deasserializers (DDR mode)                        │
│ - 4-way interleaving (1R1T mode) or 8-way (2R2T mode)   │
│ - Assembles 12-bit I/Q samples: ia, qa, ib, qb          │
│ - Outputs: phy_layout (12-bit per channel, 4 channels)  │
└──────┬───────────────────────────────────────────────────┘
       │ valid, ready (Streaming handshake)
       ▼
┌──────────────────────────────────────────────────────────┐
│ GPIORXPacker (GPIO Insertion)                            │
│ - Packs 4 GPIO inputs into spare 4 bits [15:12]         │
│ - IA[15:12] = GPIO i1 (first edge)                      │
│ - IB[15:12] = GPIO i2 (second edge)                     │
│ - Converts: phy_layout → dma_layout(64)                 │
└──────┬───────────────────────────────────────────────────┘
       │ dma_layout(64): [63:48]=QB, [47:32]=IB, 
       │                 [31:16]=QA, [15:0]=IA
       ▼
┌──────────────────────────────────────────────────────────┐
│ RX Clock Domain Crossing (CDC)                           │
│ - Domain: rfic → sys                                    │
│ - Gray-coded handshake for safe CDC                     │
│ - Synchronizes valid/ready across clock domains         │
│ - Input: dma_layout(64) @ rfic_clk                      │
│ - Output: dma_layout(64) @ sys_clk                      │
└──────┬───────────────────────────────────────────────────┘
       │ (now in sys domain @125MHz)
       ▼
┌──────────────────────────────────────────────────────────┐
│ RX BitMode Converter (Optional)                          │
│ - 16-bit mode: passthrough (12-bit data unchanged)      │
│ - 8-bit mode: 64→32 bit converter                       │
│   - Extracts 8-bit samples from bits [11:4]            │
│   - Sign-extends to 12-bit values                       │
│   - Reduces data rate by 50%                            │
│ - CSR controlled (bitmode register)                     │
└──────┬───────────────────────────────────────────────────┘
       │ dma_layout(64)
       ▼
┌──────────────────────────────────────────────────────────┐
│ RX Buffer (Stream Buffer)                                │
│ - Synchronous FIFO for timing closure                   │
│ - Depth: typically 1-2 words                            │
│ - Maintains valid/ready protocol                        │
└──────┬───────────────────────────────────────────────────┘
       │ dma_layout(64) @ sys_clk
       ▼
┌──────────────────────────────────────────────────────────┐
│ Crossbar Demultiplexer                                   │
│ - 3-port mux (PCIe/Ethernet/SATA sources)              │
│ - Selectable routing via CSR                            │
│ - Default: RX routed to PCIe DMA (sel=0)               │
└──────┬───────────────────────────────────────────────────┘
       │ dma_layout(64)
       ▼
┌──────────────────────────────────────────────────────────┐
│ RX Header Inserter                                       │
│ - Inserts 64-bit header word (synchronized to frame)    │
│ - Inserts 64-bit timestamp from TimeGenerator           │
│ - Frame period configurable via CSR                     │
│ - Marks frame start (first) and end (last) signals      │
└──────┬───────────────────────────────────────────────────┘
       │ Timestamped data frames
       ▼
┌──────────────────────────────────────────────────────────┐
│ LitePCIe DMA Writer (PCIe Gen2 x1)                       │
│ - Receives stream via dma_layout(64) @ sys_clk          │
│ - Data Width: 64-bit                                     │
│ - Buffering: 8KB DMA FIFO at FPGA interface             │
│ - Monitors hw_count and sw_count for flow control       │
│ - Generates write requests to host via PCIe             │
└──────┬───────────────────────────────────────────────────┘
       │ PCIe Write TLP packets
       ▼
┌──────────────────────────────────────────────────────────┐
│ PCIe Endpoint to Host CPU Memory                        │
│ - PCIe link gen2 (5.0 GT/s)                             │
│ - 1 lane max throughput: ~400 MB/s effective            │
│ - DMA transfers to host DDR memory                      │
└──────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│ Host-side DMA Ring Buffer                                │
│ - 256 buffers × 8192 bytes = 2 MB total                 │
│ - Zero-copy mmap support                                │
│ - Ring buffer with hw_count (FPGA) and sw_count (host)  │
│ - User application reads via litepcie_dma_next_read_buffer()
└──────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│ User Application (m2sdr_record, etc.)                    │
│ - Processes IQ samples                                   │
│ - Writes to file or network                             │
│ - Monitors throughput and timestamps                    │
└──────────────────────────────────────────────────────────┘
```

### 1.2 Complete TX Data Flow Path

```
┌──────────────────────────────────────────────────────────┐
│ User Application (m2sdr_play, etc.)                      │
│ - Reads samples from file or generates them             │
│ - Writes to DMA ring buffer                             │
└──────┬───────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│ Host-side DMA Ring Buffer (TX)                           │
│ - 256 buffers × 8192 bytes = 2 MB total                 │
│ - Zero-copy mmap support                                │
│ - Write via litepcie_dma_next_write_buffer()            │
└──────┬───────────────────────────────────────────────────┘
       │ PCIe Write TLP packets from host
       ▼
┌──────────────────────────────────────────────────────────┐
│ LitePCIe DMA Reader (PCIe Gen2 x1)                       │
│ - Receives data from host via PCIe                       │
│ - Data Width: 64-bit                                     │
│ - Buffering: 8KB DMA FIFO at FPGA interface             │
│ - Monitors hw_count and sw_count for flow control       │
│ - Generates ready signals for stream protocol           │
└──────┬───────────────────────────────────────────────────┘
       │ dma_layout(64) @ sys_clk
       ▼
┌──────────────────────────────────────────────────────────┐
│ TX Header Extractor                                      │
│ - Extracts 64-bit header word (synchronized to frame)    │
│ - Extracts 64-bit timestamp                             │
│ - Strips frame markers (first) and (last) signals       │
│ - CSR configurable enable                              │
└──────┬───────────────────────────────────────────────────┘
       │ dma_layout(64)
       ▼
┌──────────────────────────────────────────────────────────┐
│ Crossbar Multiplexer                                     │
│ - 3-port mux (PCIe/Ethernet/SATA sources)              │
│ - Selectable routing via CSR                            │
│ - Default: TX routed from PCIe DMA (sel=0)             │
└──────┬───────────────────────────────────────────────────┘
       │ dma_layout(64)
       ▼
┌──────────────────────────────────────────────────────────┐
│ TX Buffer (Stream Buffer)                                │
│ - Synchronous FIFO for timing closure                   │
│ - Depth: typically 1-2 words                            │
│ - Maintains valid/ready protocol                        │
└──────┬───────────────────────────────────────────────────┘
       │ dma_layout(64) @ sys_clk
       ▼
┌──────────────────────────────────────────────────────────┐
│ TX BitMode Converter (Optional)                          │
│ - 16-bit mode: passthrough (12-bit data unchanged)      │
│ - 8-bit mode: 32→64 bit converter                       │
│   - Extracts 8-bit samples from bits [11:4]            │
│   - Sign-extends to 12-bit values                       │
│   - Doubles data rate by 2×                             │
│ - CSR controlled (bitmode register)                     │
└──────┬───────────────────────────────────────────────────┘
       │ dma_layout(64)
       ▼
┌──────────────────────────────────────────────────────────┐
│ TX Clock Domain Crossing (CDC)                           │
│ - Domain: sys → rfic                                    │
│ - Gray-coded handshake for safe CDC                     │
│ - Synchronizes valid/ready across clock domains         │
│ - Input: dma_layout(64) @ sys_clk                       │
│ - Output: dma_layout(64) @ rfic_clk                     │
└──────┬───────────────────────────────────────────────────┘
       │ (now in rfic domain @245.76MHz)
       ▼
┌──────────────────────────────────────────────────────────┐
│ GPIOTXUnpacker (GPIO Extraction)                         │
│ - Extracts 4 GPIO outputs from spare 4 bits [15:12]    │
│ - IA[15:12] = GPIO o1 (first edge)                     │
│ - QA[15:12] = Tristate oe1 (first edge)                │
│ - IB[15:12] = GPIO o2 (second edge)                    │
│ - QB[15:12] = Tristate oe2 (second edge)               │
│ - Converts: dma_layout(64) → phy_layout                │
└──────┬───────────────────────────────────────────────────┘
       │ phy_layout: ia, qa, ib, qb (12-bit per channel)
       ▼
┌──────────────────────────────────────────────────────────┐
│ AD9361PHY (Physical Layer - TX)                          │
│ - Latches TX samples when tx_count == 0 (every 4 cycles)│
│ - Serializes to 6-bit DDR data (TX_D[5:0])             │
│ - Sequence: MSBs then LSBs, I and Q interleaved        │
│ - ODDR serializers (DDR mode)                           │
│ - OBUFDS output buffers for LVDS signals                │
│ - Generates TX_FRAME strobe signal (50% duty cycle)     │
│ - Generates TX_CLK feedback clock                       │
└──────┬───────────────────────────────────────────────────┘
       │ TX_D[5:0] DDR + TX_FRAME + TX_CLK
       ▼
┌──────────────┐
│   AD9361     │ (RFIC Domain)
│   Transmitter│ (Accepts 12-bit I/Q samples)
│   12-bit I/Q │
└──────────────┘
```

---

## 2. Sample Data Format and Conversions

### 2.1 AD9361 Native Format (at PHY)

**PHY Layout (12-bit samples):**
```
Wire Format (4 × 12-bit samples):
┌─────────────────────────────────────┐
│ ia[11:0] │ qa[11:0] │ ib[11:0] │ qb[11:0] │
└─────────────────────────────────────┘

Sample Order (RX Data Assembly):
1R1T Mode (Single Receiver, Single Transmitter):
  - ia: First I sample (MSBs then LSBs)
  - qa: First Q sample (MSBs then LSBs)
  - ib: Second I sample (MSBs then LSBs)
  - qb: Second Q sample (MSBs then LSBs)
  - 4-way interleaving: I_MSB, Q_MSB, I_LSB, Q_LSB over 4 RFIC clocks

2R2T Mode (Dual Receiver, Dual Transmitter):
  - ia: Channel 1 I sample (MSBs then LSBs)
  - qa: Channel 1 Q sample (MSBs then LSBs)
  - ib: Channel 2 I sample (MSBs then LSBs)
  - qb: Channel 2 Q sample (MSBs then LSBs)
  - 8-way interleaving: I1_MSB, Q1_MSB, I1_LSB, Q1_LSB, 
                        I2_MSB, Q2_MSB, I2_LSB, Q2_LSB over 4 RFIC clocks

Data Representation:
  - Two's complement signed integers
  - 12-bit resolution: range [-2048, 2047]
```

### 2.2 DMA Format (after GPIO packing/unpacking)

**DMA Layout (64-bit words, after CDC):**
```
Bit Layout in 64-bit word:
┌──────────────────────────────────────────────────────────┐
│ 63:48           │ 47:32           │ 31:16           │ 15:0│
│ QB[15:0]        │ IB[15:0]        │ QA[15:0]        │ IA[15:0] │
├─────────────────┼─────────────────┼─────────────────┼──────────┤
│ S[15:12] D[11:0]│ S[15:12] D[11:0]│ S[15:12] D[11:0]│ S[15:12] D[11:0] │
└──────────────────────────────────────────────────────────┘

Where:
  - D[11:0] = 12-bit I/Q sample data
  - S[15:12] = Sign-extension bits (replicate bit 11)
  - [15:12] bits available for GPIO packing/unpacking

RX Path with GPIO Packing:
┌──────────────────────────────────────────────────────────┐
│ Bit Layout After GPIO Packing:                           │
├──────────────────────────────────────────────────────────┤
│ QB[11:0] │ 0000 │ IB[11:0] │ i2[3:0] │ QA[11:0] │ 0000 │ IA[11:0] │ i1[3:0] │
│ (63:52)  │(51:48)│(47:36)   │(35:32) │ (31:20)  │(19:16)│(15:4)    │ (3:0)   │
└──────────────────────────────────────────────────────────┘
  - i1 = GPIO inputs on first RFIC clock edge
  - i2 = GPIO inputs on second RFIC clock edge

TX Path with GPIO Unpacking:
┌──────────────────────────────────────────────────────────┐
│ Bit Layout with GPIO in [15:12]:                         │
├──────────────────────────────────────────────────────────┤
│ QB[11:0] │ oe2[3:0] │ IB[11:0] │ o2[3:0] │ QA[11:0] │ oe1[3:0] │ IA[11:0] │ o1[3:0] │
│ (63:52)  │(51:48)   │(47:36)   │(35:32) │ (31:20)  │(19:16)  │(15:4)    │ (3:0)   │
└──────────────────────────────────────────────────────────┘
  - o1 = GPIO outputs on first RFIC clock edge
  - oe1 = GPIO tristate enables on first RFIC clock edge
  - o2 = GPIO outputs on second RFIC clock edge
  - oe2 = GPIO tristate enables on second RFIC clock edge
```

### 2.3 Bitmode Conversions

**16-bit Mode (Native):**
```
Input:  dma_layout(64) → [63:0] = QB[15:0] | IB[15:0] | QA[15:0] | IA[15:0]
Output: dma_layout(64) → [63:0] = QB[15:0] | IB[15:0] | QA[15:0] | IA[15:0]
Operation: Passthrough (no conversion)
Sample Rate: Unchanged (e.g., 61.44 MSPS for default config)
```

**8-bit Mode (RX Path):**
```
Input:  dma_layout(64) @ 61.44 MHz equivalent rate
        64-bit word every clock
        Contains 4 × 16-bit I/Q samples

Output: dma_layout(64) @ 30.72 MHz equivalent rate
        Data is decimated: only 2 × 16-bit samples per word

Conversion:
  rx_bitmode.conv = stream.Converter(32, 64)  # Upsample 32→64 bits
  
  In 8-bit mode:
    Input bits [11:4] extracted from each 16-bit field
    Sign-extended to 12-bit: bits [11:0]
    Positioned into upper nibble: output[15:4]
    
  Example:
    Input 16-bit: 0xABC (12-bit signed = -1348 in 2's complement)
    Extract [11:4]: 0xAB (8 bits)
    Sign-extend to 12-bit: 0xFAB (12-bit signed)
    Output: 0xFAB0 (positioned in [15:4])

Sample Count per Clock:
  16-bit: 4 samples/clock (ia, qa, ib, qb)
  8-bit:  2 samples/clock (reduced by factor of 2)
```

**8-bit Mode (TX Path):**
```
Input:  dma_layout(64) @ 30.72 MHz equivalent rate
        64-bit word every clock
        Contains 2 × 16-bit I/Q samples

Output: dma_layout(64) @ 61.44 MHz equivalent rate
        Data is interpolated: 4 × 16-bit samples per word

Conversion:
  tx_bitmode.conv = stream.Converter(64, 32)  # Downsample 64→32 bits
  
  In 8-bit mode:
    Input bits [15:4] extracted from each 16-bit field
    Positioned into bits [7:0] as 8-bit output
    
  Example:
    Input 16-bit: 0xFAB0 (in [15:4])
    Extract [15:4]: 0xFAB (12-bit signed)
    Lower 8 bits: 0xAB
    Output: 0xAB (positioned in [7:0])
```

### 2.4 Data Format in DMA Buffers

**Memory Layout in 8KB DMA Buffer:**
```
Without Headers:
┌─────────────────────────────────────────────────────────┐
│ 64-bit Word 0 │ 64-bit Word 1 │ ... │ 64-bit Word 1023 │
│ [7:0] IA      │              │     │                  │
│ [15:8] QA     │              │     │                  │
│ [23:16] IB    │              │     │                  │
│ [31:24] QB    │              │     │                  │
│ [39:32] IA    │              │     │                  │
│ [47:40] QA    │              │     │                  │
│ [55:48] IB    │              │     │                  │
│ [63:56] QB    │              │     │                  │
└─────────────────────────────────────────────────────────┘
Buffer Size: 8192 bytes = 1024 × 64-bit words
Sample Count (16-bit mode): 1024 × 4 samples = 4096 samples = 2048 IQ pairs

With Headers (Optional):
┌────────────────────────────────────────────────────────┐
│ Header Sync Word (64-bit): 0x5AA55AA55AA55AA5          │
│ Timestamp (64-bit): Current system time                │
│ ─────── Frame Data ────────                           │
│ Sample 0 (64-bit): IA[15:0]|QA[15:0]|IB[15:0]|QB[15:0]│
│ ...                                                    │
│ Sample N (64-bit): IA[15:0]|QA[15:0]|IB[15:0]|QB[15:0]│
└────────────────────────────────────────────────────────┘
Frame period: Configurable in CSR (default: 1024 words)
```

### 2.5 Sign Extension Details

```python
def _sign_extend(data, nbits=16):
    """Extend data to nbits by replicating MSB."""
    return Cat(data, Replicate(data[-1], nbits - len(data)))

Example for 12-bit to 16-bit:
  Input (12-bit): 0xFFF (all 1s, = -1 in signed)
  MSB (bit 11): 1
  Output: 0xFFFF (sign-extended to 16-bit)
  
  Input (12-bit): 0x7FF (max positive, = 2047)
  MSB (bit 11): 0
  Output: 0x07FF (zero-padded to 16-bit, = 2047)

In GPIO Packing:
  12-bit I/Q sample stored in 16-bit field
  Bits [11:0] contain data
  Bits [15:12] zeroed or contain GPIO
```

---

## 3. DMA Buffer Management

### 3.1 DMA Buffer Configuration

**Kernel-side Configuration (`config.h`):**
```c
#define DMA_BUFFER_PER_IRQ     8      // Interrupt every 8 buffers
#define DMA_BUFFER_COUNT       256    // Total number of buffers
#define DMA_BUFFER_SIZE        8192   // Size of each buffer in bytes
#define DMA_BUFFER_TOTAL_SIZE  (256 * 8192 = 2MB)  // Total buffer pool
```

**Memory Layout:**
```
┌──────────────────────────────────────────────────────┐
│ Host DDR Memory (DMA Buffers)                        │
├──────────────────────────────────────────────────────┤
│ PCIe RX Buffers (from FPGA): 128 buffers × 8KB      │
│ ├─ Buffer 0 (8192 bytes)                            │
│ ├─ Buffer 1 (8192 bytes)                            │
│ ├─ ...                                              │
│ └─ Buffer 127 (8192 bytes)                          │
│                                                      │
│ PCIe TX Buffers (to FPGA): 128 buffers × 8KB        │
│ ├─ Buffer 0 (8192 bytes)                            │
│ ├─ Buffer 1 (8192 bytes)                            │
│ ├─ ...                                              │
│ └─ Buffer 127 (8192 bytes)                          │
└──────────────────────────────────────────────────────┘
```

### 3.2 Ring Buffer Management

**DMA Ring Buffer Structure (Software Side):**
```
struct litepcie_dma_ctrl {
    // Ring buffer state
    int64_t reader_hw_count;     // HW pointer (how much HW has written)
    int64_t reader_sw_count;     // SW pointer (how much SW has read)
    
    int64_t writer_hw_count;     // HW pointer (how much HW has read for TX)
    int64_t writer_sw_count;     // SW pointer (how much SW has written for TX)
    
    // Available buffers
    unsigned buffers_available_read;   // Ready to read (RX direction)
    unsigned buffers_available_write;  // Ready to write (TX direction)
    
    unsigned usr_read_buf_offset;      // Current RX buffer offset in ring
    unsigned usr_write_buf_offset;     // Current TX buffer offset in ring
    
    // Memory
    char *buf_rd;                // RX buffer pointer (FPGA→host)
    char *buf_wr;                // TX buffer pointer (host→FPGA)
    
    // Modes
    uint8_t zero_copy;           // 1 = mmap, 0 = copy
};
```

**Ring Buffer Accounting:**
```
RX Path (FPGA → Host):
┌──────────────────────────────────────────────────┐
│ Available Buffers = writer_hw_count - writer_sw_count
│                                                  │
│ writer_hw_count: incremented by FPGA when data  │
│                  written to ring buffer         │
│                                                  │
│ writer_sw_count: incremented by host when data  │
│                  is consumed                    │
│                                                  │
│ Circular indexing: buffer_idx = count % 256    │
└──────────────────────────────────────────────────┘

TX Path (Host → FPGA):
┌──────────────────────────────────────────────────┐
│ Available Buffers = (DMA_BUFFER_COUNT/2) -       │
│                    (reader_sw_count -reader_hw_count)
│                                                  │
│ reader_hw_count: incremented by FPGA when data  │
│                  read from ring buffer          │
│                                                  │
│ reader_sw_count: incremented by host when data  │
│                  is written to buffer           │
│                                                  │
│ Circular indexing: buffer_idx = count % 256    │
└──────────────────────────────────────────────────┘
```

### 3.3 Zero-Copy vs Buffered Mode

**Zero-Copy Mode (mmap):**
```c
// Kernel maintains DMA buffers in fixed memory
dma->buf_rd = mmap(NULL, DMA_BUFFER_TOTAL_SIZE, 
                   PROT_READ | PROT_WRITE,
                   MAP_SHARED, fd, 
                   dma_info.dma_rx_buf_offset);

// Direct memory access - no copy required
char *buf = litepcie_dma_next_read_buffer(dma);
// buf points directly into kernel DMA buffer
use_data(buf, DMA_BUFFER_SIZE);
```

**Buffered Mode (copy):**
```c
// User allocates local buffers
dma->buf_rd = calloc(1, DMA_BUFFER_TOTAL_SIZE);

// Read from kernel via read() syscall
read(dma->fds.fd, dma->buf_rd, DMA_BUFFER_TOTAL_SIZE);

// Data is copied from kernel buffer to user buffer
```

### 3.4 Buffer Flow Control

**Polling Mechanism:**
```c
struct pollfd fds;
fds.fd = device_fd;
fds.events = POLLOUT;  // TX ready
fds.events = POLLIN;   // RX ready

int ret = poll(&fds, 1, 100);  // 100ms timeout

if (fds.revents & POLLIN) {
    // RX buffers available - read data
    litepcie_dma_writer(fd, 1, &hw_count, &sw_count);
    buffers_available = hw_count - sw_count;
}

if (fds.revents & POLLOUT) {
    // TX buffers available - write data
    litepcie_dma_reader(fd, 1, &hw_count, &sw_count);
    buffers_available = (count/2) - (sw_count - hw_count);
}
```

**Interrupt Control:**
```
DMA_BUFFER_PER_IRQ = 8
- FPGA generates interrupt after every 8 buffers transferred
- Wakes up poll() which processes available data
- Reduces interrupt rate while maintaining latency
```

---

## 4. Streaming Architecture

### 4.1 LiteX Stream Protocol

**Basic Handshake:**
```verilog
// Producer (source) → Consumer (sink)
if (source.valid & source.ready) begin
    // Data transfer occurs
    data_received = source.data;
end

// Flow control:
// - source.valid: "I have data ready"
// - sink.ready: "I can accept data"
// - Transfer: only when both signals are high
```

**Stream Endpoint Layout:**
```python
stream.Endpoint(dma_layout(64)) contains:
  .valid      - 1 bit, signal from producer
  .ready      - 1 bit, signal from consumer
  .first      - 1 bit, marks first sample in frame (header mode)
  .last       - 1 bit, marks last sample in frame
  .data[63:0] - 64-bit payload (4 × 16-bit I/Q samples)
  .error      - 1 bit, error flag (optional)
```

### 4.2 Data Flow Pipeline

**AD9361RFIC Data Pipeline (RX):**
```
self.rx_pipeline = stream.Pipeline(
    gpio_rx_packer,        # GPIO packing @ rfic clock
    rx_cdc,                # Clock domain crossing (rfic→sys)
    rx_bitmode,            # Optional bitmode conversion
    rx_buffer,             # FIFO buffer
    self.source,           # Output endpoint
)
```

**AD9361RFIC Data Pipeline (TX):**
```
self.tx_pipeline = stream.Pipeline(
    self.sink,             # Input endpoint
    tx_buffer,             # FIFO buffer
    tx_bitmode,            # Optional bitmode conversion
    tx_cdc,                # Clock domain crossing (sys→rfic)
    gpio_tx_unpacker,      # GPIO unpacking @ rfic clock
)
```

**System-Level Data Flow:**
```
PCIe DMA0 → Crossbar Mux → Header TX Extractor → AD9361 TX Pipeline → AD9361PHY
                                ↑
                    (RX path returns here)

AD9361PHY → AD9361 RX Pipeline → Header RX Inserter → Crossbar Demux → PCIe DMA0
                                                           ↓
                            (Can also route to Ethernet/SATA)
```

### 4.3 Crossbar Routing

**Crossbar Configuration (3-input Mux/Demux):**
```
TX Path (Mux):
  Input 0: PCIe DMA source (pcie_dma0.source)
  Input 1: Ethernet UDP source (eth_tx_streamer.source)
  Input 2: SATA source (reserved)
  Output: Header TX sink (header.tx.sink)
  
  Selection: crossbar.mux.sel (CSR controlled)

RX Path (Demux):
  Input: Header RX source (header.rx.source)
  Output 0: PCIe DMA sink (pcie_dma0.sink)
  Output 1: Ethernet UDP sink (eth_rx_streamer.sink)
  Output 2: SATA sink (reserved)
  
  Selection: crossbar.demux.sel (CSR controlled)
```

**Multi-Port Streaming:**
```
// Example: 3-port endpoint
class Crossbar:
  - Mux: Selects one of 3 stream sources
  - Demux: Routes to one of 3 stream sinks
  - CSR: sel register (0-2) controls active port
  - Default: sel=0 (PCIe)
```

---

## 5. Clock Domain Crossings

### 5.1 Clock Domains in M2SDR

```
┌────────────────────────────────────────────────────────┐
│ System Clock (sys_clk)                                 │
│ - Frequency: 125 MHz (typical)                         │
│ - Used for: PCIe, CPU, registers, DMA                  │
│ - Domain: cd_sys                                       │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│ RFIC Clock (rfic_clk)                                  │
│ - Frequency: 245.76 MHz (derived from AD9361 RX_CLK)  │
│ - Used for: AD9361 sampling, data serialization        │
│ - Domain: cd_rfic                                      │
│ - Generated by: BUFG from AD9361 RX_CLK LVDS input    │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│ PCIe Clock (pcie_clk)                                  │
│ - Frequency: 125 MHz (from PCIe PHY)                   │
│ - Used for: PCIe link interface                        │
│ - Domain: cd_pcie                                      │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│ Reference Clocks                                       │
│ - cd_clk100: 100 MHz (from XTAL)                       │
│ - cd_clk200: 200 MHz (IDELAY reference)                │
│ - cd_clk10: 10 MHz (optional, White Rabbit)            │
└────────────────────────────────────────────────────────┘
```

### 5.2 RX Clock Domain Crossing Details

**From rfic (245.76 MHz) → sys (125 MHz):**
```python
self.rx_cdc = stream.ClockDomainCrossing(
    layout              = dma_layout(64),
    cd_from             = "rfic",
    cd_to               = "sys",
    with_common_rst     = True
)
```

**Internal Implementation:**
```
rfic domain (245.76 MHz):
  [65:0] = {last, first, data[63:0]}
         ↓
   Gray Code Encoder (CDC-safe)
         ↓
   MultiReg Synchronizer (2-stage, async reset safe)
         ↓
sys domain (125 MHz):
  Gray Code Decoder
         ↓
  [65:0] = {last, first, data[63:0]}

Handshake:
  rfic.valid → gray→sync→sys.ready (CDC)
  sys.ready → gray→sync→rfic.valid (CDC)
  
  Data rate: ~245.76 MHz × 64-bit = 15.7 Gbps (physical)
           = 7.85 Gbps (effective, 2× oversampling)
```

### 5.3 TX Clock Domain Crossing Details

**From sys (125 MHz) → rfic (245.76 MHz):**
```python
self.tx_cdc = stream.ClockDomainCrossing(
    layout              = dma_layout(64),
    cd_from             = "sys",
    cd_to               = "rfic",
    with_common_rst     = True
)
```

**Rate Adaptation:**
```
sys domain (125 MHz):
  64 bits / 125 MHz = 8 bits/ns

rfic domain (245.76 MHz):
  64 bits / 245.76 MHz = 3.89 bits/ns
  
Effective throughput: Same (64-bit words at appropriate rates)
- sys: 125 MHz × 64-bit = 8 Gbps
- rfic: 245.76 MHz × 64-bit = 15.7 Gbps (but 2× interleaving)
```

### 5.4 Reset Synchronization

```python
# Each CDC has async reset synchronization
AsyncResetSynchronizer(ClockDomain("rfic"), ResetSignal("sys"))

# This ensures:
# 1. Reset is asserted immediately in rfic domain
# 2. Reset is deasserted synchronously (2 stages)
# 3. No metastability on reset propagation
```

### 5.5 Phase Relationship

```
AD9361 Clocking:
  RX_CLK (from AD9361): 245.76 MHz
    ↓
  BUFG (FPGA): creates cd_rfic
    ↓
  Used for RX sampling and TX output timing
  
No Phase Alignment Required:
  - AD9361 internal calibration handles data alignment
  - Software calibration (from AD9361 driver)
  - FPGA PHY operates in SDR mode with framing

TX_CLK Output:
  - ODDR generates TX_CLK from cd_rfic clock
  - 50% duty cycle (1 clk high, 1 clk low)
  - Feedback to AD9361 (no phase alignment loop)
```

---

## 6. Data Width Conversions

### 6.1 Width Conversion Stages

```
Physical Layer (AD9361PHY):
  6-bit DDR deserialization (RX_D[5:0], 2 bits per clock)
       ↓ (assembly)
  12-bit parallel samples × 4 (ia, qa, ib, qb)

GPIO Packer (RX):
  Input:  phy_layout (4 × 12-bit)
  Output: dma_layout(64) (4 × 16-bit with GPIO)
  
Clock Domain Crossing (CDC):
  Input:  dma_layout(64) @ rfic_clk
  Output: dma_layout(64) @ sys_clk
  (No width change, just clock domain)

BitMode Converter (RX):
  16-bit mode:
    Input:  dma_layout(64)
    Output: dma_layout(64)
    
  8-bit mode:
    Input:  dma_layout(64) @ 125 MHz (4 samples)
    Stream Converter(32, 64): Collects 2 × 32-bit inputs
    Output: dma_layout(64) @ 125 MHz (2 samples)
    Rate: 4 samples → 2 samples (sample rate halved)

TX Path (Reverse):
  TX BitMode:
    16-bit mode: passthrough
    8-bit mode: Converter(64, 32) - expands data rate
    
  GPIO Unpacker:
    Extracts GPIO from spare bits
    
  CDC: sys → rfic
  
  PHY: 12-bit → 6-bit DDR serialization
```

### 6.2 Stream Converter Implementation

**RX (32→64 bit upconverter):**
```python
self.conv = stream.Converter(32, 64)  # Input 32, Output 64

Operation:
  Clock N:   Input 32 bits (2 samples @ 8-bit mode)
  Clock N:   Buffered internally
  Clock N+1: Input 32 bits (2 more samples)
  Clock N+1: Output 64 bits (combined data)
  
Data Rate:
  Input:  2 samples/clock @ sys_clk
  Output: 4 samples/clock (but stretched: 2 out of every other clock)
  
Effective: Same throughput, different granularity
```

**TX (64→32 bit downconverter):**
```python
self.conv = stream.Converter(64, 32)  # Input 64, Output 32

Operation:
  Clock N:   Input 64 bits (4 samples)
  Clock N:   Output 32 bits (first 2 samples)
  Clock N:   Buffered internally (last 2 samples)
  Clock N+1: Output 32 bits (remaining 2 samples)
```

### 6.3 Data Alignment and Padding

```
Sign Extension (12→16 bit):
  Input (12-bit):    0xABC (signed)
  Sign bit (MSB):    bit 11
  Extended (16-bit): 0xFABC or 0x0ABC
  
  Using: Replicate(data[-1], 4)  # Replicate MSB 4 times

GPIO Packing (16-bit I/Q with GPIO):
  Original:  [15:12]=0000, [11:0]=sample
  Packed:    [15:12]=GPIO, [11:0]=sample
  
Byte Alignment in DMA:
  64-bit words naturally align
  PCIe uses 64-bit transfers
  Little-endian on x86 host
```

---

## 7. Buffering and Flow Control

### 7.1 Buffering Stages

```
┌─────────────────────────────────────────────────────────┐
│ Buffer Hierarchy (RX Path)                              │
├─────────────────────────────────────────────────────────┤
│                                                         │
│ 1. PHY Output Register (async)                          │
│    └─ Synchronized on valid (1-sample latency)         │
│                                                         │
│ 2. GPIO Packer FIFO (1 word depth)                      │
│    └─ Stream buffer for timing                          │
│                                                         │
│ 3. RX CDC FIFO (Gray-coded)                             │
│    └─ Async CDC mechanism (~2-3 cycle latency)         │
│                                                         │
│ 4. RX BitMode Converter FIFO (32→64)                    │
│    └─ Data width adaptation buffer                     │
│                                                         │
│ 5. RX Stream Buffer (1-2 words)                         │
│    └─ Timing closure, hold outputs                     │
│                                                         │
│ 6. Header Inserter FSM Buffer                           │
│    └─ Frame alignment and header injection             │
│                                                         │
│ 7. LitePCIe DMA FIFO (8KB at bridge)                    │
│    └─ Interface buffer between sys and PCIe             │
│                                                         │
│ 8. Host Ring Buffer (2 MB = 256 × 8KB)                 │
│    └─ Zero-copy or copied by kernel driver             │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 7.2 Back-Pressure Flow Control

**Stream-based Handshake:**
```verilog
// Upstream can respond to downstream back-pressure

rfic_clk domain:
  AD9361PHY.source.valid → GPIO.sink.valid
  GPIO.source.ready ← (CDC) ← sys domain ready signal
  
  If CDC.sink.ready = 0:  // Downstream blocked
    → GPIO.source.valid = 0
    → AD9361PHY.source.ready = 0
    → PHY stops accepting new TX samples (every 4 clocks)

sys_clk domain:
  PCIe DMA.source.ready = 0 (when buffer full or no grant)
    ↓
  Crossbar.demux.sink.ready = 0
    ↓
  Header.rx.source.ready = 0
    ↓
  (All upstream stages stop accepting data)
```

**DMA-level Flow Control:**
```c
// Check available buffers before writing
int available = DMA_BUFFER_COUNT/2 - (reader_sw_count - reader_hw_count);

if (available > 0) {
    // Write data to buffer
    char *buf = litepcie_dma_next_write_buffer(&dma);
    // ...
} else {
    // Wait for FPGA to consume data
    poll(&dma.fds, 1, 100);  // Poll with timeout
}
```

### 7.3 DMA Buffering Configuration

```python
# From litex_m2sdr.py
self.add_pcie(
    phy               = self.pcie_phy,
    address_width     = 64,
    ndmas             = 1,
    data_width        = 64,
    with_dma_buffering    = True,     # Enable buffering
    dma_buffering_depth   = 8192,      # 8KB FIFO buffer
    with_dma_loopback     = True,
    with_dma_synchronizer = True,      # Track DMA synchronization
    with_msi              = True,
)
```

**DMA Buffering Benefits:**
```
- Decouples sys_clk from PCIe link clock
- Smooths bursty PCIe traffic patterns
- Absorbs temporary link stalls
- Improves throughput utilization
```

### 7.4 Ready/Valid Protocol Details

**Valid Signal Generation:**
```
RX Path:
  AD9361PHY.source.valid = 1 when rx_count == 0 (every 4 RFIC clocks)
  GPIO.source.valid = PHY.source.valid (passthrough)
  CDC propagates valid asynchronously then synchronously
  Header.rx.source.valid = driven by FSM state
  DMA.sink.valid = Header.rx.source.valid

TX Path:
  DMA.source.valid = driven by PCIe link
  Header.tx.sink.ready = accepts when not in FSM header phase
  CDC propagates valid/ready
  PHY.sink.ready = (tx_count == 0)  // Ready every 4 clocks
```

**Stall Conditions:**
```
RX: Can stall when
  - Header buffer full or generating header/timestamp
  - DMA FIFO full (no window to PCIe)
  - Downstream (host) not consuming data

TX: Can stall when
  - Host buffer empty (no TX data available)
  - DMA FIFO waiting for link grant
  - CDC crossing blocked
  - RFIC not ready (tx_count != 0)
```

### 7.5 Latency Path

**RX Latency Budget:**
```
AD9361 Sample:           0 cycles (reference)
PHY register:            1 rfic_clk (4 ns @ 245.76 MHz)
GPIO packer:             1 rfic_clk (async)
RX CDC:                  3-4 sys_clk (24-32 ns @ 125 MHz)
RX BitMode buffer:       1 sys_clk (8 ns)
RX stream buffer:        1 sys_clk (8 ns)
Header inserter FSM:     1-2 sys_clk (8-16 ns)
DMA FIFO:                variable (0-256 words)
PCIe link:               variable (link latency)
Host queue:              variable (interrupt/polling)

Total typical: ~100 ns (FPGA only, before host)
```

---

## Summary Tables

### Data Width Evolution (RX Path)

| Stage | Width | Format | Clock | Notes |
|-------|-------|--------|-------|-------|
| AD9361 PHY Input | 6-bit DDR | Raw I/Q bits | rfic_clk | Deserialized |
| PHY Output | 4×12-bit | ia, qa, ib, qb | rfic_clk | Parallel |
| GPIO Packer | 4×16-bit | With GPIO bits | rfic_clk | [15:12] for GPIO |
| After CDC | 4×16-bit | With GPIO bits | sys_clk | Domain changed |
| After BitMode | 4×16-bit (16-bit mode) or 2×16-bit (8-bit) | Optional conversion | sys_clk | Rate may change |
| DMA Ring Buffer | 64-bit | [63:0] = QB\|IB\|QA\|IA | sys_clk | Host accessible |

### Clock Relationships

| Domain | Frequency | Phase Relationship | Synchronization |
|--------|-----------|-------------------|-----------------|
| sys_clk | 125 MHz | Independent | N/A |
| rfic_clk | 245.76 MHz | From AD9361 RX_CLK | BUFG (no adjust) |
| pcie_clk | 125 MHz | From PCIe PHY | Async (independent) |

### Buffer Depths

| Component | Depth | Purpose | Clock Domain |
|-----------|-------|---------|--------------|
| PHY latch | 1 sample | Hold current TX data | rfic_clk |
| GPIO Packer FIFO | 1 word | Timing buffer | rfic_clk |
| RX CDC | ~8-16 words | Async boundary crossing | rfic↔sys |
| TX CDC | ~8-16 words | Async boundary crossing | sys↔rfic |
| RX/TX Stream Buffers | 1-2 words | Timing closure | sys_clk |
| Header FSM | 1-2 words | Frame alignment | sys_clk |
| DMA Bridge FIFO | 1024 words (8KB) | Link buffering | sys_clk↔PCIe |
| Host Ring Buffer | 2048 words (16KB/buffer) × 256 | Zero-copy DMA | Host DDR |

---

## References and Key Files

1. **Gateware (FPGA):**
   - `/litex_m2sdr/gateware/ad9361/phy.py` - Physical layer interface
   - `/litex_m2sdr/gateware/ad9361/core.py` - RFIC integration & pipelines
   - `/litex_m2sdr/gateware/ad9361/bitmode.py` - Data width conversion
   - `/litex_m2sdr/gateware/header.py` - Header insertion/extraction
   - `/litex_m2sdr/gateware/gpio.py` - GPIO packing/unpacking
   - `/litex_m2sdr.py` - System integration & DMA configuration

2. **Software (Kernel):**
   - `/litex_m2sdr/software/kernel/config.h` - DMA buffer sizes
   - `/litex_m2sdr/software/kernel/litepcie.h` - DMA ioctl structures

3. **Software (User):**
   - `/litex_m2sdr/software/user/liblitepcie/litepcie_dma.c` - DMA management
   - `/litex_m2sdr/software/user/m2sdr_record.c` - Data acquisition example
   - `/litex_m2sdr/software/user/m2sdr_play.c` - Data transmission example

