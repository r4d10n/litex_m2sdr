# LiteX M2SDR Header and Capability System Analysis

## Executive Summary

The LiteX M2SDR gateware implements two critical hardware-software interface systems:

1. **Header System** (`header.py`): Manages insertion/extraction of packet headers and timestamps for TX/RX datapaths
2. **Capability System** (`capability.py`): Provides read-only hardware feature discovery and configuration reporting to software

These systems enable software to discover available hardware features and their configurations, while also providing real-time header/timestamp management for data streaming.

---

## 1. Header Generation System

### Overview
The header system provides configurable packet framing with metadata (header + timestamp) insertion/extraction for both TX and RX datapaths. It operates as a dual-mode finite state machine that can insert headers on RX or extract them on TX.

### Core Architecture

#### 1.1 HeaderInserterExtracter Class
**File**: `/home/user/litex_m2sdr/litex_m2sdr/gateware/header.py` (Lines 18-204)

```python
class HeaderInserterExtracter(LiteXModule):
    def __init__(self, mode="inserter", data_width=64, with_csr=True):
        assert data_width == 64
        assert mode in ["inserter", "extracter"]
        self.sink   = sink   = stream.Endpoint(dma_layout(data_width))  # Input
        self.source = source = stream.Endpoint(dma_layout(data_width))  # Output
        
        self.reset         = Signal()                # Input: Reset signal
        self.update        = Signal()                # Output: Update flag
        self.header        = Signal(64)              # 64-bit header data
        self.timestamp     = Signal(64)              # 64-bit timestamp data
        self.enable        = Signal()                # CSR: Module enable
        self.header_enable = Signal()                # CSR: Header processing enable
        self.frame_cycles  = Signal(32)              # CSR: Frame length in 64-bit words
```

**Key Features**:
- **Dual Data Path**: Stream-based sink/source for DMA integration
- **64-bit Architecture**: Fixed 64-bit word size for header, timestamp, and frame data
- **Configurable Operation Modes**: Can operate as header inserter (RX) or extracter (TX)
- **Frame-Based Framing**: Divides data into configurable frame sizes with metadata

#### 1.2 Finite State Machine (FSM)
The module uses a 4-state FSM that operates differently based on mode:

**State Transitions**:
```
RESET → IDLE → [HEADER → TIMESTAMP → FRAME → HEADER] (when header_enable=1)
                [FRAME → IDLE] (when header_enable=0)
```

**State Behaviors**:

| State | Inserter Behavior | Extracter Behavior |
|-------|---|---|
| **RESET** | Initialize cycle counter to 0 | Initialize cycle counter to 0 |
| **IDLE** | Wait for header_enable signal | Wait for header_enable signal |
| **HEADER** | Output self.header to source (first=1) | Capture sink.data as header |
| **TIMESTAMP** | Output self.timestamp to source | Capture sink.data as timestamp |
| **FRAME** | Pass-through sink→source, count cycles | Pass-through sink→source, count cycles |

#### 1.3 Frame Cycle Counting
```python
# FSM.act("FRAME",
#     sink.connect(source, omit={"first"}),
#     NextValue(self.update, 0),
#     If(self.header_enable,
#         source.first.eq((cycles == 0) & (mode == "extracter")),
#         source.last.eq( cycles == (self.frame_cycles - 1)),
#         If(source.valid & source.ready,
#             NextValue(cycles, cycles + 1),
#             If(source.last,
#                 NextValue(cycles, 0),
#                 NextState("HEADER")  # Loop back to header
#             )
#         )
#     )
# )
```

**Packet Structure** (with headers enabled):
```
[Header (64-bit)] [Timestamp (64-bit)] [Frame Data (64-bit word 0)] ... [Frame Data (64-bit word N)]
                                        ^ cycles = 0, first=1              ^ cycles = N-1, last=1
```

### 1.4 CSR Interface (Control/Status Registers)

