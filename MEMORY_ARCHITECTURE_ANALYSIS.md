# LITEX-M2SDR: Comprehensive Memory Architecture Analysis

## Executive Summary

The LiteX-M2SDR memory architecture implements a sophisticated layered approach spanning from FPGA internal buffers through PCIe DMA to host memory. It supports high-bandwidth RF data streaming with configurable buffering, zero-copy mechanisms, and robust overflow/underflow protection.

---

## 1. DMA Buffer Organization

### 1.1 Buffer Configuration Parameters

**Location**: `/litex_m2sdr/software/kernel/config.h`

```
DMA_BUFFER_COUNT       = 256        # Number of descriptors per channel
DMA_BUFFER_SIZE        = 8192       # Size per buffer (8KB)
DMA_BUFFER_TOTAL_SIZE  = 2MB        # Total: 256 * 8KB = 2MB
DMA_BUFFER_PER_IRQ     = 8          # MSI interrupt every 8 buffers
DMA_CHANNELS           = 4          # Supports 4 independent DMA channels
```

### 1.2 Buffer Allocation Architecture

**Location**: `/litex_m2sdr/software/kernel/main.c` (lines 252-270)

```
Reader Buffers:  DMA coherent memory allocated for PCIe to Host transfers (RX)
Writer Buffers:  DMA coherent memory allocated for Host to PCIe transfers (TX)

Per Channel Allocation:
  for (j = 0; j < DMA_BUFFER_COUNT; j++) {
      reader_addr[j] = dmam_alloc_coherent(&dev, DMA_BUFFER_SIZE, 
                                           &reader_handle[j], GFP_KERNEL)
      writer_addr[j] = dmam_alloc_coherent(&dev, DMA_BUFFER_SIZE, 
                                           &writer_handle[j], GFP_KERNEL)
  }
```

**Key Points**:
- Uses `dmam_alloc_coherent()` for DMA-safe, cache-coherent memory
- 256 pre-allocated buffers per direction = 512 MB per 4-channel setup
- Physical address handles stored for PCIe DMA operations
- Kernel-managed deallocation via devres (dmam_* functions)

### 1.3 Buffer Descriptor Format

**Location**: `/litex_m2sdr/software/kernel/config.h` (lines 27-29, 39-52)

```
DMA_IRQ_DISABLE  (1<<24)  # Suppress interrupt for this descriptor
DMA_LAST_DISABLE (1<<25)  # Mark non-final descriptor in list

Descriptor Fields:
  [23:0]   DMA_BUFFER_SIZE     # 8192 bytes
  [24]     DMA_IRQ_DISABLE     # Interrupt masking
  [25]     DMA_LAST_DISABLE    # Last descriptor flag
  [31:0]   Address LSB (32-bit)
  [63:32]  Address MSB (64-bit mode)
```

### 1.4 Descriptor Programming

**Location**: `/litex_m2sdr/software/kernel/main.c` (lines 288-300, 356-368)

```c
// DMA Writer descriptor setup loop
for (i = 0; i < DMA_BUFFER_COUNT; i++) {
    // Size + Flags
    litepcie_writel(s, base + PCIE_DMA_WRITER_TABLE_VALUE_OFFSET,
        DMA_LAST_DISABLE |
        (!(i % DMA_BUFFER_PER_IRQ == 0)) * DMA_IRQ_DISABLE |
        DMA_BUFFER_SIZE);
    
    // Address LSB
    litepcie_writel(s, base + PCIE_DMA_WRITER_TABLE_VALUE_OFFSET + 4,
        (handle >> 0) & 0xffffffff);
    
    // Address MSB + Write Enable
    litepcie_writel(s, base + PCIE_DMA_WRITER_TABLE_WE_OFFSET,
        (handle >> 32) & 0xffffffff);
}

// Enable looped DMA operation
litepcie_writel(s, base + PCIE_DMA_WRITER_TABLE_LOOP_PROG_N_OFFSET, 1);
```

---

## 2. FPGA Internal Buffering (FIFOs, RAM)

### 2.1 LitePCIe Buffering Configuration

**Location**: `/litex_m2sdr/litex_m2sdr.py` (line 378)

```python
self.add_pcie(
    phy=self.pcie_phy, 
    address_width=64, 
    ndmas=pcie_dmas,
    data_width=64,
    with_dma_buffering    = True,
    dma_buffering_depth   = 8192,  # 8KB internal FPGA buffering
    with_dma_loopback     = True,
    with_dma_synchronizer = True,
)
```

**Key Parameters**:
- **DMA Buffering Depth**: 8192 entries (typically 64-bit data = 64KB RAM)
- **Purpose**: Decouples PCIe DMA clock domain from system clock domain
- **Separate Reader/Writer FIFOs**: Independent buffering for RX and TX paths

