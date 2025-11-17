# LiteX M2SDR Kernel Driver Architecture - Comprehensive Analysis

## Overview
The M2SDR kernel driver is a sophisticated Linux PCIe driver for the LiteX M2SDR platform, providing high-speed DMA capabilities, UART support, and SATA block device integration. The driver is built modularly with clear separation between PCIe host management, DMA operations, and device-specific subsystems.

---

## 1. KERNEL DRIVER ARCHITECTURE (main.c)

### 1.1 Core Design Principles
- **Module Name**: m2sdr (LitePCIe)
- **License**: BSD-2-Clause
- **Platform**: Xilinx Kintex-7 Gen2 PCIe PHY (X1, X2, X4 variants)
- **Architecture**: Single PCI driver with platform device integration for UART and SATA

### 1.2 Device Structure Hierarchy

```
struct litepcie_device (main device container)
├── struct pci_dev *dev                (PCI device pointer)
├── struct platform_device *uart       (UART subsystem)
├── struct platform_device *sata       (SATA subsystem)
├── uint8_t *bar0_addr                 (Virtual address of PCIe BAR0)
├── phys_addr_t bar0_phys_addr          (Physical address of PCIe BAR0)
├── resource_size_t bar0_size           (Size of BAR0 region)
├── struct litepcie_chan[4] chan        (Up to 4 DMA channels)
├── spinlock_t lock                     (Device synchronization)
├── int channels                        (Number of DMA channels)
├── int irqs                            (Number of allocated IRQs)
├── int minor_base                      (Base minor device number)
└── PTP/PTM clock infrastructure        (PTP clock management)

struct litepcie_chan (Per-channel configuration)
├── struct litepcie_device *litepcie_dev (Back-reference to device)
├── struct litepcie_dma_chan dma        (DMA channel state)
├── struct cdev cdev                    (Character device)
├── uint32_t block_size                 (DMA buffer block size)
├── uint32_t core_base                  (DMA core base address)
├── wait_queue_head_t wait_rd           (Read wait queue)
├── wait_queue_head_t wait_wr           (Write wait queue)
├── int index                           (Channel index)
└── int minor                           (Minor device number)

struct litepcie_dma_chan (DMA channel state)
├── uint32_t base                       (DMA controller base address)
├── uint32_t writer_interrupt           (Writer MSI vector)
├── uint32_t reader_interrupt           (Reader MSI vector)
├── dma_addr_t [DMA_BUFFER_COUNT] reader/writer_handle    (DMA physical addresses)
├── uint32_t* [DMA_BUFFER_COUNT] reader/writer_addr       (DMA virtual addresses)
├── int64_t reader/writer_hw_count      (Hardware-side buffer count)
├── int64_t reader/writer_sw_count      (Software-side buffer count)
├── uint8_t reader/writer_enable        (DMA enable flags)
└── uint8_t reader/writer_lock          (Locking mechanism)
```

### 1.3 Module Initialization and Probe

```
Module Init (litepcie_module_init)
├─ LiteUART subsystem init (liteuart_init)
├─ LiteSATA subsystem init (litesata_init)
├─ Character device class creation (class_create)
├─ Device number allocation (alloc_chrdev_region)
├─ PCI driver registration (pci_register_driver)
└─ Error handling with cleanup

PCI Probe (litepcie_pci_probe)
├─ Device allocation (devm_kzalloc)
├─ PCI device enable (pcim_enable_device)
├─ BAR0 mapping (pcim_iomap_regions)
├─ Version verification
├─ DMA capabilities setup
├─ MSI/MSI-X IRQ allocation (pci_alloc_irq_vectors)
├─ Per-IRQ handler registration (request_irq)
├─ Character device creation (litepcie_alloc_chdev)
├─ DMA buffer allocation (litepcie_dma_init)
├─ Platform device registration (UART, SATA)
└─ PTP clock setup (if CSR_PTM_REQUESTER_BASE available)
```

### 1.4 Device Registration

**Character Device Creation**:
- Creates `/dev/m2sdrX` nodes (one per DMA channel)
- Uses dynamic minor number allocation
- Each channel gets independent file operations for read/write/mmap/ioctl
- Supports up to 32 minor devices (LITEPCIE_MINOR_COUNT)