**Default CSR Mappings** (Lines 126-145):
```
_control (CSRStorage, 2 fields):
  ├─ enable (bit 0)          : Module enable (default: 1)
  └─ header_enable (bit 1)   : Header processing enable (default: 0)

_frame_cycles (CSRStorage):
  └─ 32-bit value            : Frame length in 64-bit words (default: 8192/8 - 2 = 1022)
```

**Frame Cycles Calculation**:
- Default: 1022 words × 8 bytes/word = 8176 bytes per frame
- This excludes the 2 metadata words (header + timestamp)

### 1.5 Specialized Implementations

#### TXHeaderExtracter (Line 149-155)
```python
class TXHeaderExtracter(HeaderInserterExtracter):
    def __init__(self, data_width=128, with_csr=True):
        HeaderInserterExtracter.__init__(self,
            mode       = "extracter",  # Extract headers from TX data
            data_width = data_width,
            with_csr   = with_csr,
        )
```
**Purpose**: Extract metadata from transmitted packets
- Reads TX stream, captures header and timestamp from first two words
- Updates last_tx_header and last_tx_timestamp CSRs

#### RXHeaderInserter (Line 159-165)
```python
class RXHeaderInserter(HeaderInserterExtracter):
    def __init__(self, data_width=128, with_csr=True):
        HeaderInserterExtracter.__init__(self,
            mode       = "inserter",   # Insert headers into RX data
            data_width = data_width,
            with_csr   = with_csr,
        )
```
**Purpose**: Insert metadata into received packets
- Generates TX stream with injected header and timestamp
- Updates last_rx_header and last_rx_timestamp CSRs

#### TXRXHeader (Line 169-203)
```python
class TXRXHeader(LiteXModule):
    def __init__(self, data_width, with_csr=True):
        self.tx = TXHeaderExtracter(data_width, with_csr)  # TX path
        self.rx = RXHeaderInserter(data_width, with_csr)   # RX path
        
        # CSR Status Registers
        if with_csr:
            self.last_tx_header    = CSRStatus(64, description="Last TX Header")
            self.last_tx_timestamp = CSRStatus(64, description="Last TX Timestamp")
            self.last_rx_header    = CSRStatus(64, description="Last RX Header")
            self.last_rx_timestamp = CSRStatus(64, description="Last RX Timestamp")
            
            # Updates on fsm.update signal
            self.sync += [
                If(self.tx.update,
                    self.last_tx_header.status.eq(self.tx.header),
                    self.last_tx_timestamp.status.eq(self.tx.timestamp),
                ),
                If(self.rx.update,
                    self.last_rx_header.status.eq(self.rx.header),
                    self.last_rx_timestamp.status.eq(self.rx.timestamp),
                )
            ]
```

**Composite Interface**:
- Combines TX and RX header processing
- Provides 4 CSRStatus registers for software to read captured metadata
- Enables both datapaths to operate independently with synchronized status

### 1.6 Integration in M2SDR

**Usage in litex_m2sdr.py**:
```python
# TX/RX Header Extracter/Inserter
self.header = TXRXHeader(data_width=64)
self.comb += [
    self.header.rx.header.eq(0x5aa5_5aa5_5aa5_5aa5),  # Placeholder header
    self.header.rx.timestamp.eq(self.time_gen.time),  # Use system time generator
]

# AD9361 <-> Header
self.comb += [
    # ... datapath connections
]
```

**Key Configuration**:
- **Data Width**: 64-bit (fixed by assertion in HeaderInserterExtracter)
- **Header Source**: Arbitrary constant (0x5aa5_5aa5_5aa5_5aa5)
- **Timestamp Source**: Real-time from TimeGenerator module
- **Default Frame Cycles**: 1022 × 8-byte words

---

## 2. Capability Reporting Mechanism

### Overview
The Capability module provides static hardware feature discovery through read-only CSRs. Software queries this module at startup to determine which subsystems are available and how they are configured.

### Core Architecture

#### 2.1 Capability Class
**File**: `/home/user/litex_m2sdr/litex_m2sdr/gateware/capability.py` (Lines 13-119)