### 2.2 FIFO Depth Monitoring

**Location**: `/litex_m2sdr/software/kernel/config.h` (lines 56-59)

```
PCIE_DMA_BUFFERING_READER_FIFO_DEPTH_OFFSET 0x004C
PCIE_DMA_BUFFERING_READER_FIFO_LEVEL_OFFSET 0x0050
PCIE_DMA_BUFFERING_WRITER_FIFO_DEPTH_OFFSET 0x0054
PCIE_DMA_BUFFERING_WRITER_FIFO_LEVEL_OFFSET 0x0058
```

### 2.3 RF Data Pipeline Buffering

**Location**: `/litex_m2sdr/litex_m2sdr/gateware/ad9361/core.py` (lines 173-175)

```python
# Stream Buffers (timing relief)
self.tx_buffer = stream.Buffer(dma_layout(64))  # TX path: Host -> AD9361
self.rx_buffer = stream.Buffer(dma_layout(64))  # RX path: AD9361 -> Host

# Complete RX pipeline with buffering
# PHY -> GPIORXPacker -> RX_CDC -> RX_BitMode -> RX_Buffer -> Source
self.rx_pipeline = stream.Pipeline(
    gpio_rx_packer,
    rx_cdc,
    rx_bitmode,
    rx_buffer,      # <-- Timing slack buffer
    self.source,
)
```

**Architecture**:
```
RX Data Flow:
AD9361 PHY (RFIC clock) 
  -> DMA Deserializer (2:1 DDR)
  -> Clock Domain Crossing (RFIC -> SYS)
  -> Bit Mode Converter (12-bit/8-bit)
  -> Stream Buffer (64-bit, depth=16)
  -> LitePCIe DMA Writer

TX Data Flow:
LitePCIe DMA Reader
  -> Stream Buffer (64-bit, depth=16)
  -> Bit Mode Converter (12-bit/8-bit)
  -> Clock Domain Crossing (SYS -> RFIC)
  -> DMA Serializer (1:2 DDR)
  -> AD9361 PHY
```

---

## 3. Host Memory Mapping

### 3.1 Two-Mode Access Patterns

#### Mode 1: Copy-Based Access (Default)

**Location**: `/litex_m2sdr/litex_m2sdr/software/user/liblitepcie/litepcie_dma.c` (lines 111-128)

```c
if (!dma->zero_copy) {
    // Allocate user-space buffers
    dma->buf_rd = calloc(1, DMA_BUFFER_TOTAL_SIZE);  // For reading
    dma->buf_wr = calloc(1, DMA_BUFFER_TOTAL_SIZE);  // For writing
}
```

**Mechanism**:
- Standard malloc/free allocation
- Kernel copies data from DMA buffers to user buffers
- Additional memory overhead but simpler synchronization

#### Mode 2: Zero-Copy MMAP Access

**Location**: `/litex_m2sdr/litex_m2sdr/software/user/liblitepcie/litepcie_dma.c` (lines 92-110)

```c
if (dma->zero_copy) {
    // Get MMAP info from kernel
    checked_ioctl(fd, LITEPCIE_IOCTL_MMAP_DMA_INFO, &dma->mmap_dma_info);
    
    // TX buffers (Reader - Host to FPGA)
    dma->buf_wr = mmap(NULL, DMA_BUFFER_TOTAL_SIZE, PROT_WRITE, MAP_SHARED,
                       fd, dma->mmap_dma_info.dma_tx_buf_offset);
    
    // RX buffers (Writer - FPGA to Host)
    dma->buf_rd = mmap(NULL, DMA_BUFFER_TOTAL_SIZE, PROT_READ | PROT_WRITE, 
                       MAP_SHARED, fd, dma->mmap_dma_info.dma_rx_buf_offset);
}
```

### 3.2 Memory Mapping Implementation

**Location**: `/litex_m2sdr/litex_m2sdr/software/kernel/main.c` (lines 685-757)

```c
static int litepcie_mmap(struct file *file, struct vm_area_struct *vma)
{
    // Validate mapping size
    if (vma->vm_end - vma->vm_start != DMA_BUFFER_TOTAL_SIZE)
        return -EINVAL;
    
    // Distinguish TX vs RX by page offset
    is_tx = (vma->vm_pgoff == 0);  // TX at offset 0
    // RX at offset (DMA_BUFFER_TOTAL_SIZE >> PAGE_SHIFT)
    
    // Map each buffer individually
    for (i = 0; i < DMA_BUFFER_COUNT; i++) {
        if (ARM or AARCH64):
            // ARM: Direct physical address mapping
            pfn = page_to_pfn(virt_to_page(phys_to_virt(...)))
            remap_pfn_range(vma, vma->vm_start + i*DMA_BUFFER_SIZE, 
                          pfn, DMA_BUFFER_SIZE, vma->vm_page_prot)
        else:
            // x86/others: Use dma_mmap_coherent
            dma_mmap_coherent(&dev, &sub_vma, 
                            cpu_addr, dma_handle, DMA_BUFFER_SIZE)
    }
}
```

