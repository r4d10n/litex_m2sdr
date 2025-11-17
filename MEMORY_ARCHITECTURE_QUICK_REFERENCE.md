# LiteX-M2SDR Memory Architecture - Quick Reference

## Key Statistics

| Metric | Value | Location |
|--------|-------|----------|
| **DMA Buffer Count** | 256 | `config.h:33` |
| **Buffer Size** | 8 KB | `config.h:34` |
| **Total DMA RAM** | 2 MB (per direction) | `config.h:35` |
| **FPGA Buffering Depth** | 8192 entries | `litex_m2sdr.py:378` |
| **Descriptor Ring** | Looped, auto-wrapping | `main.c:288-301` |
| **Channels** | 4 independent | `config.h:31` |
| **Interrupt Period** | Every 8 buffers | `config.h:32` |

## Buffer Organization

```
Host Memory (Per Channel):
  Reader Buffers (RX):  256 × 8KB = 2MB (FPGA -> Host)
  Writer Buffers (TX):  256 × 8KB = 2MB (Host -> FPGA)

FPGA Memory:
  DMA Rx FIFO:   8192 × 64-bit = 64KB
  DMA Tx FIFO:   8192 × 64-bit = 64KB
  Tx Buffer:     16 × 64-bit    = 1KB
  Rx Buffer:     16 × 64-bit    = 1KB
```

## Circular Buffer Indexing

```
RX Path: Available = writer_hw_count - writer_sw_count
TX Path: Available = DMA_BUFFER_COUNT/2 - (reader_sw_count - reader_hw_count)

Index Wrap:     index = count % 256
Overflow:       (writer_hw_count - writer_sw_count) > 128
Underflow:      (reader_sw_count - reader_hw_count) < 0
```

## Zero-Copy MMAP Layout

```
User Virtual Space:
  [0 - 2MB):      TX Buffers (PROT_WRITE)
  [2MB - 4MB):    RX Buffers (PROT_READ|WRITE)
```

## Critical Code Locations

| Feature | File | Lines |
|---------|------|-------|
| Buffer Allocation | `main.c` | 252-270 |
| Descriptor Setup | `main.c` | 288-301, 356-368 |
| DMA Reader/Writer | `main.c` | 277-342, 345-407 |
| MMAP Implementation | `main.c` | 685-757 |
| Overflow Handling | `main.c` | 575-628 |
| Underflow Handling | `main.c` | 630-682 |
| Polling | `main.c` | 760-787 |
| Lib DMA Init | `litepcie_dma.c` | 63-131 |
| Lib DMA Process | `litepcie_dma.c` | 166-232 |
| Buffer Access | `litepcie_dma.c` | 235-253 |

## Watermarks & Thresholds

```
RX Overflow Threshold:  writer_hw_count - writer_sw_count > 128
TX Underflow Check:     reader_sw_count - reader_hw_count >= 0
Poll POLLIN Trigger:    writer_hw_count - writer_sw_count > 2
Poll POLLOUT Trigger:   reader_sw_count - reader_hw_count < 128
```

## Performance Characteristics

```
Throughput per Channel:   1.28 Gbps (40 MHz × 2 I/Q × 16-bit)
Total 4-Channel:          5.12 Gbps (within PCIe Gen2 ×4 = 8 Gbps)
Buffer Latency:           25.6 µs per 8KB buffer at 40 MHz
MSI Rate:                 Every 204.8 µs (8 buffers × 25.6 µs)
```

## Key Design Principles

1. **Fixed Size Buffers**: All 8KB simplifies indexing (power of 2)
2. **Ring Buffer**: 256 = 2^8, efficient modulo operations
3. **Half-Buffer Watermark**: Prevents collision, provides margin
4. **Separate CDC**: TX and RX have independent clock domain crossing
5. **Dual Counter Architecture**: HW and SW counters for synchronization

## Data Path Stages

```
RX (FPGA -> Host):
  AD9361 → Deserializer → CDC → BitMode → Buffer → DMA Writer → Host

TX (Host -> FPGA):
  Host → DMA Reader → Buffer → BitMode → CDC → Serializer → AD9361
```

## Error Conditions

| Condition | Detection | Message | Impact |
|-----------|-----------|---------|--------|
| RX Overflow | hw - sw > 128 | "Reading too late, %d buffers lost" | Data loss |
| TX Underflow | sw - hw < 0 | "Writing too late, %d buffers lost" | Stream gaps |

## DMA Control Registers

```
Writer Path:
  0x0000 - ENABLE              (Start/Stop)
  0x0004 - TABLE_VALUE         (Descriptor data)
  0x000C - TABLE_WE            (Write enable)
  0x0010 - TABLE_LOOP_PROG_N   (Enable loop)
  0x0014 - TABLE_LOOP_STATUS   (Current position)
  0x001C - TABLE_FLUSH         (Clear/flush)

Reader Path (offset +0x20):
  0x0020 - ENABLE
  0x0024 - TABLE_VALUE
  0x002C - TABLE_WE
  0x0030 - TABLE_LOOP_PROG_N
  0x0034 - TABLE_LOOP_STATUS
  0x003C - TABLE_FLUSH

FIFO Monitoring (offset +0x4C):
  0x004C - READER_FIFO_DEPTH
  0x0050 - READER_FIFO_LEVEL
  0x0054 - WRITER_FIFO_DEPTH
  0x0058 - WRITER_FIFO_LEVEL
```

## Application Usage Pattern

```python
# 1. Initialize with zero-copy
dma = litepcie_dma_ctrl()
litepcie_dma_init(dma, "/dev/m2sdr0", zero_copy=1)

# 2. Enable directions
dma.writer_enable = 1  # RX
dma.reader_enable = 1  # TX

# 3. Main loop
while running:
    litepcie_dma_process(dma)  # Update HW counters
    
    # Process RX
    while buf = litepcie_dma_next_read_buffer(dma):
        handle_samples(buf)
    
    # Process TX
    while buf = litepcie_dma_next_write_buffer(dma):
        fill_samples(buf)

# 4. Cleanup
litepcie_dma_cleanup(dma)
```

## Cache Coherency (ARM/AArch64)

```c
// ARM uses cached DMA buffers - manual flushing required
// x86 uses coherent DMA - automatic

// Before TX DMA write:
asm volatile("dc civac, %0" : : "r"(buf));  // Clean+Invalidate
__builtin_arm_dmb(0x9);                     // DMB SY

// After RX DMA read:
asm volatile("dc civac, %0" : : "r"(buf));  // Clean+Invalidate
__builtin_arm_dmb(0x9);                     // DMB SY
```

---

For detailed analysis, see: `MEMORY_ARCHITECTURE_ANALYSIS.md`