```python
class Capability(LiteXModule):
    """
    Capability Module for LiteX M2SDR.
    Provides read-only CSRs for hardware feature discovery and configuration.
    """
    def __init__(self,
        api_version_str,
        pcie_enabled, pcie_speed, pcie_lanes, pcie_ptm,
        eth_enabled, eth_speed,
        sata_enabled, sata_gen,
        gpio_enabled,
        wr_enabled):
```

**Design Pattern**: Static initialization with runtime read-only CSRs
- All parameters are set at gateware generation time
- Software cannot modify capabilities (read-only)
- Enables feature detection without runtime negotiation

#### 2.2 CSR Registers

##### API Version Register (Lines 45-52)
```python
_api_version = CSRStatus(32, description="API Version", reset=api_version)

# Encoding: major.minor format
# Example: "1.0" → major=1, minor=0 → 0x00010000
major, minor = map(int, api_version_str.split('.'))
api_version = (major << 16) | minor
```

**Version Format**:
| Bits | Field | Range |
|------|-------|-------|
| [31:16] | Major Version | 0-65535 |
| [15:0] | Minor Version | 0-65535 |

**Current Version**: 0x00010000 (v1.0)

##### Features Bitfield (Lines 54-62)
```python
_features = CSRStatus(32, fields=[
    CSRField("pcie", size=1, offset=0, reset=int(pcie_enabled),
        description="PCIe is present."),
    CSRField("eth",  size=1, offset=1, reset=int(eth_enabled),
        description="Ethernet is present."),
    CSRField("sata", size=1, offset=2, reset=int(sata_enabled),
        description="SATA is present."),
    CSRField("gpio", size=1, offset=3, reset=int(gpio_enabled),
        description="GPIO is present."),
    CSRField("wr",   size=1, offset=4, reset=int(wr_enabled),
        description="White Rabbit is present."),
    # Bits [31:5] reserved for future features
])
```

**Feature Bits**:
```
Bit 0: PCIe       (1 = present, 0 = absent)
Bit 1: Ethernet   (1 = present, 0 = absent)
Bit 2: SATA       (1 = present, 0 = absent)
Bit 3: GPIO       (1 = present, 0 = absent)
Bit 4: White Rabbit (1 = present, 0 = absent)
Bits [31:5]: Reserved (must be 0)
```

##### PCIe Configuration Register (Lines 65-86)
```python
_pcie_config = CSRStatus(32, fields=[
    CSRField("speed", size=2, offset=0, reset=pcie_speed_value, values=[
        ("``0b00``", "Gen1"),
        ("``0b01``", "Gen2"),
    ]),
    CSRField("lanes", size=2, offset=2, reset=pcie_lanes_value, values=[
        ("``0b00``", "X1"),
        ("``0b01``", "X2"),
        ("``0b10``", "X4"),
        ("``0b11``", "Reserved"),
    ]),
    CSRField("ptm", size=1, offset=4, reset=int(pcie_ptm), values=[
        ("``0``", "PTM disabled or not present."),
        ("``1``", "PTM enabled."),
    ]),
])

# Speed mapping
self.pcie_speed_map = {"gen1": 0, "gen2": 1}

# Lanes mapping
self.pcie_lanes_map = {1: 0, 2: 1, 4: 2}
```

**PCIe Register Layout**:
```
[31:5] Reserved
[4]    PTM Enable      (0 = disabled, 1 = enabled)
[3:2]  Lane Count      (0 = x1, 1 = x2, 2 = x4, 3 = reserved)
[1:0]  Speed           (0 = Gen1, 1 = Gen2)
```

**Valid Configurations**:
- Gen1 x1, Gen1 x2, Gen1 x4
- Gen2 x1, Gen2 x2, Gen2 x4

##### Ethernet Configuration Register (Lines 88-100)
```python
_eth_config = CSRStatus(32, fields=[
    CSRField("speed", size=2, offset=0, reset=eth_speed_value, values=[
        ("``0b00``", "1Gbps"),
        ("``0b01``", "2.5Gbps"),
        ("``0b10``", "Reserved"),
        ("``0b11``", "Reserved"),
    ]),
])

# Speed mapping
self.eth_speed_map = {"1000basex": 0, "2500basex": 1}
```