**MMAP Layout**:
```
Virtual Address Space (User Process):
+-------------------+
| TX Buffers        |  Offset: 0
| (256 x 8KB)       |  Size: 2MB
| (PROT_WRITE)      |
+-------------------+
| RX Buffers        |  Offset: 2MB
| (256 x 8KB)       |  Size: 2MB
| (PROT_READ|WRITE) |
+-------------------+
```

### 3.3 IOCTL-based Memory Info

**Location**: `/litex_m2sdr/litex_m2sdr/software/kernel/litepcie.h` (lines 50-58)

```c
struct litepcie_ioctl_mmap_dma_info {
    uint64_t dma_tx_buf_offset;      // TX buffer offset in BAR0
    uint64_t dma_tx_buf_size;        // Per-buffer size
    uint64_t dma_tx_buf_count;       // Total buffers (256)
    
    uint64_t dma_rx_buf_offset;      // RX buffer offset in BAR0
    uint64_t dma_rx_buf_size;        // Per-buffer size
    uint64_t dma_rx_buf_count;       // Total buffers (256)
};
```

---

## 4. Scatter-Gather DMA

### 4.1 Looped Descriptor Table Implementation

**Location**: `/litex_m2sdr/litex_m2sdr/software/kernel/config.h` (lines 38-52)

```
PCIe DMA Control Registers:
PCIE_DMA_WRITER_TABLE_VALUE_OFFSET         0x0004  # Write descriptor data
PCIE_DMA_WRITER_TABLE_WE_OFFSET            0x000c  # Enable descriptor write
PCIE_DMA_WRITER_TABLE_LOOP_PROG_N_OFFSET   0x0010  # Enable loop mode
PCIE_DMA_WRITER_TABLE_LOOP_STATUS_OFFSET   0x0014  # Current status
PCIE_DMA_WRITER_TABLE_LEVEL_OFFSET         0x0018  # FIFO level
PCIE_DMA_WRITER_TABLE_FLUSH_OFFSET         0x001c  # Flush/clear
```

### 4.2 Looped SG Operation

**Location**: `/litex_m2sdr/litex_m2sdr/software/kernel/main.c` (lines 288-301)

```c
// Initialize descriptor table in looped mode
litepcie_writel(s, base + PCIE_DMA_WRITER_TABLE_LOOP_PROG_N_OFFSET, 0);
litepcie_writel(s, base + PCIE_DMA_WRITER_TABLE_FLUSH_OFFSET, 1);

// Load all 256 descriptors
for (i = 0; i < DMA_BUFFER_COUNT; i++) {
    litepcie_writel(s, base + PCIE_DMA_WRITER_TABLE_VALUE_OFFSET, 
        flags | DMA_BUFFER_SIZE);
    litepcie_writel(s, base + PCIE_DMA_WRITER_TABLE_VALUE_OFFSET + 4, 
        (address >>  0) & 0xffffffff);
    litepcie_writel(s, base + PCIE_DMA_WRITER_TABLE_WE_OFFSET, 
        (address >> 32) & 0xffffffff);
}

// Enable looped execution
litepcie_writel(s, base + PCIE_DMA_WRITER_TABLE_LOOP_PROG_N_OFFSET, 1);
```

### 4.3 Hardware SG Characteristics

**Key Features**:
- **Fixed-Size Descriptors**: All buffers exactly 8KB (no variable-size SG)
- **Looped Operation**: Auto-wraps from descriptor 255 back to 0
- **No Explicit NEXT Pointers**: Hardware maintains index internally
- **Status Tracking**: Hardware counters (hw_count) track completed transfers
- **Hardware-Automated**: No software intervention needed for descriptor loading

### 4.4 Descriptor Status in Hardware

**Location**: `/litex_m2sdr/litex_m2sdr/software/kernel/main.c` (lines 465-484)

```c
// Read hardware loop status register
loop_status = litepcie_readl(s, base + PCIE_DMA_WRITER_TABLE_LOOP_STATUS_OFFSET);

// Extract current descriptor index and loop count
desc_index = loop_status & 0xffff;
loop_count = (loop_status >> 16) & 0xffff;

// Reconstruct full hardware counter
dmachan->reader_hw_count &= ((~(DMA_BUFFER_COUNT - 1) << 16) & 0xffffffffffff0000);
dmachan->reader_hw_count |= loop_count * DMA_BUFFER_COUNT + desc_index;

// Handle rollover when loop counter increments
if (loop_count != dmachan->reader_hw_count_last)
    dmachan->reader_hw_count += (1 << (ilog2(DMA_BUFFER_COUNT) + 16));
```