**Device Number Management**:
```c
litepcie_major          // Dynamically allocated major number
litepcie_minor_idx      // Current minor number index
litepcie_class          // Linux device class "m2sdr"
```

### 1.5 Module Exit and Cleanup

```
PCI Remove (litepcie_pci_remove)
├─ Stop all DMA operations (litepcie_stop_dma)
├─ Disable SATA interrupts (if present)
├─ Disable all MSI interrupts
├─ Unregister PTP clock
├─ Free all allocated IRQs
├─ Unregister UART platform device
├─ Free character devices (litepcie_free_chdev)
├─ Free IRQ vectors (pci_free_irq_vectors)
└─ Implicit devm cleanup (DMA buffers, BAR0 mapping)

Module Exit (litepcie_module_exit)
├─ Unregister PCI driver
├─ Release character device region
├─ Destroy device class
├─ LiteUART subsystem exit
└─ LiteSATA subsystem exit
```

---

## 2. LITEPCIE KERNEL INTEGRATION (litepcie.h)

### 2.1 IOCTL Interface Definition

The driver exposes a comprehensive IOCTL interface for user-space control:

```c
#define LITEPCIE_IOCTL 'S'  // IOCTL magic number

// CSR Register Access
LITEPCIE_IOCTL_REG              // Read/write arbitrary CSR registers
  └─ struct litepcie_ioctl_reg {
      uint32_t addr;      // Register address
      uint32_t val;       // Register value
      uint8_t is_write;   // Write flag
  }

// DMA Control
LITEPCIE_IOCTL_DMA              // Configure DMA loopback
  └─ struct litepcie_ioctl_dma {
      uint8_t loopback_enable;
  }

LITEPCIE_IOCTL_DMA_WRITER       // Control writer DMA
  └─ struct litepcie_ioctl_dma_writer {
      uint8_t enable;     // Enable/disable
      int64_t hw_count;   // Hardware buffer counter
      int64_t sw_count;   // Software buffer counter
  }

LITEPCIE_IOCTL_DMA_READER       // Control reader DMA
  └─ struct litepcie_ioctl_dma_reader {
      uint8_t enable;
      int64_t hw_count;
      int64_t sw_count;
  }

// Memory-mapped DMA Interface
LITEPCIE_IOCTL_MMAP_DMA_INFO    // Get mmap buffer layout
  └─ struct litepcie_ioctl_mmap_dma_info {
      uint64_t dma_tx_buf_offset;    // TX buffer offset in mmap
      uint64_t dma_tx_buf_size;      // Individual TX buffer size
      uint64_t dma_tx_buf_count;     // Number of TX buffers
      uint64_t dma_rx_buf_offset;    // RX buffer offset
      uint64_t dma_rx_buf_size;
      uint64_t dma_rx_buf_count;
  }

LITEPCIE_IOCTL_MMAP_DMA_WRITER_UPDATE   // Update writer software counter
LITEPCIE_IOCTL_MMAP_DMA_READER_UPDATE   // Update reader software counter

// Resource Locking
LITEPCIE_IOCTL_LOCK             // Lock/unlock DMA resources
  └─ struct litepcie_ioctl_lock {
      uint8_t dma_reader_request;     // Request read lock
      uint8_t dma_writer_request;     // Request write lock
      uint8_t dma_reader_release;     // Release read lock
      uint8_t dma_writer_release;     // Release write lock
      uint8_t dma_reader_status;      // Lock status (output)
      uint8_t dma_writer_status;      // Lock status (output)
  }
```

### 2.2 Data Flow Model

**Write Path (Device to Host)**:
```
User Application
    ↓
File write() call
    ↓
litepcie_write() (main.c line 630)
    ├─ Wait for available reader buffers
    ├─ Copy user data to reader_addr[sw_count % BUFFER_COUNT]
    ├─ Increment reader_sw_count
    └─ DMA hardware transfers to PCIe host

Reader DMA Engine
    ├─ Reads from reader_addr[hw_index]
    ├─ Transfers to host memory
    └─ Signals completion via MSI
```