**Ethernet Register Layout**:
```
[31:2]  Reserved
[1:0]   Speed     (0 = 1Gbps, 1 = 2.5Gbps)
```

**PHY Types**:
- "1000basex": 1 Gigabit Ethernet (SFP)
- "2500basex": 2.5 Gigabit Ethernet (SFP+)

##### SATA Configuration Register (Lines 102-118)
```python
_sata_config = CSRStatus(32, fields=[
    CSRField("gen", size=2, offset=0, reset=sata_gen_value, values=[
        ("``0b00``", "Gen1"),
        ("``0b01``", "Gen2"),
        ("``0b10``", "Gen3"),
        ("``0b11``", "Reserved"),
    ]),
])

# Generation mapping
self.sata_gen_map = {
    "gen1": 0,  # 1.5 Gbps
    "gen2": 1,  # 3.0 Gbps
    "gen3": 2,  # 6.0 Gbps
}
```

**SATA Register Layout**:
```
[31:2]  Reserved
[1:0]   Generation  (0 = Gen1 1.5Gbps, 1 = Gen2 3.0Gbps, 2 = Gen3 6.0Gbps)
```

### 2.3 CSR Address Mapping

All registers are read-only CSRStatus instances. No explicit addresses provided in the module - these are allocated by the LiteX SoC CSR arbiter.

**Register Summary**:
| Register | Bits | Type | Purpose |
|----------|------|------|---------|
| _api_version | 32 | CSRStatus | API version (major.minor) |
| _features | 32 | CSRStatus | Feature presence bitfield |
| _pcie_config | 32 | CSRStatus | PCIe speed, lanes, PTM config |
| _eth_config | 32 | CSRStatus | Ethernet speed config |
| _sata_config | 32 | CSRStatus | SATA generation config |

### 2.4 Integration in M2SDR

**Usage in litex_m2sdr.py**:
```python
self.capability = Capability(
    # API Version
    api_version_str = "1.0",

    # PCIe Capabilities
    pcie_enabled    = with_pcie,        # Boolean
    pcie_speed      = {1: "gen1", 2: "gen2"}[pcie_gen],
    pcie_lanes      = pcie_lanes,       # 1, 2, or 4
    pcie_ptm        = with_pcie_ptm,    # Boolean

    # Ethernet Capabilities
    eth_enabled     = with_eth,
    eth_speed       = eth_phy,          # "1000basex" or "2500basex"

    # SATA Capabilities
    sata_enabled    = with_sata,
    sata_gen        = {1: "gen1", 2: "gen2", 3: "gen3"}[sata_gen],

    # GPIO Capabilities
    gpio_enabled    = with_gpio,

    # White Rabbit Capabilities
    wr_enabled      = with_white_rabbit,
)
```

**Configuration Sources**:
- `with_pcie`: Boolean from build arguments
- `pcie_gen`: PCIe generation selector (1 or 2)
- `pcie_lanes`: PCIe lane count (1, 2, or 4)
- `eth_phy`: Ethernet PHY type string
- `sata_gen`: SATA generation (1, 2, or 3)
- `with_gpio`, `with_eth`, `with_sata`, `with_white_rabbit`: Feature enable flags

---

## 3. Version and Feature Discovery

### 3.1 Discovery Process

**Software-Initiated Discovery Flow**:

```
Software (Driver)
    ↓
    Read _api_version
    ↓
    Check API compatibility (major version match)
    ↓
    Read _features bitfield
    ↓
    For each enabled feature:
        Read appropriate config register (_pcie_config, _eth_config, _sata_config)
        ↓
        Initialize feature driver
    ↓
    Hardware initialization complete
```

### 3.2 API Version Contract

**Version Semantics**:
- **Major Version Change**: Breaking API changes (software must match)
- **Minor Version Change**: Backward-compatible additions (higher minor = more features)

**Current Version**: 1.0
- Indicates base API for M2SDR gateware
- Software expects major version = 1
- Minor version = 0 establishes baseline