---

## 5. Circular Buffer Management

### 5.1 Software Counter Architecture

**Location**: `/litex_m2sdr/litex_m2sdr/software/kernel/main.c` (lines 85-103)

```c
struct litepcie_dma_chan {
    // Hardware counters (from FPGA)
    int64_t reader_hw_count;       // FPGA has completed N buffers
    int64_t writer_hw_count;       // FPGA has completed N buffers
    
    // Software counters (host application)
    int64_t reader_sw_count;       // Host has processed N buffers
    int64_t writer_sw_count;       // Host has processed N buffers
    
    // Actual buffer pointers
    uint32_t *reader_addr[DMA_BUFFER_COUNT];    // 256 buffers
    uint32_t *writer_addr[DMA_BUFFER_COUNT];    // 256 buffers
};
```

### 5.2 Circular Index Calculation

**Location**: `/litex_m2sdr/litex_m2sdr/software/user/liblitepcie/litepcie_dma.c` (lines 235-253)

```c
char *litepcie_dma_next_read_buffer(struct litepcie_dma_ctrl *dma)
{
    if (!dma->buffers_available_read)
        return NULL;
    dma->buffers_available_read--;
    
    // Use modulo to wrap around circular buffer
    char *ret = dma->buf_rd + dma->usr_read_buf_offset * DMA_BUFFER_SIZE;
    dma->usr_read_buf_offset = (dma->usr_read_buf_offset + 1) % DMA_BUFFER_COUNT;
    return ret;
}

char *litepcie_dma_next_write_buffer(struct litepcie_dma_ctrl *dma)
{
    if (!dma->buffers_available_write)
        return NULL;
    dma->buffers_available_write--;
    
    char *ret = dma->buf_wr + dma->usr_write_buf_offset * DMA_BUFFER_SIZE;
    dma->usr_write_buf_offset = (dma->usr_write_buf_offset + 1) % DMA_BUFFER_COUNT;
    return ret;
}
```

### 5.3 Available Buffer Calculation

**Location**: `/litex_m2sdr/litex_m2sdr/software/user/liblitepcie/litepcie_dma.c` (lines 166-232)

```c
void litepcie_dma_process(struct litepcie_dma_ctrl *dma)
{
    // Update hardware counters from FPGA
    litepcie_dma_writer(fd, enable, &dma->writer_hw_count, &dma->writer_sw_count);
    litepcie_dma_reader(fd, enable, &dma->reader_hw_count, &dma->reader_sw_count);
    
    // Zero-copy RX path
    if (dma->fds.revents & POLLIN) {
        if (dma->zero_copy) {
            // Count available buffers: difference between hw and sw counts
            dma->buffers_available_read = dma->writer_hw_count - dma->writer_sw_count;
            dma->usr_read_buf_offset = dma->writer_sw_count % DMA_BUFFER_COUNT;
            
            // Notify kernel of consumption
            dma->mmap_dma_update.sw_count = dma->writer_sw_count + 
                                           dma->buffers_available_read;
            checked_ioctl(fd, LITEPCIE_IOCTL_MMAP_DMA_WRITER_UPDATE, 
                         &dma->mmap_dma_update);
        }
    }
    
    // Zero-copy TX path
    if (dma->fds.revents & POLLOUT) {
        if (dma->zero_copy) {
            // Available space: half buffer - pending buffers
            dma->buffers_available_write = DMA_BUFFER_COUNT/2 - 
                                          (dma->reader_sw_count - dma->reader_hw_count);
            dma->usr_write_buf_offset = dma->reader_sw_count % DMA_BUFFER_COUNT;
            
            // Update kernel with new submissions
            dma->mmap_dma_update.sw_count = dma->reader_sw_count + 
                                           dma->buffers_available_write;
            checked_ioctl(fd, LITEPCIE_IOCTL_MMAP_DMA_READER_UPDATE, 
                         &dma->mmap_dma_update);
        }
    }
}
```

### 5.4 Ring Buffer State Machine