**Read Path (Host to Device)**:
```
PCIe Host
    └─ Writes data to writer_addr[hw_index]

Writer DMA Engine
    ├─ Transfers host data to writer_addr
    └─ Signals completion via MSI

litepcie_read() (main.c line 575)
    ├─ Wait for available data in writer buffers
    ├─ Copy writer_addr[sw_count % BUFFER_COUNT] to user space
    ├─ Increment writer_sw_count
    └─ Return to user application
```

### 2.3 Configuration Parameters

From `config.h`:
```c
#define DMA_CHANNEL_COUNT       1                // Single DMA channel (configurable)
#define DMA_BUFFER_PER_IRQ      8                // Generate MSI every 8 buffers
#define DMA_BUFFER_COUNT        256              // 256 buffers per direction
#define DMA_BUFFER_SIZE         8192             // 8KB per buffer
#define DMA_BUFFER_TOTAL_SIZE   2097152          // 2MB total per direction
```

---

## 3. LITEUART SUPPORT (liteuart.c/h)

### 3.1 Architecture Overview

The LiteUART driver is a platform device driver integrated into the PCIe core, providing serial console functionality.

**Module Type**: Separate platform driver (built into main module)
**Registration**: Called from `litepcie_module_init()` via `liteuart_init()`
**Device**: Platform device registered at probe time with resource pointer

### 3.2 UART Port Structure

```c
struct liteuart_port
├── struct uart_port port              // Linux UART port
├── struct timer_list timer            // Polling timer for RX
├── u32 id                             // Port ID (auto-allocated via xarray)
├── struct workqueue_struct *workqueue // RX processing workqueue
└── struct work_struct work            // RX work item

// Global port array
static DEFINE_XARRAY_FLAGS(liteuart_array, XA_FLAGS_ALLOC);
```

### 3.3 Register Layout

```c
#define OFF_RXTX         0x00  // RX/TX data register
#define OFF_TXFULL       0x04  // TX FIFO full flag (RO)
#define OFF_RXEMPTY      0x08  // RX FIFO empty flag (RO)
#define OFF_EV_STATUS    0x0c  // Event status
#define OFF_EV_PENDING   0x10  // Event pending flags
#define OFF_EV_ENABLE    0x14  // Event enable mask

// Events
#define EV_TX  0x1             // TX ready event
#define EV_RX  0x2             // RX ready event
```

### 3.4 RX Path Implementation

**Polling-Based RX** (No interrupt support):
```
Timer: liteuart_timer() called at uart_poll_timeout intervals
    ├─ While RX FIFO not empty and bytes < 256:
    │   ├─ Read character from OFF_RXTX
    │   ├─ Handle system RQ (uart_handle_sysrq_char)
    │   └─ Insert into TTY buffer (uart_insert_char)
    │
    └─ If > 256 bytes, queue to workqueue
        └─ liteuart_work() processes remaining data

Work Queue: liteuart_work()
    └─ Drain remaining RX data in batches
```

**TX Path**:
```
liteuart_start_tx()
    ├─ Write port->x_char if pending
    └─ While TX buffer has data:
        └─ liteuart_putchar() writes each byte
            ├─ Poll OFF_TXFULL until ready
            └─ Write to OFF_RXTX
```

### 3.5 Console Support

Optional early console for kernel boot output:
```c
#ifdef CONFIG_SERIAL_LITEUART_CONSOLE
├─ Early console: OF_EARLYCON_DECLARE("liteuart", ...)
├─ Regular console: register_console(&liteuart_console)
└─ Device node: /dev/ttyLXUX
```

### 3.6 Platform Device Registration

From main.c probe (line 1542):
```c
#ifdef CSR_UART_XOVER_RXTX_ADDR
// Create platform device with memory resource
tty_res = devm_kzalloc(&dev->dev, sizeof(struct resource), GFP_KERNEL);
tty_res->start = litepcie_dev->bar0_addr + CSR_UART_XOVER_RXTX_ADDR - CSR_BASE;
tty_res->flags = IORESOURCE_REG;
litepcie_dev->uart = platform_device_register_simple("liteuart", 
                                                     litepcie_minor_idx, 
                                                     tty_res, 1);
```

---

## 4. LITESATA SUPPORT (litesata.c/h)

### 4.1 Architecture Overview

**Type**: Block device driver (platform driver)
**Integration**: Dual MSI-based completion + optional polling fallback
**Mode**: PCIe-host staging with DMA to SoC SRAM
**Hardening**: Strict 32-bit DMA with optional bounce buffer enforcement