### 3.3 Feature Detection Pattern

**Pseudo-code for Feature Detection**:
```c
// Read capabilities register
uint32_t features = read_csr(capability.features);

// Check each feature
if (features & (1 << 0)) {  // PCIe present
    uint32_t pcie_cfg = read_csr(capability.pcie_config);
    uint8_t speed = (pcie_cfg >> 0) & 0x3;  // bits [1:0]
    uint8_t lanes = (pcie_cfg >> 2) & 0x3;  // bits [3:2]
    uint8_t ptm   = (pcie_cfg >> 4) & 0x1;  // bit [4]
    
    // Configure PCIe based on speed, lanes, ptm
}

if (features & (1 << 1)) {  // Ethernet present
    uint32_t eth_cfg = read_csr(capability.eth_config);
    uint8_t speed = (eth_cfg >> 0) & 0x3;  // bits [1:0]
    
    // Configure Ethernet based on speed
}

// ... similar for SATA, GPIO, White Rabbit
```

### 3.4 Extensibility

**Reserved Bits**:
- All configuration registers have reserved bits for future expansion
- Software should mask unknown fields to ensure forward compatibility
- New minor versions can add new capability fields without breaking major version

---

## 4. Software-Hardware Interface Definitions

### 4.1 Header Interface Signals

#### Inserter Mode (RX Path)
```
Input Signals:
  - sink.valid        : Input data valid flag
  - sink.data[63:0]   : Input data (64-bit words)
  - sink.first        : First word of frame (if coming from previous stage)
  - sink.last         : Last word of frame

Output Signals:
  - source.valid      : Output data valid flag
  - source.data[63:0] : Output data with inserted header/timestamp
  - source.first      : First word flag (in header)
  - source.last       : Last word flag (in frame data)
  - source.ready      : Ready to accept output data

Control Signals:
  - reset             : Module reset
  - enable            : Module enable (from CSR)
  - header_enable     : Enable header insertion/extraction (from CSR)
  - frame_cycles      : Frame length in 64-bit words (from CSR)

Data Signals:
  - header            : Header value to insert (input from CSR)
  - timestamp         : Timestamp value to insert (input from CSR)
  - update            : Pulse when header/timestamp captured (output)
```

#### Extracter Mode (TX Path)
```
Input Signals:
  - sink.valid        : Input data valid flag
  - sink.data[63:0]   : Input data (must start with header, then timestamp)
  - sink.first        : Indicates first word (should be header)

Output Signals:
  - source.valid      : Output data valid flag
  - source.data[63:0] : Output data (header/timestamp extracted, frame data passed through)
  - source.first      : First word flag (in frame, not header)
  - source.last       : Last word flag

Control Signals:
  - reset             : Module reset
  - enable            : Module enable (from CSR)
  - header_enable     : Enable header insertion/extraction (from CSR)
  - frame_cycles      : Frame length in 64-bit words (from CSR)

Data Signals:
  - header            : Extracted header value (output)
  - timestamp         : Extracted timestamp value (output)
  - update            : Pulse when header/timestamp extracted (output)
```

### 4.2 Capability Interface Signals

```
CSR Registers (All Read-Only):
  ├─ _api_version (32-bit):
  │   └─ bits[31:0]    : API version (major << 16 | minor)
  │
  ├─ _features (32-bit):
  │   ├─ bit[0]        : PCIe present flag
  │   ├─ bit[1]        : Ethernet present flag
  │   ├─ bit[2]        : SATA present flag
  │   ├─ bit[3]        : GPIO present flag
  │   ├─ bit[4]        : White Rabbit present flag
  │   └─ bits[31:5]    : Reserved
  │
  ├─ _pcie_config (32-bit, valid if features.pcie=1):
  │   ├─ bits[1:0]     : PCIe speed (0=Gen1, 1=Gen2)
  │   ├─ bits[3:2]     : PCIe lanes (0=x1, 1=x2, 2=x4)
  │   ├─ bit[4]        : PTM enable flag
  │   └─ bits[31:5]    : Reserved
  │
  ├─ _eth_config (32-bit, valid if features.eth=1):
  │   ├─ bits[1:0]     : Ethernet speed (0=1Gbps, 1=2.5Gbps)
  │   └─ bits[31:2]    : Reserved
  │
  └─ _sata_config (32-bit, valid if features.sata=1):
      ├─ bits[1:0]     : SATA generation (0=Gen1, 1=Gen2, 2=Gen3)
      └─ bits[31:2]    : Reserved

All registers are word-aligned (4-byte) addresses within the CSR address space.
```