```
RX Path (FPGA -> Host):
┌─────────────────────────────────────────────────────────────────┐
│ writer_hw_count: How many buffers HW has filled                 │
│ writer_sw_count: How many buffers SW has consumed               │
│ Available = hw - sw (always >= 0)                               │
│ Current Index = sw % 256                                         │
└─────────────────────────────────────────────────────────────────┘

TX Path (Host -> FPGA):
┌─────────────────────────────────────────────────────────────────┐
│ reader_sw_count: How many buffers SW has submitted              │
│ reader_hw_count: How many buffers HW has consumed               │
│ Pending = sw - hw (in-flight buffers)                           │
│ Max Pending = DMA_BUFFER_COUNT/2 = 128                          │
│ Available = 128 - (sw - hw)                                      │
│ Current Index = sw % 256                                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. Overflow/Underflow Handling

### 6.1 RX Overflow (Reading Too Late)

**Location**: `/litex_m2sdr/litex_m2sdr/software/kernel/main.c` (lines 575-628)

```c
static ssize_t litepcie_read(struct file *file, char __user *data, 
                             size_t size, loff_t *offset)
{
    int overflows = 0;
    
    while (len >= DMA_BUFFER_SIZE) {
        if ((chan->dma.writer_hw_count - chan->dma.writer_sw_count) > 0) {
            // Check for buffer overflow
            if ((chan->dma.writer_hw_count - chan->dma.writer_sw_count) > 
                DMA_BUFFER_COUNT/2) {
                // OVERFLOW: More than 128 filled buffers waiting
                // Host is reading too slowly
                overflows++;
            } else {
                // Copy buffer to user space
                copy_to_user(data + (i * DMA_BUFFER_SIZE),
                           chan->dma.writer_addr[chan->dma.writer_sw_count % 256],
                           DMA_BUFFER_SIZE);
            }
            chan->dma.writer_sw_count += 1;
            len -= DMA_BUFFER_SIZE;
        }
    }
    
    if (overflows)
        dev_err(&s->dev->dev, "Reading too late, %d buffers lost\n", overflows);
    
    return size - len;
}
```

**Overflow Trigger**: `(writer_hw_count - writer_sw_count) > 128`

**Consequences**:
- Host application didn't read buffers fast enough
- New incoming FPGA data overwrites unread buffers
- Data corruption/loss in RF stream

### 6.2 TX Underflow (Writing Too Slowly)

**Location**: `/litex_m2sdr/litex_m2sdr/software/kernel/main.c` (lines 630-682)

```c
static ssize_t litepcie_write(struct file *file, const char __user *data, 
                              size_t size, loff_t *offset)
{
    int underflows = 0;
    
    while (len >= DMA_BUFFER_SIZE) {
        if ((chan->dma.reader_sw_count - chan->dma.reader_hw_count) < 
            DMA_BUFFER_COUNT/2) {
            // Check for buffer underflow
            if ((chan->dma.reader_sw_count - chan->dma.reader_hw_count) < 0) {
                // UNDERFLOW: SW count passed HW count (buffer reuse)
                // Host submitted buffers too slowly, FPGA already consumed them
                underflows++;
            } else {
                // Copy buffer from user space
                copy_from_user(chan->dma.reader_addr[chan->dma.reader_sw_count % 256],
                             data + (i * DMA_BUFFER_SIZE),
                             DMA_BUFFER_SIZE);
            }
            chan->dma.reader_sw_count += 1;
            len -= DMA_BUFFER_SIZE;
        }
    }
    
    if (underflows)
        dev_err(&s->dev->dev, "Writing too late, %d buffers lost\n", underflows);
    
    return size - len;
}
```

**Underflow Trigger**: `(reader_sw_count - reader_hw_count) < 0`

**Consequences**:
- FPGA consumed buffers faster than host could refill
- Host writing into buffers FPGA is currently reading
- TX RF stream has gaps or corrupted data

### 6.3 User-Space Underflow Detection

**Location**: `/litex_m2sdr/litex_m2sdr/software/user/m2sdr_play.c` (lines 150-152)

```c
// Detect DMA underflows
if (dma.reader_sw_count - dma.reader_hw_count < 0)
    sw_underflows += (dma.reader_hw_count - dma.reader_sw_count);
```

### 6.4 Polling and Wait Queues

**Location**: `/litex_m2sdr/litex_m2sdr/software/kernel/main.c` (lines 760-787)

```c
unsigned int litepcie_poll(struct file *file, poll_table *wait)
{
    unsigned int mask = 0;
    
    // Register waiter on read and write queues
    poll_wait(file, &chan->wait_rd, wait);
    poll_wait(file, &chan->wait_wr, wait);
    
    // Signal POLLIN when buffers available to read
    if ((chan->dma.writer_hw_count - chan->dma.writer_sw_count) > 2)
        mask |= POLLIN | POLLRDNORM;
    
    // Signal POLLOUT when space available to write
    if ((chan->dma.reader_sw_count - chan->dma.reader_hw_count) < 
        DMA_BUFFER_COUNT/2)
        mask |= POLLOUT | POLLWRNORM;
    
    return mask;
}
```

---

## 7. Zero-Copy Mechanisms

### 7.1 Zero-Copy Architecture Overview

**Location**: `/litex_m2sdr/litex_m2sdr/software/user/liblitepcie/litepcie_dma.c` (lines 63-131)

Two distinct approaches:

#### Copy-Based (zero_copy=0)
```
Application Memory
  ↕ read()/write() syscalls