### 4.2 Block Device Structure

```c
struct litesata_dev
├── struct device *dev                // Parent device
├── struct mutex lock                 // Per-I/O serialization (one DMA at a time)
├── void __iomem *lsident            // SATA identify register region
├── void __iomem *lsphy              // SATA PHY registers
├── void __iomem *lsreader           // SECTOR2MEM DMA (read from disk)
├── void __iomem *lswriter           // MEM2SECTOR DMA (write to disk)
├── struct completion dma_done       // MSI completion object
└── bool dma_32bit                   // 32-bit DMA mode flag
```

### 4.3 Register Layout

```c
// IDENTIFY Controller
#define LITESATA_ID_STRT        0x00  // Start identify (W)
#define LITESATA_ID_DONE        0x04  // Identify done (RO)
#define LITESATA_ID_SRCVLD      0x0c  // Source valid (RO)
#define LITESATA_ID_SRCRDY      0x10  // Source ready (W)
#define LITESATA_ID_SRCDAT      0x14  // Source data (RO)

// PHY Control
#define LITESATA_PHY_ENA        0x00  // PHY enable (W)
#define LITESATA_PHY_STS        0x04  // PHY status (RO)
  #define LSPHY_STS_RDY  BIT(0)       // PHY ready
  #define LSPHY_STS_TX   BIT(1)       // TX ready
  #define LSPHY_STS_RX   BIT(2)       // RX ready
  #define LSPHY_STS_CTL  BIT(3)       // Control ready

// DMA Engines (Reader: SECTOR2MEM, Writer: MEM2SECTOR)
#define LITESATA_DMA_SECT       0x00  // Sector address (W, 48-bit)
#define LITESATA_DMA_NSEC       0x08  // Number of sectors (W, 16-bit)
#define LITESATA_DMA_ADDR       0x0c  // DMA address (W, 64-bit)
#define LITESATA_DMA_STRT       0x14  // Start DMA (W)
#define LITESATA_DMA_DONE       0x18  // DMA done (RO)
#define LITESATA_DMA_ERR        0x1c  // Error status (RO)
```

### 4.4 Data Transfer Mechanism

**Identification Phase** (at probe):
```
litesata_init_ident()
    ├─ Reset PHY (ENA = 0, wait 1ms, ENA = 1, wait 100ms)
    ├─ Verify PHY ready (LSPHY_STS_RDY)
    ├─ Start identify command (ID_STRT = 1)
    ├─ Wait for completion (ID_DONE)
    ├─ Read 256 identify words
    └─ Extract model string and capacity
```

**Read Path** (SECTOR2MEM):
```
litesata_do_bvec() with op=READ
    ├─ Map bio page to DMA address
    ├─ litesata_do_dma(lsreader)
    │   ├─ Program: SECTOR, NSECTORS, ADDR
    │   ├─ Start: DMA_STRT = 1
    │   ├─ Wait for completion (DMA_DONE or MSI)
    │   └─ Check error (DMA_ERR)
    └─ Copy bounce buffer to bio page (if bounced)
```

**Write Path** (MEM2SECTOR):
```
litesata_do_bvec() with op=WRITE
    ├─ Copy bio page to bounce buffer
    ├─ litesata_do_dma(lswriter)
    │   ├─ Program: SECTOR, NSECTORS, ADDR
    │   ├─ Start: DMA_STRT = 1
    │   ├─ Wait for completion
    │   └─ Check error
    └─ Free bounce buffer
```

### 4.5 DMA Completion Mechanism

**MSI-Driven Path**:
```
PCIe MSI Interrupt (SATA_SECTOR2MEM_INTERRUPT or SATA_MEM2SECTOR_INTERRUPT)
    ↓
main.c litepcie_interrupt()
    ├─ Identify SATA IRQ vector
    ├─ Call litesata_msi_signal_reader() or litesata_msi_signal_writer()
    │   └─ complete(&lbd->dma_done)
    └─ Clear MSI vector

litesata_do_dma() - MSI Path:
    ├─ Re-initialize completion object
    ├─ Program and start DMA
    ├─ wait_for_completion_timeout(&lbd->dma_done, timeout_ms)
    │   └─ If timeout, fall back to polling
    └─ Verify DONE bit and check error
```