### 4.3 Protocol Semantics

#### Header/Timestamp Update Protocol
```
When mode="extracter" (TX path):
  1. sink.data[63:0] contains header value (sink.first=1)
  2. sink.data[63:0] contains timestamp value (next cycle)
  3. update pulse indicates both have been captured
  4. last_tx_header and last_tx_timestamp are updated synchronously

When mode="inserter" (RX path):
  1. self.header is set to value to insert
  2. self.timestamp is set to value to insert
  3. source emits header word (first=1)
  4. source emits timestamp word
  5. update pulse indicates transmission started
```

#### Frame Framing Protocol
```
With header_enable=1:
  Frame Size = frame_cycles * 8 bytes

Packet Format:
  [Header (8 bytes, cycles=∞)]
  [Timestamp (8 bytes, cycles=∞)]
  [Data word 0 (8 bytes, cycles=0, first=1)]
  [Data word 1 (8 bytes, cycles=1)]
  ...
  [Data word N-1 (8 bytes, cycles=N-1, last=1)]
  [Header (8 bytes, cycles=∞)]
  ...repeat

With header_enable=0:
  All data passed through without header/timestamp injection/extraction
  cycles counter remains 0
```

---

## 5. Register Mapping and CSR Generation

### 5.1 CSR Architecture

Both modules use LiteX's CSR (Control/Status Register) framework:

```python
from litex.soc.interconnect.csr import *

# CSRStorage: Read/Write registers
self._control = CSRStorage(fields=[...])

# CSRStatus: Read-only registers (constant value)
self._api_version = CSRStatus(32, reset=api_version)

# CSRField: Individual fields within a CSRStorage/CSRStatus
CSRField("field_name", size=bits, offset=bit_offset, reset=value)
```

### 5.2 Header CSR Mapping

**_control (CSRStorage)**:
```
Offset: 0x00 (in header module base address)
Size: 32-bit
Read/Write

Bit Layout:
  [1] header_enable - Header insertion/extraction enable
  [0] enable        - Module enable
  [31:2] (reserved)
```

**_frame_cycles (CSRStorage)**:
```
Offset: 0x04 (in header module base address)
Size: 32-bit
Read/Write

Bits: [31:0] - Frame length in 64-bit words
Default: 1022 (1022 * 8 = 8176 bytes per frame)
```

**_last_tx_header / _last_rx_header (CSRStatus)**:
```
Read-Only 64-bit registers
Updated when FSM emits 'update' pulse in extracter/inserter
```

**_last_tx_timestamp / _last_rx_timestamp (CSRStatus)**:
```
Read-Only 64-bit registers
Updated when FSM emits 'update' pulse in extracter/inserter
```

### 5.3 Capability CSR Mapping

**_api_version (CSRStatus)**:
```
Offset: 0x00 (in capability module base address)
Size: 32-bit
Read-Only, Constant: 0x00010000 (v1.0)

No fields breakdown, monolithic 32-bit value
```

**_features (CSRStatus)**:
```
Offset: 0x04 (in capability module base address)
Size: 32-bit
Read-Only, Set at gateware generation time

Bit Layout:
  [0] pcie - PCIe present
  [1] eth  - Ethernet present
  [2] sata - SATA present
  [3] gpio - GPIO present
  [4] wr   - White Rabbit present
  [31:5]   - Reserved (always 0)
```