Kernel DMA Buffers (2MB)
  ↕ DMA
FPGA/PCIe
```

#### Zero-Copy MMAP (zero_copy=1)
```
Application Memory (MMAP'd DMA Buffers)
  = Same Physical Pages =
Kernel DMA Buffers (2MB)
  ↕ DMA (No CPU copy)
FPGA/PCIe
```

### 7.2 Zero-Copy MMAP Setup

**Location**: `/litex_m2sdr/litex_m2sdr/software/user/liblitepcie/litepcie_dma.c` (lines 92-110)

```c
if (dma->zero_copy) {
    // Get buffer offset info from kernel
    checked_ioctl(fd, LITEPCIE_IOCTL_MMAP_DMA_INFO, &dma->mmap_dma_info);
    
    // Memory map reader buffers (Host -> FPGA)
    if (dma->use_reader) {
        dma->buf_wr = mmap(NULL, 
                          DMA_BUFFER_TOTAL_SIZE,
                          PROT_WRITE,              // Write-only access
                          MAP_SHARED,              // Shared with kernel
                          fd, 
                          dma->mmap_dma_info.dma_tx_buf_offset);
    }
    
    // Memory map writer buffers (FPGA -> Host)
    if (dma->use_writer) {
        dma->buf_rd = mmap(NULL, 
                          DMA_BUFFER_TOTAL_SIZE,
                          PROT_READ | PROT_WRITE,  // Read-write access
                          MAP_SHARED,
                          fd, 
                          dma->mmap_dma_info.dma_rx_buf_offset);
    }
}
```

### 7.3 MMAP Layout in Kernel

**Location**: `/litex_m2sdr/litex_m2sdr/software/kernel/main.c` (lines 697-730)

```c
if (vma->vm_end - vma->vm_start != DMA_BUFFER_TOTAL_SIZE)
    return -EINVAL;

// Determine TX vs RX by page offset
if (vma->vm_pgoff == 0)
    is_tx = 1;                    // TX at pg_offset 0
else if (vma->vm_pgoff == (DMA_BUFFER_TOTAL_SIZE >> PAGE_SHIFT))
    is_tx = 0;                    // RX at pg_offset 2MB
else
    return -EINVAL;

// Map each 8KB buffer as coherent
for (i = 0; i < DMA_BUFFER_COUNT; i++) {
    dma_mmap_coherent(&dev, &sub_vma,
                     cpu_addr,
                     dma_handle,
                     DMA_BUFFER_SIZE);  // Maps without copying
}
```

### 7.4 Zero-Copy DMA Update Protocol

**Location**: `/litex_m2sdr/litex_m2sdr/software/user/liblitepcie/litepcie_dma.c` (lines 189-219)

```c
// RX side: Notify kernel of buffer consumption
dma->buffers_available_read = dma->writer_hw_count - dma->writer_sw_count;
dma->usr_read_buf_offset = dma->writer_sw_count % DMA_BUFFER_COUNT;

dma->mmap_dma_update.sw_count = dma->writer_sw_count + 
                               dma->buffers_available_read;
checked_ioctl(fd, LITEPCIE_IOCTL_MMAP_DMA_WRITER_UPDATE, 
             &dma->mmap_dma_update);

// TX side: Notify kernel of buffer submissions
dma->buffers_available_write = DMA_BUFFER_COUNT/2 - 
                              (dma->reader_sw_count - dma->reader_hw_count);
dma->usr_write_buf_offset = dma->reader_sw_count % DMA_BUFFER_COUNT;

dma->mmap_dma_update.sw_count = dma->reader_sw_count + 
                               dma->buffers_available_write;
checked_ioctl(fd, LITEPCIE_IOCTL_MMAP_DMA_READER_UPDATE, 
             &dma->mmap_dma_update);
```

### 7.5 Cache Coherency in Zero-Copy

**Location**: `/litex_m2sdr/litex_m2sdr/software/kernel/main.c` (lines 708-747)

```c
#if defined(__arm__) || defined(__aarch64__)
    // ARM: Direct physical page mapping
    void *va = phys_to_virt(dma_to_phys(&dev, dma_handle));
    pfn = page_to_pfn(virt_to_page(va));
    remap_pfn_range(vma, vma->vm_start + i*DMA_BUFFER_SIZE, 
                   pfn, DMA_BUFFER_SIZE, vma->vm_page_prot);
    // NOTE: Memory is CACHED - CPU cache flush required on ARM
#else
    // x86/others: Use dma_mmap_coherent (handles cache coherency)
    dma_mmap_coherent(&dev, &sub_vma, 
                     cpu_addr, dma_handle, DMA_BUFFER_SIZE);
#endif
```

**Key Point**: On ARM/AArch64, data is cached. Application must explicitly flush caches before writing to DMA buffers and after reading.

### 7.6 Zero-Copy Performance Path Example

**Location**: `/litex_m2sdr/litex_m2sdr/software/user/m2sdr_record.c` (lines 80-111)

```c
// Initialize with zero-copy
if (litepcie_dma_init(&dma, device_name, zero_copy=1)) exit(1);
dma.writer_enable = 1;

for (;;) {
    // Process DMA events (no data movement yet)
    litepcie_dma_process(&dma);
    
    // Get direct pointer to MMAP'd DMA buffer
    char *buf_rd = litepcie_dma_next_read_buffer(&dma);
    if (!buf_rd) break;
    
    // Extract timestamp from buffer metadata
    uint64_t sync = *(uint64_t*)buf_rd;
    if (sync == DMA_HEADER_SYNC_WORD) {
        uint64_t timestamp = *(uint64_t*)(buf_rd + 8);
    }
    
    // Direct write to file (no memcpy to kernel buffer)
    size_t to_write = DMA_BUFFER_SIZE;
    len = fwrite(buf_rd, 1, to_write, fo);  // ZERO COPY
    total_len += len;
}
```

**Performance Advantage**: Eliminates:
- Kernel allocator overhead
- CPU cache misses from copying
- Extra memory bandwidth consumption

---

## 8. Integration with RF Data Path

### 8.1 RX Pipeline with Buffering

```
AD9361 PHY (40 MHz sample rate, 2x I/Q channels)
  ↓ (Raw 12/8-bit samples, 2:1 DDR)
Internal Buffers (2:1 Deserializer)
  ↓
RX CDC (Clock Domain Crossing: RFIC -> SYS)
  ↓
RX Bit Mode (12-bit ↔ 8-bit conversion)
  ↓
RX Stream Buffer (16-deep, 64-bit word)
  ↓
LitePCIe DMA Writer
  ↓
Host DMA Buffers (256 x 8KB = 2MB)
```

### 8.2 TX Pipeline with Buffering

```
Host DMA Buffers (256 x 8KB = 2MB)
  ↓
LitePCIe DMA Reader
  ↓
TX Stream Buffer (16-deep, 64-bit word)
  ↓
TX Bit Mode (12-bit ↔ 8-bit conversion)
  ↓
TX CDC (Clock Domain Crossing: SYS -> RFIC)
  ↓
Internal Buffers (1:2 Serializer)
  ↓
AD9361 PHY (40 MHz sample rate, 2x I/Q channels)
```

---

## 9. Performance Characteristics

### 9.1 Throughput Calculation

**Data Rate Per Channel**:
```
2 I/Q channels × 16 bits = 32 bits per sample
40 MHz sample rate = 40M samples/sec
Throughput = 40M × 32 bits = 1.28 Gbps per channel

DMA Buffer Throughput (Zero-Copy):
256 buffers × 8 KB = 2 MB total
Each buffer holds: 1024 × 64-bit words = 1024 RF samples
At 40 MHz: 1024 samples = 25.6 µs
IRQ every 8 buffers = 204.8 µs

Bandwidth consumed:
1.28 Gbps × 4 channels = 5.12 Gbps (within PCIe Gen2 x4 = 8 Gbps)
```

### 9.2 Latency Components

```
TX Path Latency:
Application write() 
  → Copy to DMA buffer (or direct MMAP access)
  → Kernel DMA submission
  → PCIe DMA read
  → LitePCIe DMA Reader FIFO (8192 entries)
  → RF DMA Write path
  → TX pipeline buffers (16 words deep)
  → Serializer, CDC
  → AD9361 TX FIFO
Total: ~100-200 clock cycles at 125 MHz system clock

RX Path Latency:
AD9361 RX FIFO
  → Deserializer
  → RX pipeline buffers (16 words deep)
  → CDC
  → Bit mode conversion
  → RF DMA Read path
  → LitePCIe DMA Writer FIFO (8192 entries)
  → PCIe DMA write
  → Kernel DMA completion
  → Application read()
Total: ~100-200 clock cycles at 125 MHz system clock
```

---

## 10. Key Design Decisions

### 10.1 Fixed 8KB Buffer Size
- Simplifies address calculation (only need modulo 256)
- Matches typical PCIe payload sizes
- Good balance between latency and throughput
- No variable-length descriptor overhead

### 10.2 256 Descriptor Ring
- 256 = 2^8, allows efficient modulo operations
- 256 × 8 KB = 2 MB per direction = manageable kernel memory
- Provides ~256 ms buffer at 40 MHz (ample for user-space scheduling)

### 10.3 Half-Buffer Watermark (DMA_BUFFER_COUNT/2)
```
TX: Only allow host to use half the ring (128 buffers)
    - FPGA can consume from other half without collision
    - Prevents ping-pong collision
    - Provides overflow detection threshold

RX: Similar protection for incoming data
    - If hw_count - sw_count > 128, declare overflow
```

### 10.4 Separate CDC for TX and RX
- Allows independent clock domain crossing
- RFIC clock derived from AD9361, may drift
- System clock (125 MHz) is stable
- Each path has independent buffering

### 10.5 64-bit DMA Data Width
- Carries 4 x 16-bit samples (I/Q for 2 channels)
- Efficient PCIe utilization (64-bit bus)
- Matches system clock domain width
- Flexible bit-mode conversion (8-bit or 12-bit samples)

---

## 11. Buffer Allocation Statistics

```
Per 4-Channel Configuration:
Reader Buffers:  256 × 4 channels × 8KB = 8 MB
Writer Buffers:  256 × 4 channels × 8KB = 8 MB
Total DMA RAM:   16 MB (kernel-allocated, coherent)

FPGA Internal Buffering:
DMA Writer FIFO: 8192 entries × 64-bit = 64 KB
DMA Reader FIFO: 8192 entries × 64-bit = 64 KB
TX Buffer:       16 entries × 64-bit = 1 KB
RX Buffer:       16 entries × 64-bit = 1 KB
Total FPGA RAM:  ~130 KB (block RAM)

User-Space (Zero-Copy MMAP):
RX MMAP:         2 MB (same as kernel reader buffers)
TX MMAP:         2 MB (same as kernel writer buffers)
Total:           4 MB per application (no extra allocation)

User-Space (Copy-Based):
RX Buffer:       2 MB (malloc'd, independent)
TX Buffer:       2 MB (malloc'd, independent)
Total:           4 MB per application
```

---

## 12. Implementation Best Practices

### 12.1 Recommended Application Pattern

```c
// Initialization
struct litepcie_dma_ctrl dma = {.use_writer = 1, .use_reader = 1};
litepcie_dma_init(&dma, "/dev/m2sdr0", zero_copy=1);  // Enable zero-copy
dma.writer_enable = 1;  // RX enabled
dma.reader_enable = 1;  // TX enabled

// Main loop
for (;;) {
    litepcie_dma_process(&dma);  // Update counts, poll HW
    
    // RX Processing
    while ((buf = litepcie_dma_next_read_buffer(&dma)) != NULL) {
        process_rf_samples(buf, DMA_BUFFER_SIZE);
    }
    
    // TX Processing
    while ((buf = litepcie_dma_next_write_buffer(&dma)) != NULL) {
        generate_rf_samples(buf, DMA_BUFFER_SIZE);
    }
}

litepcie_dma_cleanup(&dma);
```

### 12.2 Overflow/Underflow Mitigation

```c
// Monitor during capture
if (dma.writer_hw_count - dma.writer_sw_count > 200) {
    fprintf(stderr, "WARNING: RX buffer near overflow\n");
    // Consider reducing processing latency
}

// Monitor during playback
if (dma.reader_sw_count - dma.reader_hw_count < 32) {
    fprintf(stderr, "WARNING: TX buffer near underflow\n");
    // Ensure consistent submission rate
}
```

### 12.3 Cache Considerations (ARM/AArch64)

```c
#ifdef __ARM_ARCH
// Before writing to DMA TX buffers
__builtin_arm_dmb(0x9);  // DMB SY (memory barrier)
asm volatile("dc civac, %0" : : "r"(buf));  // Clean+Invalidate

// After reading from DMA RX buffers
asm volatile("dc civac, %0" : : "r"(buf));  // Clean+Invalidate
__builtin_arm_dmb(0x9);  // DMB SY
#endif
```

---

## 13. Summary Table

| Component | Implementation | Size/Count | Notes |
|-----------|----------------|-----------|-------|
| **DMA Buffers** | Coherent memory | 256 x 8KB x 2 dirs | Per-channel allocation |
| **DMA Channels** | Independent | 4 channels | Separate reader/writer |
| **Descriptor Ring** | Looped SG | 256 descriptors | Auto-wrapping |
| **FPGA Buffering** | Dual FIFOs | 8192 entries each | Clock crossing |
| **Pipeline Buffers** | Stream.Buffer | 16 entries x 64-bit | Timing relief |
| **MMAP Layout** | Two regions | 2MB TX + 2MB RX | Zero-copy path |
| **Overflow Threshold** | Software check | >128 buffers pending | Read too slow |
| **Underflow Threshold** | Software check | <0 buffer count | Write too slow |
| **Zero-Copy Gain** | CPU bandwidth | ~2MB/sec saved | No memcpy overhead |