**Polling-Only Path** (litesata_force_polling=1):
```
litesata_do_dma() - Polling Path:
    ├─ Skip MSI wait
    ├─ Poll DMA_DONE in tight loop with cond_resched()
    └─ Verify error status
```

### 4.6 Bounce Buffer Strategy

**Enforcement Rules**:
```c
litesata_force_bounce = false   // Force all transfers through bounce
litesata_no_bounce = false      // Never bounce (strict 32-bit only)

// Default behavior:
// 1. Try direct DMA mapping (dma_map_page)
// 2. If result address >= 4GiB, allocate GFP_DMA32 bounce buffer
// 3. Copy data to/from bounce buffer
// 4. Free bounce buffer after transfer
```

### 4.7 Module Parameters (Runtime Configurable)

```c
litesata_force_polling          // Force polling instead of MSI
litesata_msi_timeout_ms         // MSI timeout before polling fallback (default: 1ms)
litesata_irq_arm_delay_us       // Delay after DMA start before MSI wait
litesata_early_poll_us          // Early poll window to catch fast DMA completions
litesata_strict_32bit           // Require 32-bit DMA mask (no 64-bit fallback)
litesata_force_bounce           // Always use GFP_DMA32 bounce buffers
litesata_no_bounce              // Never bounce (error if DMA addr >= 4GiB)
```

### 4.8 MSI Notification Hooks

**Global Registration** (main.c integration):
```c
// From litesata.c
void litesata_msi_signal_reader(void)  // Exported symbol
void litesata_msi_signal_writer(void)  // Exported symbol

// Single-instance global pointer
static struct litesata_dev *lbd_global;

// Main.c calls these in interrupt handler
if (irq_vector & (1 << SATA_SECTOR2MEM_INTERRUPT))
    litesata_msi_signal_reader();

if (irq_vector & (1 << SATA_MEM2SECTOR_INTERRUPT))
    litesata_msi_signal_writer();
```

---

## 5. MEMORY MANAGEMENT (mem.h)

### 5.1 Memory Layout

The memory layout is auto-generated by LiteX (mem.h):
```c
#define CSR_BASE    0x00000000L     // Base address of CSR memory region
#define CSR_SIZE    0x00010000      // CSR region size (64KB)

#define MEM_REGIONS "CSR  0x00000000 0x10000"
```

### 5.2 DMA Buffer Allocation Strategy

**Allocation Method**: Device-managed coherent memory (`dmam_alloc_coherent`)

```
Allocation Phase (litepcie_dma_init, line 239):
    For each channel (0 to channels-1):
        For each buffer (0 to DMA_BUFFER_COUNT-1):
            ├─ Allocate reader_addr[j] (8KB coherent memory)
            │   └─ Store DMA handle in reader_handle[j]
            └─ Allocate writer_addr[j] (8KB coherent memory)
                └─ Store DMA handle in writer_handle[j]

Buffer Structure:
    reader_addr[256]        // 256 × 8KB = 2MB reader buffers
    reader_handle[256]      // 256 DMA addresses
    writer_addr[256]        // 256 × 8KB = 2MB writer buffers
    writer_handle[256]      // 256 DMA addresses
```

**Memory Properties**:
- **Coherent**: CPU and device see consistent data (no flushing needed on ARM)
- **Devm-managed**: Automatically freed on device removal
- **GFP_KERNEL**: Allocated with standard kernel memory pressure handling

### 5.3 Memory Mapping to User Space

**mmap Support** (`litepcie_mmap`, line 685):

```c
File mmap(offset=0, size=2MB)
    └─ Maps reader buffers (TX to device)
        ├─ ARM/AArch64: remap_pfn_range with phys_to_virt
        └─ x86/other: dma_mmap_coherent

File mmap(offset=2MB, size=2MB)
    └─ Maps writer buffers (RX from device)
        ├─ ARM/AArch64: remap_pfn_range with phys_to_virt
        └─ x86/other: dma_mmap_coherent

Memory Cache Behavior:
    - Cached (CPU caches enabled)
    - User must flush manually if architecture requires
    - Message printed on first mmap: "Using [ARM/non-ARM] DMA buffer handling"
```

---

## 6. CSR ACCESS (csr.h)