**_pcie_config (CSRStatus)**:
```
Offset: 0x08 (in capability module base address)
Size: 32-bit
Read-Only, Valid only if features.pcie=1

Bit Layout:
  [1:0]   speed - PCIe speed (0=Gen1, 1=Gen2)
  [3:2]   lanes - PCIe lanes (0=x1, 1=x2, 2=x4, 3=reserved)
  [4]     ptm   - Precision Time Measurement enable
  [31:5]  -     - Reserved
```

**_eth_config (CSRStatus)**:
```
Offset: 0x0C (in capability module base address)
Size: 32-bit
Read-Only, Valid only if features.eth=1

Bit Layout:
  [1:0]   speed - Ethernet speed (0=1Gbps, 1=2.5Gbps)
  [31:2]  -     - Reserved
```

**_sata_config (CSRStatus)**:
```
Offset: 0x10 (in capability module base address)
Size: 32-bit
Read-Only, Valid only if features.sata=1

Bit Layout:
  [1:0]   gen   - SATA generation (0=Gen1, 1=Gen2, 2=Gen3)
  [31:2]  -     - Reserved
```

### 5.4 Memory-Mapped Address Space

The actual CSR addresses are assigned by the LiteX SoC CSR arbiter based on module registration order. In the M2SDR SoC:

```python
# In BaseSoC.__init__():
self.capability = Capability(...)  # Registered in SoC
self.header = TXRXHeader(...)      # Registered in SoC
```

**Register Access Pattern (Software)**:
```c
// Discover capabilities
uint32_t api_version = readl(base_addr + capability_api_version_offset);
uint32_t features = readl(base_addr + capability_features_offset);

// Enable header module
writel(base_addr + header_control_offset, 0x1);  // enable=1

// Set frame size
writel(base_addr + header_frame_cycles_offset, 1022);

// Enable headers
writel(base_addr + header_control_offset, 0x3);  // enable=1, header_enable=1

// Read back captured header/timestamp
uint64_t last_tx_header = readl(base_addr + header_last_tx_header_offset);
uint64_t last_tx_ts = readl(base_addr + header_last_tx_timestamp_offset);
```

### 5.5 CSR Field Encoding Reference

**CSRField Definition Pattern**:
```python
CSRField(
    name,                    # Field name (lowercase_with_underscores)
    size=n,                  # Bit width
    offset=m,                # LSB position in register
    reset=value,             # Default value
    values=[],               # (Optional) Enumeration of values
    description="..."        # Human-readable description
)
```

**Example from capability.py**:
```python
CSRField("speed", size=2, offset=0, reset=pcie_speed_value, values=[
    ("``0b00``", "Gen1"),
    ("``0b01``", "Gen2"),
], description="PCIe speed configuration."),
```

Maps to:
- Bits [1:0] of register
- Enumerated values: 0=Gen1, 1=Gen2
- Default set at gateware generation time

---

## Summary Table: Interface Comparison

| Aspect | Header System | Capability System |
|--------|---------------|-------------------|
| **Purpose** | Real-time packet metadata | Static feature discovery |
| **Register Type** | CSRStorage (R/W) | CSRStatus (R/O) |
| **Data Width** | 64-bit (fixed) | 32-bit (per register) |
| **Update Rate** | Frame-based | Initialization only |
| **Modes** | Inserter/Extracter | N/A |
| **Configuration** | Runtime (CSR) | Build-time (gateware generation) |
| **Latency Sensitivity** | Yes (datapath) | No (initialization) |
| **Synchronization** | Clock-domain specific | CSR clock domain |

---

## Conclusion

The LiteX M2SDR implements a comprehensive hardware-software interface through:

1. **Header System**: Provides frame-based packet metadata management with configurable framing
2. **Capability System**: Enables automatic feature discovery and configuration reporting

These systems work together to allow software drivers to:
- Discover available hardware features at initialization
- Query feature configurations (PCIe generation, Ethernet speed, etc.)
- Manage real-time packet headers and timestamps in data streams
- Configure frame boundaries and metadata handling

The architecture prioritizes simplicity (static capabilities) and reliability (frame-based headers with CSR status readback) over maximum flexibility.