### 6.1 CSR Register Map Overview

The CSR header is auto-generated by LiteX, defining register offsets and bitfield positions for all SoC peripherals.

**Major Sections**:
```
CTRL (0x0000)              - Reset, scratch registers
ICAP (0x1000)              - FPGA reconfiguration
XADC (0x2000)              - Temperature, voltage sensors
DNA (0x2800)               - FPGA DNA identifier
FLASH (0x3000)             - SPI flash control
LEDS (0x3800)              - LED outputs
IDENTIFIER_MEM (0x4000)    - Build identifier string
PCIE_PHY (0x5000)          - PCIe PHY status
PCIE_MSI (0x5800)          - MSI interrupt control
PCIE_DMA0-3 (0x6000-...)   - DMA engine registers
CAPABILITY (0x6800)        - Feature detection
ETH_PHY (0x7000)           - Ethernet PHY
ETH_RX/TX_STREAMER (...)   - Ethernet stream control
TIME_GEN (0x8800)          - PTP time generation
SATA_PHY (0x9000)          - SATA PHY
SI5351 (0xa000)            - Clock generator (I2C + PWM)
GPIO (0xa800)              - GPIO control
PTM_REQUESTER (0xd000)     - PCIe PTM timing
SATA_IDENTIFY (0xd000)     - SATA identify
SATA_MEM2SECTOR (0xd800)   - SATA write DMA
SATA_SECTOR2MEM (0xe000)   - SATA read DMA
CLK_MEASUREMENT (0xf000)   - Clock frequency measurement
```

### 6.2 Inline Access Functions (main.c)

**32-bit Register Access**:
```c
static inline uint32_t litepcie_readl(struct litepcie_device *s, uint32_t addr)
{
    uint32_t val;
    val = readl(s->bar0_addr + addr - CSR_BASE);
    // Optional debug output
    return val;
}

static inline void litepcie_writel(struct litepcie_device *s, uint32_t addr, uint32_t val)
{
    // Optional debug output
    writel(val, s->bar0_addr + addr - CSR_BASE);
}
```

**64-bit Register Access** (PTP):
```c
static u64 litepcie_read64(struct litepcie_device *dev, uint32_t addr)
{
    return (((u64) litepcie_readl(dev, addr) << 32) |
            (litepcie_readl(dev, addr + 4) & 0xffffffff));
}
```

### 6.3 Debug Macros

```c
#define DEBUG_CSR       // Log all register reads/writes
#define DEBUG_MSI       // Log MSI interrupt processing
#define DEBUG_POLL      // Log poll operation details
#define DEBUG_READ      // Log read() operations
#define DEBUG_WRITE     // Log write() operations
```

### 6.4 Common Register Access Patterns

**MSI Control**:
```c
// Enable specific interrupt
v = litepcie_readl(s, CSR_PCIE_MSI_ENABLE_ADDR);
v |= (1 << irq_num);
litepcie_writel(s, CSR_PCIE_MSI_ENABLE_ADDR, v);

// Read active MSI vector
irq_vector = litepcie_readl(s, CSR_PCIE_MSI_VECTOR_ADDR);

// Clear MSI
litepcie_writel(s, CSR_PCIE_MSI_CLEAR_ADDR, clear_mask);
```

**DMA Configuration**:
```c
// Write DMA descriptor
litepcie_writel(s, base + PCIE_DMA_WRITER_TABLE_VALUE_OFFSET, size);
litepcie_writel(s, base + PCIE_DMA_WRITER_TABLE_VALUE_OFFSET + 4, addr_low);
litepcie_writel(s, base + PCIE_DMA_WRITER_TABLE_WE_OFFSET, addr_high);

// Control loop mode
litepcie_writel(s, base + PCIE_DMA_WRITER_TABLE_LOOP_PROG_N_OFFSET, 1);

// Enable DMA
litepcie_writel(s, base + PCIE_DMA_WRITER_ENABLE_OFFSET, 1);
```

---

## 7. DEVICE REGISTRATION AND INITIALIZATION

### 7.1 Character Device Registration Flow

```
Module Init (litepcie_module_init, line 1737)
    ├─ liteuart_init()                      // Initialize UART subsystem
    ├─ litesata_init()                      // Initialize SATA subsystem
    │
    ├─ class_create(LITEPCIE_NAME)         // Create "m2sdr" device class
    │
    ├─ alloc_chrdev_region()                // Allocate major/minor numbers
    │   └─ litepcie_major, litepcie_minor_idx = assigned range
    │
    ├─ pci_register_driver(&litepcie_pci_driver)
    │   └─ Calls litepcie_pci_probe() for each matching PCI device
    │
    └─ Return 0 (success)

PCI Probe (litepcie_pci_probe, line 1362)
    ├─ Allocate litepcie_device structure (devm_kzalloc)
    ├─ pcim_enable_device()                 // Enable PCI device
    ├─ Verify device revision (must be 0)
    ├─ Verify BAR0 configuration
    ├─ pcim_iomap_regions(BIT(0))          // Map BAR0 to kernel VA
    │
    ├─ Reset LitePCIe core (if CSR_CTRL_RESET_ADDR)
    ├─ Read and log FPGA identifier
    ├─ pci_set_master()                     // Enable bus mastering
    ├─ dma_set_mask(..., DMA_BIT_MASK(64)) // Configure DMA addressing
    │
    ├─ Allocate MSI/MSI-X vectors
    │   ├─ Try MSI-X first (if CSR_PCIE_MSI_PBA_ADDR)
    │   └─ Fall back to MSI
    │
    ├─ Register IRQ handlers (one per MSI vector)
    │   └─ request_irq(pci_irq_vector(dev, i), litepcie_interrupt, ...)
    │
    ├─ litepcie_alloc_chdev()               // Create character devices
    │   ├─ cdev_init() and cdev_add() for each channel
    │   └─ device_create() for each /dev/m2sdrX node
    │
    ├─ Initialize DMA channels
    │   ├─ Set channel base addresses, interrupt vectors
    │   ├─ Initialize wait queues
    │   └─ litepcie_dma_init() - allocate coherent buffers
    │
    ├─ Register UART platform device (if CSR_UART_XOVER_RXTX_ADDR)
    │   ├─ Create resource with IORESOURCE_REG type
    │   └─ platform_device_register_simple("liteuart", ...)
    │
    ├─ Register SATA platform device (if CSR_SATA_PHY_BASE and enabled)
    │   ├─ Create 4 resources (ident, phy, reader, writer)
    │   ├─ platform_device_register_full(&pinfo)
    │   ├─ devm_add_action_or_reset() for cleanup
    │   └─ Enable SATA MSI interrupts
    │
    ├─ Setup PTP clock (if CSR_PTM_REQUESTER_BASE)
    │   ├─ Initialize PTP capabilities structure
    │   ├─ ptp_clock_register()
    │   ├─ Enable time counter
    │   ├─ Trigger PTM requests
    │   └─ Store T1/T4 calibration values
    │
    └─ Return 0 (success)
```

### 7.2 File Operations Registration

```c
static const struct file_operations litepcie_fops = {
    .owner          = THIS_MODULE,
    .unlocked_ioctl = litepcie_ioctl,
    .open           = litepcie_open,
    .release        = litepcie_release,
    .read           = litepcie_read,
    .poll           = litepcie_poll,
    .write          = litepcie_write,
    .mmap           = litepcie_mmap,
};
```

### 7.3 Open/Release Operations

**litepcie_open** (line 521):
```
Opens /dev/m2sdrX
    ├─ Allocate per-file private data (litepcie_chan_priv)
    ├─ Store channel pointer in private_data
    ├─ Clear reader counters (if not already active)
    └─ Clear writer counters (if not already active)
```

**litepcie_release** (line 547):
```
Closes /dev/m2sdrX
    ├─ Disable reader MSI interrupt (if reader was active)
    ├─ Stop reader DMA (litepcie_dma_reader_stop)
    ├─ Disable writer MSI interrupt (if writer was active)
    ├─ Stop writer DMA (litepcie_dma_writer_stop)
    ├─ Free private data
    └─ Return 0
```

### 7.4 DMA Initialization Details

**DMA Startup** (`litepcie_dma_writer_start`, line 277):
```c
1. Disable DMA and flush table
2. Clear loop programming counter
3. For each buffer (0 to DMA_BUFFER_COUNT-1):
   └─ Write descriptor to table:
      ├─ Buffer size (with IRQ disable flag)
      ├─ Lower 32 bits of DMA address
      └─ Upper 32 bits of DMA address (via _WE register)
4. Set loop programming counter to 1
5. Clear software/hardware counters
6. Enable DMA writer
7. Enable DMA synchronizer (RX or TX+RX mode)
```

**DMA Shutdown** (`litepcie_dma_writer_stop`, line 317):
```c
1. Clear loop programming counter
2. Flush the descriptor table
3. Wait 1000 microseconds
4. Disable DMA writer
5. Flush again
6. Disable DMA synchronizer (only if reader not active)
7. Clear counters
```

### 7.5 Interrupt Handling

**MSI Dispatch** (`litepcie_interrupt`, line 426):

```c
Main interrupt handler:
    1. Read MSI vector (CSR_PCIE_MSI_VECTOR_ADDR or per-IRQ mapping)
    2. Read MSI enable mask (CSR_PCIE_MSI_ENABLE_ADDR)
    3. Mask vector with enable bits
    4. For each DMA channel:
       ├─ Check reader interrupt bit
       │   ├─ Read loop status register
       │   ├─ Update reader_hw_count with loop counter
       │   ├─ Handle wrap-around (counter overflow)
       │   ├─ Wake up readers (wake_up_interruptible &chan->wait_wr)
       │   └─ Add bit to clear mask
       │
       └─ Check writer interrupt bit
           ├─ Read loop status register
           ├─ Update writer_hw_count with loop counter
           ├─ Handle wrap-around
           ├─ Wake up writers (wake_up_interruptible &chan->wait_rd)
           └─ Add bit to clear mask
    
    5. Handle SATA completion interrupts (if present)
       ├─ SATA_SECTOR2MEM_INTERRUPT → litesata_msi_signal_reader()
       └─ SATA_MEM2SECTOR_INTERRUPT → litesata_msi_signal_writer()
    
    6. Clear MSI vector (if CSR_PCIE_MSI_CLEAR_ADDR available)
    
    7. Return IRQ_HANDLED
```

---

## 8. ADVANCED FEATURES

### 8.1 PTP/PTM Clock Integration

The driver supports IEEE 1588 PTP with PCIe PTM (PCIe Precision Time Measurement) for synchronized timing.

**PTP Operations** (main.c):
```c
gettimex64()    // Get current device time + system cross-timestamp
settime64()     // Set device time
adjtime()       // Adjust time by delta
adjfine()       // Adjust frequency (in ppb)
getcrosststamp() // Get synchronized device/system timestamps
enable()        // Enable features (not supported)
```

**Register Access**:
```c
#define TIME_CONTROL_WRITE_TIME_L  CSR_TIME_GEN_WRITE_TIME_ADDR + 4
#define TIME_CONTROL_WRITE_TIME_H  CSR_TIME_GEN_WRITE_TIME_ADDR + 0
#define TIME_CONTROL_READ_TIME_L   CSR_TIME_GEN_READ_TIME_ADDR + 4
#define TIME_CONTROL_READ_TIME_H   CSR_TIME_GEN_READ_TIME_ADDR + 0
```

### 8.2 Capability Detection

The driver can dynamically detect SoC capabilities:
```c
if (litepcie_soc_has_sata(litepcie_dev))
    // Register SATA platform device with MSI support
```

---

## Summary Table: File Organization

| File | Lines | Purpose |
|------|-------|---------|
| main.c | 1800 | Core PCIe driver, DMA control, interrupt handling, device registration |
| litepcie.h | 77 | IOCTL interface definitions and structures |
| liteuart.c | 550 | Serial UART driver (platform device, polling-based RX) |
| liteuart.h | 7 | UART init/exit exports |
| litesata.c | 583 | SATA block device driver (MSI + polling, bounce buffering) |
| litesata.h | 10 | SATA init/exit and MSI notification hooks |
| mem.h | 16 | Auto-generated memory layout (CSR_BASE, CSR_SIZE) |
| csr.h | 704 | Auto-generated CSR register map |
| config.h | 64 | DMA buffer configuration, PCIe PHY IDs |
| litex.h | 84 | Endian-safe CSR access helpers |
| soc.h | 31 | Auto-generated SoC configuration constants |

