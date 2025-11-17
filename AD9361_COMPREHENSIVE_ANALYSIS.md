# AD9361 RF Transceiver Integration Architecture - Comprehensive Analysis
## LiteX-M2SDR Gateware Implementation

**Date:** November 17, 2025
**Path:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/`
**License:** BSD-2-Clause

---

## 1. AD9361 RF TRANSCEIVER INTEGRATION ARCHITECTURE

### 1.1 System Overview

The AD9361 RFIC integration in LiteX-M2SDR implements a **Dual Port Full Duplex LVDS** interface with simultaneous RX and TX operations. The architecture is designed for Xilinx 7-series FPGAs with the following key characteristics:

- **2R2T (8-way interleaving)** and **1R1T (4-way interleaving)** modes
- **DDR (2:1 serialization/deserialization)** on all data paths
- **Clock domain isolation** via CDC (Clock Domain Crossing) modules
- **Full-duplex simultaneous RX/TX** operations
- **On-chip PRBS testing** and **AGC monitoring**
- **4-wire SPI control** with configurable clock dividers
- **12-bit or 8-bit** sample formats

### 1.2 System Clock Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    AD9361 RFIC Integration                  │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  System Clock Domain (sys_clk)          RFIC Clock Domain   │
│  └─ DMA Interface 64-bit @ sys_clk      └─ PHY & Data Path  │
│     └─ TX/RX Buffers (stream.Buffer)       @ rfic_clk       │
│        └─ TX/RX CDC (Clock Domain Cross)                    │
│                                                              │
│  rfic_clk ◄── Recovered from AD9361 RX_CLK (DATA_CLK)       │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**Clock Sources:**
- `sys_clk`: System clock (FPGA main clock, e.g., 200 MHz)
- `rfic_clk`: Recovered from AD9361 RX_CLK (DATA_CLK) via IBUFDS + BUFG
- Both RX and TX use the same `rfic_clk`
- Clock recovery from RX_CLK eliminates need for external oscillator

---

## 2. CORE MODULE RESPONSIBILITIES (core.py)

### 2.1 AD9361RFIC Class - Main Controller

**File Location:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/core.py`

**Responsibility:** Top-level orchestration of all AD9361 components

### 2.2 Control and Status Registers

```
┌─────────────────────────────────────────────────────────────┐
│               Control/Status Register Map                    │
├─────────────────────────────────────────────────────────────┤
│ Register      │ Fields           │ Purpose                  │
├───────────────┼──────────────────┼──────────────────────────┤
│ _config       │ rst_n      (1)   │ Reset AD9361 (0=RST)     │
│               │ enable     (1)   │ Enable AD9361            │
│               │ txnrx      (1)   │ TX/RX mode select        │
│               │ en_agc     (1)   │ AGC enable control       │
├───────────────┼──────────────────┼──────────────────────────┤
│ _ctrl         │ ctrl       (4)   │ General control pins     │
├───────────────┼──────────────────┼──────────────────────────┤
│ _stat         │ stat       (8)   │ Status inputs from AD9361│
├───────────────┼──────────────────┼──────────────────────────┤
│ _bitmode      │ mode       (1)   │ 0=12-bit, 1=8-bit        │
├───────────────┼──────────────────┼──────────────────────────┤
│ prbs_tx       │ enable     (1)   │ PRBS TX generator enable │
├───────────────┼──────────────────┼──────────────────────────┤
│ prbs_rx       │ synced     (1)   │ PRBS RX synchronization  │
└─────────────────────────────────────────────────────────────┘
```

### 2.3 Core Component Instantiation

```python
Components instantiated in AD9361RFIC.__init__():

1. Clock Domain
   └─ self.cd_rfic = ClockDomain("rfic")
      └─ Driven by AD9361 RX_CLK

2. SPI Master
   └─ self.spi = AD9361SPIMaster(data_width=24, clk_divider=8)
      └─ 24-bit register access to AD9361 configuration

3. PHY (Physical Layer)
   └─ self.phy = AD9361PHY()
      └─ Handles RX/TX LVDS data serialization/deserialization

4. GPIO Packer/Unpacker
   ├─ self.gpio_tx_unpacker = GPIOTXUnpacker()
   │  └─ Extracts IA, QA, IB, QB from 64-bit DMA stream
   └─ self.gpio_rx_packer = GPIORXPacker()
      └─ Packs IA, QA, IB, QB into 64-bit DMA stream

5. Clock Domain Crossing (CDC)
   ├─ self.tx_cdc = stream.ClockDomainCrossing(sys→rfic)
   └─ self.rx_cdc = stream.ClockDomainCrossing(rfic→sys)

6. Stream Buffers
   ├─ self.tx_buffer = stream.Buffer()
   └─ self.rx_buffer = stream.Buffer()
      └─ Break critical timing paths

7. Bit Mode Converters
   ├─ self.tx_bitmode = AD9361TXBitMode()
   │  └─ Convert 64-bit→32-bit in 8-bit mode
   └─ self.rx_bitmode = AD9361RXBitMode()
      └─ Convert 32-bit→64-bit in 8-bit mode
```

### 2.4 Optional Features

**add_prbs():** Adds PRBS test pattern generation/checking
- PRBS TX: Generates test patterns to AD9361
- PRBS RX: Verifies received patterns, reports sync status

**add_agc():** Adds AGC saturation monitoring
- Monitors 4 I/Q channels (RX1_A, RX1_B, RX2_A, RX2_B)
- Counts samples exceeding saturation threshold
- Separate low/high threshold counters per channel

---

## 3. PHY INTERFACE IMPLEMENTATION (phy.py)

### 3.1 AD9361PHY Class Overview

**File Location:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/phy.py`

**Responsibility:** Physical layer interface managing RX/TX LVDS signaling

**Supported Modes:**
- **1R1T (Single TX/RX):** 4-way interleaving (I_MSB, Q_MSB, I_LSB, Q_LSB per RX clock)
- **2R2T (Dual TX/RX):** 8-way interleaving (I1_MSB, Q1_MSB, I1_LSB, Q1_LSB, I2_MSB, Q2_MSB, I2_LSB, Q2_LSB)

### 3.2 RX Data Path Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                   RX Data Path (LVDS)                        │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  AD9361 RX_CLK_P/N ──┐                                      │
│  AD9361 RX_CLK_N  ──┤ IBUFDS ──► rx_clk_ibufds             │
│                     │                                       │
│                     └─────────┐                            │
│                               ├─► BUFG ──► ClockSignal     │
│                               │             ("rfic")        │
│                               └─► AsyncResetSync            │
│                                                              │
│  AD9361 RX_FRAME_P/N ──┐                                    │
│  AD9361 RX_FRAME_N  ──┤ IBUFDS ──► rx_frame_ibufds         │
│                        │                                    │
│                        └─► IDDR (DDR) ──► rx_frame          │
│                               (SAME_EDGE_PIPELINED)         │
│                                                              │
│  RX Frame State Machine:                                    │
│  ┌─────────────┐                                            │
│  │ rx_frame    │  ┌─ rx_count synchronized                 │
│  │ (FRAME/LSB) ├──┤  Rising edge resets counter:            │
│  │             │  ├─ Mode 1R1T: rx_count[0] = 1             │
│  └─────────────┘  └─ Mode 2R2T: rx_count[1:0] = 1           │
│                                                              │
│  AD9361 RX_D[5:0] ──┐                                        │
│  (6 LVDS pairs)  ───┤ IBUFDS (×6) ──► rx_data_ibufds[5:0]  │
│                     │                                       │
│                     └─► IDDR (×6) ──► rx_data_half_i/q      │
│                            (DDR, SAME_EDGE_PIPELINED)       │
│                                                              │
│  DDR Data Capture:                                          │
│  rx_data_half_i = Rising edge sample (I component)          │
│  rx_data_half_q = Falling edge sample (Q component)         │
│                                                              │
│  12-bit Sample Assembly (synchronous):                      │
│  ┌────────────────────────────────────┐                    │
│  │ rx_count[1] = 0 (MSBs)              │                    │
│  │ rx_data_ia[6:12] = rx_data_half_i   │                    │
│  │ rx_data_ia[0:6]  ← rx_data_ia[6:12] │                    │
│  │                                     │                    │
│  │ Similar for QA, IB, QB              │                    │
│  └────────────────────────────────────┘                    │
│                                                              │
│  RX Source Interface:                                       │
│  source.valid = (rx_count == 0) ? 1 : 0                     │
│  source.ia/qa/ib/qb = Assembled 12-bit samples             │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**RX Key Points:**
1. RX_CLK (DATA_CLK) from AD9361 directly drives `rfic_clk`
2. RX_FRAME operates in SDR with 50% duty cycle:
   - HIGH = MSB half (channels A or RX1)
   - LOW = LSB half (channels B or RX2)
3. RX_D[5:0] captured in DDR mode
4. Data assembly creates 12-bit I/Q pairs every 4 rfic_clk cycles
5. No phase alignment needed; AD9361 handles clock/data alignment

### 3.3 TX Data Path Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                   TX Data Path (LVDS)                        │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  TX Sample Availability:                                    │
│  sink.ready = (tx_count == 0) ? 1 : 0                       │
│  ┌─────────────────────────────────────┐                    │
│  │ tx_count cycles through 0-3         │                    │
│  │ New data accepted only at tx_count==0│                    │
│  │ Ensures 4-cycle serialization       │                    │
│  └─────────────────────────────────────┘                    │
│                                                              │
│  TX Data Latching (synchronous):                            │
│  ┌─────────────────────────────────────┐                    │
│  │ if (sink.ready):                    │                    │
│  │   if (sink.valid):                  │                    │
│  │     tx_data_ia = sink.ia            │                    │
│  │     tx_data_qa = sink.qa            │                    │
│  │     tx_data_ib = sink.ib            │                    │
│  │     tx_data_qb = sink.qb            │                    │
│  │   else:                             │                    │
│  │     tx_data_ia/qa/ib/qb = 0 (spurs) │                    │
│  └─────────────────────────────────────┘                    │
│                                                              │
│  TX Frame Generation (combinational):                       │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ 1R1T mode (4-way interleaving):                       │  │
│  │   tx_count: 0b00 → tx_frame=1 (IA/QA MSB)            │  │
│  │   tx_count: 0b01 → tx_frame=0 (IA/QA LSB)            │  │
│  │   tx_count: 0b10 → tx_frame=1 (IB/QB MSB)            │  │
│  │   tx_count: 0b11 → tx_frame=0 (IB/QB LSB)            │  │
│  │                                                       │  │
│  │ 2R2T mode (8-way interleaving):                       │  │
│  │   tx_count: 0b00 → tx_frame=1 (I1/Q1 MSB)            │  │
│  │   tx_count: 0b01 → tx_frame=1 (I1/Q1 LSB)            │  │
│  │   tx_count: 0b10 → tx_frame=0 (I2/Q2 MSB)            │  │
│  │   tx_count: 0b11 → tx_frame=0 (I2/Q2 LSB)            │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                              │
│  TX_CLK Output (FB_CLK):                                    │
│  ODDR generates DDR clock (same freq as rfic_clk)           │
│  D1=1, D2=0 → 50% duty cycle                               │
│  Output via OBUFDS as TX_CLK_P/N                            │
│                                                              │
│  TX_FRAME Output:                                           │
│  ODDR outputs tx_frame (same value for D1, D2)              │
│  Output via OBUFDS as TX_FRAME_P/N                          │
│                                                              │
│  TX Data Output (TX_D[5:0]):                                │
│  ┌───────────────────────────────────────┐                 │
│  │ tx_count[1]=0 (MSBs):                 │                 │
│  │   tx_data_half_i = tx_data_ia[6:12]   │                 │
│  │   tx_data_half_q = tx_data_qa[6:12]   │                 │
│  │                                       │                 │
│  │ tx_count[1]=1 (LSBs):                 │                 │
│  │   tx_data_half_i = tx_data_ib[0:6]    │                 │
│  │   tx_data_half_q = tx_data_qb[0:6]    │                 │
│  └───────────────────────────────────────┘                 │
│                                                              │
│  For each TX_D[i]:                                          │
│  ODDR captures:                                             │
│  - Rising edge:  tx_data_half_i[i]                          │
│  - Falling edge: tx_data_half_q[i]                          │
│  Output via OBUFDS as TX_D[i]_P/N                           │
│                                                              │
│  TX-RX Loopback (optional):                                │
│  if (loopback):                                             │
│    source.valid = sink.valid & sink.ready                  │
│    source.ia/qa/ib/qb = sink.ia/qa/ib/qb                   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**TX Key Points:**
1. TX data latched from `sink` when `tx_count == 0`
2. Invalid TX data (when sink.valid=0) is cleared to 0 to avoid spurs
3. TX_FRAME and TX_D[5:0] output via DDR primitives (ODDR)
4. TX_CLK (feedback clock) generated internally from rfic_clk
5. 4-cycle serialization: MSBs, then LSBs over 2 rfic_clk cycles
6. TX-RX loopback available for testing

### 3.4 PHY Stream Endpoints

```python
sink  = stream.Endpoint(phy_layout())   # TX input
  └─ ia (12 bits) - I channel A
  └─ qa (12 bits) - Q channel A
  └─ ib (12 bits) - I channel B
  └─ qb (12 bits) - Q channel B
  └─ valid, ready (flow control)

source = stream.Endpoint(phy_layout())  # RX output
  └─ ia, qa, ib, qb (same layout)
  └─ valid, ready (flow control)
```

---

## 4. SPI CONTROL INTERFACE (spi.py)

### 4.1 AD9361SPIMaster Class

**File Location:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/spi.py`

**Responsibility:** Register-level access to AD9361 configuration

### 4.2 SPI Protocol Specifications

```
┌─────────────────────────────────────────────┐
│       4-Wire SPI Master Interface            │
├─────────────────────────────────────────────┤
│ Protocol:  CPOL=0, CPHA=1 (Mode 1)          │
│ Data Width: 24 bits (configureable)          │
│ Clock Divider: 8 (configureable)             │
│ Pad Signals:                                 │
│   ├─ clk     : SPI clock output             │
│   ├─ mosi    : Master out, slave in         │
│   ├─ miso    : Master in, slave out         │
│   └─ cs_n    : Chip select (active low)     │
└─────────────────────────────────────────────┘
```

### 4.3 CSR Register Map (SPI Master)

```
┌────────────────┬───────────────┬─────────────────────────────┐
│ CSR Register   │ Fields        │ Description                 │
├────────────────┼───────────────┼─────────────────────────────┤
│ _control       │ start[0]      │ Pulse to start transfer     │
│                │ length[15:8]  │ Transfer length (bits)      │
├────────────────┼───────────────┼─────────────────────────────┤
│ _status        │ done[0]       │ Transfer complete flag      │
├────────────────┼───────────────┼─────────────────────────────┤
│ _mosi          │ data[23:0]    │ Master output data          │
├────────────────┼───────────────┼─────────────────────────────┤
│ _miso          │ data[23:0]    │ Master input data           │
└────────────────┴───────────────┴─────────────────────────────┘
```

### 4.4 SPI FSM (Finite State Machine)

```
┌─────────────────────────────────────────────┐
│           SPI Master FSM                    │
├─────────────────────────────────────────────┤
│                                             │
│   ┌────────────────────┐                    │
│   │                    │                    │
│   v                    │                    │
│ IDLE ───┬─ start=1 ──► WAIT_CLK             │
│  ^      │              │                    │
│  │      └─ done=1      └─ clk_clr ──────┐   │
│  │                                       │   │
│  └──────────────────────────────────────┴─► SHIFT
│                                           │   │
│  Transitions:                            │   │
│  ├─ IDLE → WAIT_CLK:  start=1 pulse     │   │
│  ├─ WAIT_CLK → SHIFT: clk_clr=1         │   │
│  ├─ SHIFT → SHIFT:    cnt < length      │   │
│  ├─ SHIFT → END:      cnt == length     │   │
│  └─ END → IDLE:       clk_set=1         │   │
│                                          │   │
│ END state for final clock cycle         │   │
│ └──────────────────────────────────────┘   │
│                                             │
│ Clock Generation (divider=8):              │
│ clk_count: 0→1→2→...→7→0 (repeats)         │
│ clk_set:  @ count = 3 (divider/2 - 1)     │
│ clk_clr:  @ count = 7 (divider - 1)       │
│                                             │
└─────────────────────────────────────────────┘
```

### 4.5 MOSI/MISO Data Flow

**MOSI (Master Out, Slave In):**
```
Input:  self._mosi.storage (24-bit AD9361 register address + data)
        └─ MSB first format

Shift:  mosi_shift_reg = {1 bit from LSB, rest>>1}
        └─ Shifts out MSB first

Output: pads.mosi = mosi_shift_reg[-1]
        └─ MSB transmitted first on clock rising edge (CPHA=1)
```

**MISO (Master In, Slave Out):**
```
Capture: pads.miso sampled on clock falling edge (CPHA=1)
         └─ miso = pads.miso

Shift:   miso_shift_reg = {captured bit, rest>>1}
         └─ Shifts in MSB first

Output:  self._miso.status = miso_shift_reg
         └─ Full 24-bit response available after transfer
```

### 4.6 Timing Characteristics (CPHA=1)

```
Clock Cycle Timing (with divider=8):
- clk_count: 0  1  2  3  4  5  6  7  (repeats)
- clk_set:   -  -  -  X  -  -  -  -  (set clk=chip_select)
- clk_clr:   -  -  -  -  -  -  -  X  (clear clk, cnt++)
- clk line:  0  0  0  1  1  1  1  0  (50% duty cycle)

CPHA=1 timing:
- MOSI setup: Changes on clk rising edge
- MISO read:  Sampled on clk falling edge
- Bit shifted every clk_clr (every 8 sys_clk cycles)
```

---

## 5. AGC IMPLEMENTATION (agc.py)

### 5.1 AGCSaturationCount Class

**File Location:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/agc.py`

**Responsibility:** Monitor received signal saturation for AGC control

### 5.2 AGC Saturation Counter Architecture

```
┌─────────────────────────────────────────────────────────┐
│          AGC Saturation Counter Block                   │
├─────────────────────────────────────────────────────────┤
│                                                         │
│ Input: I/Q Sample Pair (16 bits each)                  │
│        ├─ I sample (12 bits actual, signed)             │
│        └─ Q sample (12 bits actual, signed)             │
│                                                         │
│ Processing Path:                                        │
│ ┌────────────────────────────────────────────────┐     │
│ │ Step 1: Extract sign & magnitude               │     │
│ │ sign_i = I[15]  (MSB = sign bit)               │     │
│ │ sign_q = Q[15]  (MSB = sign bit)               │     │
│ │ mag_i = ABS(I) [14:0]                          │     │
│ │ mag_q = ABS(Q) [14:0]                          │     │
│ │                                                │     │
│ │ Step 2: Compare to threshold                   │     │
│ │ sat_i = (mag_i >= threshold) ? 1 : 0          │     │
│ │ sat_q = (mag_q >= threshold) ? 1 : 0          │     │
│ │                                                │     │
│ │ Step 3: Increment counter if saturated        │     │
│ │ if (ce & (sat_i | sat_q)):                     │     │
│ │   count <= count + inc                         │     │
│ │                                                │     │
│ │ Step 4: Counter wrapping protection           │     │
│ │ if (count == (2^32 - 1)):  stop counting       │     │
│ └────────────────────────────────────────────────┘     │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 5.3 CSR Control Interface

```
┌──────────────────────────────────────────────────────────┐
│     AGC Saturation Counter Control Registers             │
├──────────────────────────────────────────────────────────┤
│ CSR Control:                                             │
│  ├─ enable[0]:      Enable/disable saturation counting  │
│  ├─ clear[1]:       Pulse to clear counter (auto-reset) │
│  └─ threshold[31:16]: Saturation threshold (ABS value)  │
│                                                          │
│ CSR Status:                                              │
│  └─ count[31:0]:    Saturation count (in samples)       │
└──────────────────────────────────────────────────────────┘
```

### 5.4 Functional Behavior

**Enable Logic:**
- When `enable=0` or `clear=1`: Count is reset to 0
- When `enable=1`: Counter monitors saturation

**Saturation Detection:**
```python
# Two's complement handling:
if sign_bit:
    magnitude = ~value + 1  # Two's complement negation
else:
    magnitude = value       # Already positive

# Saturation check:
if (magnitude >= threshold):
    saturated = True
```

**Counter Increment:**
- Increments on each saturated sample
- Only when `ce` (clock enable) is asserted
- Protection against overflow at maximum count

### 5.5 AGC Integration in core.py

```python
# From core.py add_agc() method:

self.agc_count_rx1_low  = AGCSaturationCount(
    ce  = rx_cdc.source.valid & rx_cdc.source.ready,
    iqs = [rx_cdc.source.data[0*16:1*16],   # I_RX1
           rx_cdc.source.data[1*16:2*16]]   # Q_RX1
)
# Monitors RX1 channel in sys_clk domain (after CDC)

self.agc_count_rx1_high = AGCSaturationCount(
    ce  = rx_cdc.source.valid & rx_cdc.source.ready,
    iqs = [rx_cdc.source.data[0*16:1*16],
           rx_cdc.source.data[1*16:2*16]]
)
# Duplicate counter with different threshold (low/high gain)

self.agc_count_rx2_low  = AGCSaturationCount(
    ce  = rx_cdc.source.valid & rx_cdc.source.ready,
    iqs = [rx_cdc.source.data[2*16:3*16],   # I_RX2
           rx_cdc.source.data[3*16:4*16]]   # Q_RX2
)
# Monitors RX2 channel

self.agc_count_rx2_high = AGCSaturationCount(
    ce  = rx_cdc.source.valid & rx_cdc.source.ready,
    iqs = [rx_cdc.source.data[2*16:3*16],
           rx_cdc.source.data[3*16:4*16]]
)
# Duplicate counter with different threshold
```

**Four-Counter Strategy:**
- **rx1_low, rx1_high**: Dual thresholds for RX1 (Channels A)
- **rx2_low, rx2_high**: Dual thresholds for RX2 (Channels B)
- Allows software to implement multi-threshold AGC logic
- Can detect low and high signal levels simultaneously

---

## 6. PRBS TESTING (prbs.py)

### 6.1 PRBS Architecture Overview

**File Location:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/prbs.py`

**Responsibility:** Generate and verify PRBS test patterns for link integrity

### 6.2 AD9361PRBSGenerator Class

```
┌─────────────────────────────────────────────────────────┐
│         PRBS Generator (Pseudo-Random)                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│ Type: Linear Feedback Shift Register (LFSR)            │
│ Width: 16 bits                                          │
│ Polynomial: PRBS-15 (Modified)                          │
│                                                         │
│ Feedback Taps (XOR gates):                             │
│   Positions: 1, 2, 4, 5, 6, 7, 8, 9, 10, 11, 12,      │
│              13, 14, 15                                 │
│                                                         │
│ Initial Seed: 0x0A54 (0000101001010100)                │
│                                                         │
│ Recurrence Relation:                                   │
│   feedback = data[1]  ^ data[2]  ^ data[4]  ^ data[5]  │
│              ^ data[6] ^ data[7]  ^ data[8]  ^ data[9]  │
│              ^ data[10]^ data[11] ^ data[12] ^ data[13] │
│              ^ data[14]^ data[15]                       │
│                                                         │
│   next_data = {feedback, data[15:1]}  (shift right)    │
│                                                         │
│ Period: 2^16 - 1 = 65535 unique states                 │
│                                                         │
│ Control Signals:                                        │
│   ce (Clock Enable): When asserted, generate next bit   │
│   (typically tied to PHY.sink.ready for TX PRBS)        │
│                                                         │
│ Output:                                                 │
│   o (16 bits): Current PRBS state = pattern output     │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**LFSR Operation:**
```python
# On each clock when ce=1:
data = {feedback, data[15:1]}  # Shift & feedback
output = data                   # Output entire 16-bit state
```

### 6.3 AD9361PRBSChecker Class

```
┌──────────────────────────────────────────────────────────┐
│          PRBS Checker (Synchronization Logic)            │
├──────────────────────────────────────────────────────────┤
│                                                          │
│ Structure:                                               │
│   ├─ Reference PRBS Generator (same seed)               │
│   ├─ Error Detection (compare expected vs actual)       │
│   └─ Synchronization Timer (1024-cycle lock)            │
│                                                          │
│ Error Detection Logic:                                  │
│   error = (input[11:0] != prbs.output[11:0])           │
│            when (ce=1)                                  │
│                                                          │
│ Synchronization:                                        │
│   When error occurs:                                    │
│     ├─ Reset reference PRBS generator                   │
│     ├─ Clear sync timer                                 │
│     └─ Restart lock acquisition                         │
│                                                          │
│   When error-free for 1024 consecutive samples:         │
│     └─ synced = 1 (acquired lock)                       │
│                                                          │
│ Lock Time:                                              │
│   Time to lock = 1024 / (RFIC clock frequency)          │
│   Example: 153.6 MHz clock → ~6.7 µs lock time         │
│                                                          │
│ Inputs:                                                  │
│   i[11:0]:  Received data (12-bit I or Q sample)       │
│   ce:       Clock enable (typically PHY.source.valid)   │
│                                                          │
│ Outputs:                                                 │
│   synced:   Lock status (1=synchronized)                │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### 6.4 PRBS Integration in core.py

```python
# From core.py add_prbs() method:

# TX PRBS Generation:
prbs_generator = AD9361PRBSGenerator()
prbs_generator = ResetInserter()(prbs_generator)
prbs_generator = ClockDomainsRenamer("rfic")(prbs_generator)

# When enabled, drives TX path:
if (prbs_tx.fields.enable):
    phy.sink.valid = 1                  # Always valid
    phy.sink.ia = prbs_generator.o      # Load PRBS into IA
    phy.sink.ib = prbs_generator.o      # Load PRBS into IB
    # QA and QB default to 0 (can be modified)

prbs_generator.ce = phy.sink.ready      # Advance pattern when TX ready

# RX PRBS Checking (dual channel):
for data in [phy.source.ia, phy.source.ib]:
    prbs_checker = AD9361PRBSChecker()
    prbs_checker = ClockDomainsRenamer("rfic")(prbs_checker)
    
    prbs_checker.i = data               # Input data
    prbs_checker.ce = phy.source.valid  # Advance on valid RX
    
    # Logical AND of all checker sync statuses:
    if (~prbs_checker.synced):
        prbs_rx.fields.synced = 0       # Loss of sync on any channel
```

### 6.5 PRBS Testing Workflow

```
┌─────────────────────────────────────────────────────────┐
│        PRBS Testing Sequence                             │
├─────────────────────────────────────────────────────────┤
│                                                         │
│ 1. Software Configuration:                             │
│    ├─ Set AD9361 to loopback mode (PHY loopback CSR)  │
│    ├─ Enable PRBS_TX (prbs_tx.enable = 1)             │
│    └─ Monitor PRBS_RX.synced                          │
│                                                         │
│ 2. Generator Phase (TX):                               │
│    Time: 0                                             │
│    ├─ Generator initialized with seed 0x0A54          │
│    ├─ Pattern advances with PHY.sink.ready            │
│    └─ IA driven with pattern, QA/IB/QB = 0            │
│                                                         │
│ 3. TX → RX Path (Loopback):                            │
│    Time: 0 to ~7 µs (loopback delay)                  │
│    ├─ TX data looped back to RX in PHY                │
│    └─ RX samples arrive at RX_PRBS checkers           │
│                                                         │
│ 4. Checker Phase (RX):                                 │
│    Time: ~7 µs                                        │
│    ├─ Checker RX1 (from phy.source.ia) acquires       │
│    ├─ Checker RX2 (from phy.source.ib) acquires       │
│    └─ synced pulse = 1 when both locked               │
│                                                         │
│ 5. Link Status:                                        │
│    - synced = 1: Data path OK                         │
│    - synced = 0: Data errors detected                 │
│    - Toggle indicates ongoing errors                  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 7. BIT MODE HANDLING (bitmode.py)

### 7.1 Sample Format Overview

**File Location:** `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/bitmode.py`

```
┌────────────────────────────────────────────────────┐
│         Sample Format Modes                        │
├────────────────────────────────────────────────────┤
│                                                    │
│ 16-bit Mode (12-bit mode):                         │
│   ADC/DAC: 12-bit samples (actual resolution)      │
│   Format: 16-bit zero-padded or sign-extended     │
│   DMA Layout: 64-bit data = 4 × 16-bit samples    │
│   Bandwidth: 4 samples/cycle                       │
│   Use Case: Full resolution, normal operation      │
│                                                    │
│ 8-bit Mode:                                        │
│   ADC/DAC: 8-bit samples (reduced resolution)      │
│   Format: 8-bit per sample                         │
│   DMA Layout: 64-bit data = 8 × 8-bit samples     │
│   Bandwidth: 8 samples/cycle (2× improvement)      │
│   Use Case: Lower SNR, increased throughput        │
│                                                    │
└────────────────────────────────────────────────────┘
```

### 7.2 AD9361TXBitMode Class

**Responsibility:** Convert TX stream format based on selected mode

```
Input:  TX stream @ 64-bit (sys_clk domain, from DMA)
Output: TX stream @ 64-bit (sys_clk domain, to PHY CDC)
        Mode-dependent format conversion

Architecture:
┌──────────────────────────────────────────────────────┐
│            TX Bit Mode Converter                     │
├──────────────────────────────────────────────────────┤
│                                                      │
│ mode = 0 (12-bit/16-bit mode):                      │
│   ┌─────────────────────────────────┐               │
│   │ Direct Pass-Through             │               │
│   │ sink.data[63:0] → source.data[63:0]│             │
│   │ (No conversion, minimal latency) │               │
│   └─────────────────────────────────┘               │
│                                                      │
│ mode = 1 (8-bit mode):                              │
│   ┌────────────────────────────────────┐            │
│   │ 64→32-bit Converter                │            │
│   │ Input:  sink.data[63:0]             │            │
│   │         = 8 × 8-bit samples        │            │
│   │                                     │            │
│   │ Processing:                         │            │
│   │ Extract 8-bit samples and sign-    │            │
│   │ extend to 12 bits, then zero-pad   │            │
│   │ to 16 bits:                         │            │
│   │                                     │            │
│   │ source.data[0*16+4:1*16] =          │            │
│   │   SignExtend(sink.data[0*8:1*8])   │            │
│   │ source.data[1*16+4:2*16] =          │            │
│   │   SignExtend(sink.data[1*8:2*8])   │            │
│   │ source.data[2*16+4:3*16] =          │            │
│   │   SignExtend(sink.data[2*8:3*8])   │            │
│   │ source.data[3*16+4:4*16] =          │            │
│   │   SignExtend(sink.data[3*8:4*8])   │            │
│   │                                     │            │
│   │ Output: source.data[63:0]          │            │
│   │         = 4 × 16-bit samples (MSB) │            │
│   │           with 4-bit pad @ LSB     │            │
│   └────────────────────────────────────┘            │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### 7.3 AD9361RXBitMode Class

**Responsibility:** Convert RX stream format based on selected mode

```
Input:  RX stream @ 64-bit (from PHY CDC, rfic→sys domain)
Output: RX stream @ 64-bit (to DMA, sys domain)
        Mode-dependent format conversion

Architecture:
┌──────────────────────────────────────────────────────┐
│            RX Bit Mode Converter                     │
├──────────────────────────────────────────────────────┤
│                                                      │
│ mode = 0 (12-bit/16-bit mode):                      │
│   ┌─────────────────────────────────┐               │
│   │ Direct Pass-Through             │               │
│   │ sink.data[63:0] → source.data[63:0]│             │
│   │ (No conversion, minimal latency) │               │
│   └─────────────────────────────────┘               │
│                                                      │
│ mode = 1 (8-bit mode):                              │
│   ┌────────────────────────────────────┐            │
│   │ 32→64-bit Converter                │            │
│   │ Input:  sink.data[63:0]             │            │
│   │         = 4 × 16-bit samples       │            │
│   │                                     │            │
│   │ Processing:                         │            │
│   │ Extract 12-bit samples from bits   │            │
│   │ [15:4] of each 16-bit word and     │            │
│   │ expand to 8-bit output format:     │            │
│   │                                     │            │
│   │ conv.sink.data[0*8:1*8] =           │            │
│   │   sink.data[0*16+4:1*16]            │            │
│   │ conv.sink.data[1*8:2*8] =           │            │
│   │   sink.data[1*16+4:2*16]            │            │
│   │ conv.sink.data[2*8:3*8] =           │            │
│   │   sink.data[2*16+4:3*16]            │            │
│   │ conv.sink.data[3*8:4*8] =           │            │
│   │   sink.data[3*16+4:4*16]            │            │
│   │                                     │            │
│   │ Output: source.data[63:0]           │            │
│   │         = 8 × 8-bit samples        │            │
│   │           (expanded from 4 16-bit)  │            │
│   └────────────────────────────────────┘            │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### 7.4 Sign Extension Helper

```python
def _sign_extend(data, nbits=16):
    """
    Sign-extend data to nbits width.
    
    Example:
    data = 0x0F (8 bits: 00001111) → sign bit = 0
    nbits = 16
    result = 0x000F (16 bits: 0000000000001111)
    
    data = 0x8C (8 bits: 10001100) → sign bit = 1
    nbits = 16
    result = 0xFF8C (16 bits: 1111111110001100)
    
    Implementation:
    return Cat(data, Replicate(data[-1], nbits - len(data)))
    └─ Concatenates original data with replicated sign bit
    """
```

### 7.5 Data Width Conversion Flow

**TX Path (8-bit mode):**
```
DMA Stream (sys_clk):     64-bit = 8 × 8-bit samples
         ↓
TX BitMode Converter:     64→32-bit Stream Converter
  ├─ Consumes 8 × 8-bit samples
  ├─ Sign-extends to 12-bit
  ├─ Zero-pads to 16-bit (offset +4)
  └─ Produces 4 × 16-bit samples
         ↓
TX CDC (sys→rfic):        64-bit stream (4 samples)
         ↓
GPIO TX Unpacker:        Extract IA, QA, IB, QB
         ↓
PHY TX Sink:             12-bit I/Q samples
```

**RX Path (8-bit mode):**
```
PHY RX Source:           12-bit I/Q samples
         ↓
GPIO RX Packer:         Pack IA, QA, IB, QB → 64-bit
         ↓
RX CDC (rfic→sys):      64-bit stream (4 × 16-bit)
         ↓
RX BitMode Converter:    32→64-bit Stream Converter
  ├─ Extracts bits [15:4] (12-bit samples)
  ├─ Maps to 8 × 8-bit output
  └─ Produces 8 × 8-bit samples
         ↓
DMA Stream (sys_clk):    64-bit = 8 × 8-bit samples
```

---

## 8. DATA FLOW AND TIMING

### 8.1 Complete TX Data Path

```
┌─────────────────────────────────────────────────────────────┐
│                    TX Data Flow Architecture               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ [1] DMA Source (sys_clk domain)                            │
│     self.sink = stream.Endpoint(dma_layout(64))            │
│     ├─ Valid: Data ready from DMA                          │
│     ├─ Ready: Backpressure to DMA                          │
│     └─ Data[63:0]: 64-bit payload                          │
│                                                             │
│ [2] TX Buffer (sys_clk domain)                             │
│     tx_buffer = stream.Buffer(dma_layout(64))              │
│     ├─ Breaks timing paths                                 │
│     ├─ Adds 1 cycle latency                                │
│     └─ Improves clock margin                               │
│                                                             │
│ [3] TX BitMode (sys_clk domain)                            │
│     tx_bitmode = AD9361TXBitMode()                         │
│     ├─ Mode 0 (12-bit): Pass-through                       │
│     ├─ Mode 1 (8-bit):  64→32-bit conversion               │
│     └─ Output: 64-bit (4 × 16-bit or 8 × 8-bit)           │
│                                                             │
│ [4] TX CDC (sys_clk → rfic_clk)                            │
│     tx_cdc = stream.ClockDomainCrossing()                  │
│     ├─ Dual-flop synchronizers for reset                   │
│     ├─ Valid/Ready handshake                               │
│     ├─ Metastability protection                            │
│     └─ Output: 64-bit @ rfic_clk                           │
│                                                             │
│ [5] GPIO TX Unpacker (rfic_clk domain)                     │
│     gpio_tx_unpacker = GPIOTXUnpacker()                    │
│     ├─ Input: 64-bit stream                                │
│     ├─ Extract: IA[15:0], QA[15:0], IB[15:0], QB[15:0]    │
│     └─ Output: phy_layout (12-bit I/Q pairs)               │
│                                                             │
│ [6] PHY TX Sink (rfic_clk domain)                          │
│     phy.sink = stream.Endpoint(phy_layout())               │
│     ├─ ia[11:0]: I channel A                               │
│     ├─ qa[11:0]: Q channel A                               │
│     ├─ ib[11:0]: I channel B                               │
│     ├─ qb[11:0]: Q channel B                               │
│     ├─ valid: TX data valid                                │
│     └─ ready: TX path ready (every 4 cycles)               │
│                                                             │
│ [7] PHY TX Output Stage (rfic_clk domain, DDR)             │
│     ├─ TX_CLK (FB_CLK): ODDR 50% duty cycle               │
│     ├─ TX_FRAME: SDR, mode-dependent pattern               │
│     │   1R1T: [1,0,1,0] repeating                          │
│     │   2R2T: [1,1,0,0] repeating                          │
│     └─ TX_D[5:0]: DDR serialization (MSB→LSB)              │
│         ├─ Cycle 0: IA[11:6] (MSB I)                       │
│         ├─ Cycle 1: IA[5:0] (LSB I)                        │
│         ├─ Cycle 2: IB[11:6] (MSB I)                       │
│         └─ Cycle 3: IB[5:0] (LSB I)                        │
│                                                             │
│ [8] AD9361 RF Frontend (AD9361 clk domain)                 │
│     ├─ RX_CLK: Provides rfic_clk                           │
│     ├─ TX_CLK: Feedback clock (loopback)                   │
│     └─ TX_D[5:0]: Serial I/Q data input                    │
│                                                             │
│ Timing Budget (sys_clk = 200 MHz, rfic_clk ≈ 153.6 MHz):  │
│ ├─ TX Buffer:      1 cycle (5 ns)                          │
│ ├─ TX BitMode:     1 cycle (5 ns)                          │
│ ├─ TX CDC:         3 cycles + async delay (15 ns + 3 ns)  │
│ ├─ GPIO Unpacker:  0 cycles (combinational)                │
│ ├─ PHY Sink:       0 cycles (combinational)                │
│ └─ PHY TX Logic:   0 cycles (combinational)                │
│                                                             │
│ Total Latency: ~6-7 cycles @ sys_clk + CDC settling       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 Complete RX Data Path

```
┌─────────────────────────────────────────────────────────────┐
│                    RX Data Flow Architecture               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ [1] AD9361 RF Frontend (AD9361 clk domain)                │
│     ├─ RX_CLK: Serial clock (recovered & used for rfic_clk)│
│     ├─ RX_FRAME: SDR framing (MSB/LSB)                     │
│     ├─ RX_D[5:0]: Serial I/Q data                          │
│     └─ Source: phy_layout (12-bit I/Q pairs)               │
│                                                             │
│ [2] PHY RX Input Stage (rfic_clk domain, DDR)              │
│     ├─ RX_CLK: IBUFDS + BUFG → ClockSignal("rfic")        │
│     ├─ RX_FRAME: IBUFDS + IDDR → DDR deserialize          │
│     │   HIGH = MSB/Channel A                               │
│     │   LOW = LSB/Channel B                                │
│     ├─ RX_D[5:0]: IBUFDS + IDDR (×6) → 6-bit I, 6-bit Q   │
│     │   Rising edge: I sample (6 bits)                     │
│     │   Falling edge: Q sample (6 bits)                    │
│     └─ 12-bit assembly (MSB[11:6] + LSB[5:0])             │
│                                                             │
│ [3] PHY RX Source (rfic_clk domain)                        │
│     phy.source = stream.Endpoint(phy_layout())             │
│     ├─ ia[11:0]: I channel A (assembled)                   │
│     ├─ qa[11:0]: Q channel A (assembled)                   │
│     ├─ ib[11:0]: I channel B (assembled)                   │
│     ├─ qb[11:0]: Q channel B (assembled)                   │
│     ├─ valid: 1 every 4 rfic_clk cycles (when rx_count=0)  │
│     └─ ready: Backpressure from CDC                        │
│                                                             │
│ [4] GPIO RX Packer (rfic_clk domain)                       │
│     gpio_rx_packer = GPIORXPacker()                        │
│     ├─ Input: phy_layout (12-bit I/Q pairs)                │
│     ├─ Sign-extend: 12-bit → 16-bit (MSB replication)      │
│     ├─ Pack into: 64-bit data[63:0]                        │
│     │   data[15:0] = ext(ia)                               │
│     │   data[31:16] = ext(qa)                              │
│     │   data[47:32] = ext(ib)                              │
│     │   data[63:48] = ext(qb)                              │
│     └─ Output: 64-bit stream @ rfic_clk                    │
│                                                             │
│ [5] RX CDC (rfic_clk → sys_clk)                            │
│     rx_cdc = stream.ClockDomainCrossing()                  │
│     ├─ Dual-flop synchronizers                             │
│     ├─ Valid/Ready handshake                               │
│     ├─ Metastability protection                            │
│     └─ Output: 64-bit @ sys_clk                            │
│                                                             │
│ [6] RX BitMode (sys_clk domain)                            │
│     rx_bitmode = AD9361RXBitMode()                         │
│     ├─ Mode 0 (12-bit): Pass-through                       │
│     ├─ Mode 1 (8-bit):  32→64-bit expansion                │
│     │   Extract bits [15:4] (12-bit samples)               │
│     │   Map to 8 × 8-bit output                            │
│     └─ Output: 64-bit @ sys_clk                            │
│                                                             │
│ [7] RX Buffer (sys_clk domain)                             │
│     rx_buffer = stream.Buffer()                            │
│     ├─ Breaks timing paths                                 │
│     ├─ Adds 1 cycle latency                                │
│     └─ Improves clock margin                               │
│                                                             │
│ [8] DMA Sink (sys_clk domain)                              │
│     self.source = stream.Endpoint(dma_layout(64))          │
│     ├─ Valid: Data ready to DMA                            │
│     ├─ Ready: Backpressure from DMA                        │
│     └─ Data[63:0]: 64-bit payload to system memory         │
│                                                             │
│ Timing Budget (sys_clk = 200 MHz, rfic_clk ≈ 153.6 MHz):  │
│ ├─ PHY RX assembly:    4 rfic_clk cycles (26 ns)           │
│ ├─ GPIO Packer:        0 cycles (combinational)            │
│ ├─ RX CDC:             3 cycles + async delay (15 ns + 3 ns)│
│ ├─ RX BitMode:         1 cycle (5 ns)                      │
│ ├─ RX Buffer:          1 cycle (5 ns)                      │
│ └─ DMA output:         Available for system use            │
│                                                             │
│ Total Latency: ~4 rfic_clk cycles + CDC settling           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 8.3 Clock Domain Synchronization

```
┌──────────────────────────────────────────────────────────────┐
│        CDC (Clock Domain Crossing) Mechanism                 │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ TX CDC (sys_clk → rfic_clk):                                │
│                                                              │
│   SYS Clock Domain          RFIC Clock Domain               │
│   ┌──────────────────────┐  ┌──────────────────────┐        │
│   │ Streaming Interface  │  │ Synchronized Output  │        │
│   │  sink.data[63:0]     │  │  source.data[63:0]   │        │
│   │  sink.valid ────┬──────────┬────► FF1 ─────► FF2       │
│   │  sink.ready ◄───┤  CDC     │                 (3 flops)  │
│   │            │  │ Logic      │                            │
│   │            │  │ (dual      │                            │
│   │            └──┴──────────────────────────────────       │
│   │               flops)                                     │
│   └──────────────────────────────────────────────────────┘  │
│                                                              │
│ Cross-domain data protected by dual-flop synchronizers      │
│ - Flop 1: Captures sys_clk domain valid signal              │
│ - Flop 2: Synchronizes to rfic_clk domain                   │
│ - Metastability window: 1 rfic_clk period                   │
│ - Settling time: 2 rfic_clk cycles                          │
│                                                              │
│ RX CDC (rfic_clk → sys_clk):                                │
│                                                              │
│   RFIC Clock Domain         SYS Clock Domain                │
│   ┌──────────────────────┐  ┌──────────────────────┐        │
│   │ Streaming Interface  │  │ Synchronized Output  │        │
│   │  source.data[63:0]   │  │  sink.data[63:0]     │        │
│   │  source.valid ────┬──────────┬────► FF1 ─────► FF2     │
│   │  source.ready ◄───┤  CDC     │                 (3 flops)│
│   │            │  │ Logic      │                            │
│   │            │  │ (dual      │                            │
│   │            └──┴──────────────────────────────────       │
│   │               flops)                                     │
│   └──────────────────────────────────────────────────────┘  │
│                                                              │
│ Reset Synchronization:                                      │
│   - AsyncResetSynchronizer on rfic clock domain             │
│   - Ensures clean asynchronous reset→synchronous reset      │
│   - Prevents metastability on reset assertion               │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 8.4 Timing Characteristics

```
┌─────────────────────────────────────────────────────────────┐
│        System Timing Parameters                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ Clock Frequencies:                                          │
│  sys_clk:   ~200 MHz (adjustable, system clock)             │
│  rfic_clk:  ~153.6 MHz (recovered from AD9361 RX_CLK)       │
│             (40 MHz reference × 3.84 divider)               │
│                                                             │
│ Key Timing Intervals:                                       │
│  sys_clk period:      5 ns                                  │
│  rfic_clk period:     6.5 ns (1/153.6 MHz)                  │
│                                                             │
│ TX Path Total Latency:                                      │
│  Buffer latency:      1 cycle @ 5 ns = 5 ns               │
│  BitMode latency:     1 cycle @ 5 ns = 5 ns               │
│  CDC latency:         3 cycles @ 5 ns = 15 ns + 3 ns CDC  │
│  GPIO Unpacker:       0 cycles (combinational)              │
│  Total:               ~25-28 ns                             │
│                                                             │
│ RX Path Total Latency:                                      │
│  PHY assembly:        4 cycles @ 6.5 ns = 26 ns            │
│  GPIO Packer:         0 cycles (combinational)              │
│  CDC latency:         3 cycles @ 5 ns = 15 ns + 3 ns CDC  │
│  BitMode latency:     1 cycle @ 5 ns = 5 ns               │
│  Buffer latency:      1 cycle @ 5 ns = 5 ns               │
│  Total:               ~54-57 ns                             │
│                                                             │
│ PHY RX Sampling:                                            │
│  Frame period (SDR):  2 rfic_clk cycles = 13 ns            │
│  Sample assembly:     4 rfic_clk cycles = 26 ns            │
│  Valid pulse:        Asserted every 4 cycles               │
│                                                             │
│ PHY TX Scheduling:                                          │
│  Sample rate:        1 sample/4 rfic_clk cycles            │
│  sink.ready:         Asserted when tx_count == 0           │
│  Data latching:      Combinational (setup=0 ns)            │
│  Output serialization: 4 rfic_clk cycles per sample        │
│                                                             │
│ SPI Timing (with divider=8):                                │
│  Bit rate:           sys_clk / (2 × 8) = 12.5 MHz         │
│  Byte time:          24 bits × 8 cycles = 960 ns           │
│  Register R/W:       <2 µs total                            │
│                                                             │
│ PRBS Sync Time:                                             │
│  Lock window:        1024 rfic_clk cycles                   │
│  At 153.6 MHz:       ~6.7 µs                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 8.5 Data Format Examples

**12-bit Mode RX/TX:**
```
DMA Format (64-bit):
┌────────────────────────────────┬────────────────────────────────┐
│ Bits [31:16]  (16-bit sample)  │ Bits [15:0]   (16-bit sample)  │
├──────────┬──────────┬──────────┼──────────┬──────────┬──────────┤
│ Sign[15] │ Zeros[14:12]│Sample[11:0]│Sign[15] │ Zeros[14:12]│Sample[11:0]│
├──────────┼──────────────┼──────────┼──────────┼──────────────┼──────────┤
│ (repeat for remaining 32 bits: Data[63:32])                    │
└─────────────────────────────────────────────────────────────────┘

Example: 12-bit value 0xABC (signed positive)
→ Packed as 0x0ABC (16-bit with zero-padding)
→ 64-bit: [0x0DEF, 0x0ABC, 0x0XYZ, 0x0PQR]
  (4 × 16-bit samples = I_A, Q_A, I_B, Q_B)
```

**8-bit Mode RX/TX:**
```
DMA Format (64-bit):
┌─────────────┬─────────────┬─────────────┬─────────────┐
│ Bits [7:0]  │ Bits [15:8] │ Bits [23:16]│ Bits [31:24]│
├─────────────┼─────────────┼─────────────┼─────────────┤
│  Sample 0   │  Sample 1   │  Sample 2   │  Sample 3   │
├─────────────┼─────────────┼─────────────┼─────────────┤
│ (repeat for remaining 32 bits: Samples 4-7)           │
└─────────────────────────────────────────────────────────┘

8-bit values (signed -128 to +127):
DMA: [0xFE, 0x7F, 0x00, 0x10, ...] (8 × 8-bit)
→ Internally expanded to 12-bit with sign extension
→ PHY: Four 12-bit I/Q pairs [0xFFE, 0x07F, 0x000, 0x010, ...]
```

### 8.6 Data Flow Synchronization State Diagram

```
┌──────────────────────────────────────────────────────────────┐
│         TX/RX Stream Synchronization States                  │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ TX Path State Machine:                                       │
│                                                              │
│  DMA → Buffer ────────────────────────────────────────┐      │
│  valid/ready    Stream(ready)                         v      │
│                        │                         BitMode     │
│                        v                             │       │
│                  [Buffer FIFO]                        v       │
│                        │                          [Conv]     │
│         ready to stream│valid           ready       │       │
│                        v                            v       │
│                    BitMode ────ready──────────► CDC         │
│                        │                         │           │
│               valid    v                         v           │
│         ────────────► [Conv Logic]           [Sync FIFO]    │
│         (optional)                               │           │
│                        │                    valid to rfic_clk│
│                        v                         │           │
│                    (64-bit)                       v           │
│                                             GPIO Unpacker    │
│                        ┌─────────────────────────►  │        │
│                        │                       ia,qa,ib,qb   │
│                        └──────────────────────────► PHY TX   │
│                                                              │
│ RX Path State Machine:                                       │
│                                                              │
│  PHY RX ─valid every 4 cycles (rfic_clk)                    │
│    │ia,qa,ib,qb[11:0]                                       │
│    v                                                         │
│ GPIO Packer                                                  │
│   (sign-extend to 16)                                        │
│    v                                                         │
│  64-bit @ rfic_clk                                           │
│    │                                                         │
│    v                                                         │
│  CDC Sync FIFO                                               │
│   (valid/ready)                                              │
│    v                                                         │
│  64-bit @ sys_clk                                            │
│    │                                                         │
│    v                                                         │
│  BitMode (optional 32→64 expand for 8-bit)                  │
│   (valid/ready)                                              │
│    v                                                         │
│  Buffer                                                      │
│   (valid/ready)                                              │
│    v                                                         │
│  DMA ◄─ valid/ready                                         │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 8.7 PHY Timing Detailed

```
┌──────────────────────────────────────────────────────────────┐
│         PHY RX Data Assembly Timing (1R1T Mode)              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ AD9361 RX_CLK        ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐      │
│ (rfic_clk)      ────┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴── (13 ns/2)
│                      0   1   2   3   0   1   2   3  (repeats)
│                                                              │
│ RX_FRAME (SDR)   ────┐───┴───┐───┴───┐───┴───┐───┴─────     │
│ (50% duty)        IA/QA    IB/QB  IA/QA    IB/QB            │
│                  MSBs     MSBs    LSBs     LSBs              │
│                                                              │
│ RX_D[5:0]        ▓▓▓▓▓▓   ▓▓▓▓▓▓   ▓▓▓▓▓▓   ▓▓▓▓▓▓  ┌───┐   │
│ (DDR)            (DDR→     (DDR→    (DDR→    (DDR→   │next│   │
│                  I_MSB)    Q_MSB)   I_LSB)   Q_LSB)  │    │   │
│                                                      └───┘   │
│                                                              │
│ rx_frame_d       ────┐───┴───┐───┴───┐───┴───┐───┴─────     │
│ (delayed)          synchronized to rfic_clk                 │
│                                                              │
│ rx_count[1:0]     1    2    3    0    1    2    3    0       │
│ (SAME_EDGE)                                                  │
│                                                              │
│ rx_frame_d edge: Rising edge between cycles 3→0             │
│                  ├─ 1R1T: rx_count[0].eq(1) (start odd)     │
│                  └─ 2R2T: rx_count[1:0].eq(1) (start @1)    │
│                                                              │
│ rx_data_half_i   ┌─ ─ ─┐ ┌─ ─ ─┐ ┌─ ─ ─┐ ┌─ ─ ─┐          │
│ (rising edge)    │IA_H │ │IB_H │ │IA_H │ │IB_H │ ...       │
│                  └─ ─ ─┘ └─ ─ ─┘ └─ ─ ─┘ └─ ─ ─┘          │
│                                                              │
│ rx_data_half_q   ┌─ ─ ─┐ ┌─ ─ ─┐ ┌─ ─ ─┐ ┌─ ─ ─┐          │
│ (falling edge)   │QA_H │ │QB_H │ │QA_H │ │QB_H │ ...       │
│                  └─ ─ ─┘ └─ ─ ─┘ └─ ─ ─┘ └─ ─ ─┘          │
│                                                              │
│ rx_data_ia[11:6] Updated when rx_count[1]=0 (MSB phase)    │
│ rx_data_ia[5:0]  ← Previous rx_data_ia[11:6] (shifted)     │
│ (12-bit assembly) Final 12-bit value available             │
│                                                              │
│ source.valid     ────┐─────────────┐─────────────┐─────     │
│                      │ (1 cycle)   │             │           │
│                      (when rx_count==0 after sync)          │
│                                                              │
│ Total assembly   4 rfic_clk cycles = 26 ns                  │
│ time:                                                        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**PHY TX Transmission Timing (1R1T Mode):**

```
┌──────────────────────────────────────────────────────────────┐
│         PHY TX Data Transmission Timing                      │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ TX_CLK Output   ─┐─┐─┐─┐─┐─┐─┐─┐─┐─┐─┐─┐─┐─┐─┐─          │
│ (50% DDR)        └─┘─┘─┘─┘─┘─┘─┘─┘─┘─┘─┘─┘─┘─┘             │
│                                                              │
│ tx_count[1:0]    0   1   2   3   0   1   2   3              │
│                                                              │
│ sink.ready       ┬                   ┬                       │
│ (accepts data)   │ (latches data)    │ (next sample)        │
│                  v                   v                       │
│                 ├────────────────────┤                       │
│ IA/QA/IB/QB      │    Valid sample   │                       │
│ (latched)        └────────────────────┘                       │
│                                                              │
│ TX_FRAME (SDR)   ┐           ┐           ┐           ┐      │
│ 1R1T pattern:    │     1     │     0     │     1     │      │
│                  └───────────┴───────────┴───────────┴      │
│                                                              │
│ tx_data_half_i   ┌──────────┐ ┌──────────┐ ┌──────────┐     │
│ tx_data_half_q   │ IA[11:6] │ │ IA[5:0]  │ │ IB[11:6] │ ... │
│ (combinational)  │ QA[11:6] │ │ QA[5:0]  │ │ QB[11:6] │     │
│                  └──────────┘ └──────────┘ └──────────┘     │
│                                                              │
│ TX_D[5:0] DDR    ┌─────┬─────┬─────┬─────┬─────┬─────┐     │
│ (ODDR output)    │ MSB │ LSB │ MSB │ LSB │ MSB │ LSB │     │
│ Rising edge→     │ IA  │ IA  │ IB  │ IB  │ IA  │ IA  │     │
│ Falling edge→    │ QA  │ QA  │ QB  │ QB  │ QA  │ QA  │     │
│                  └─────┴─────┴─────┴─────┴─────┴─────┘     │
│                                                              │
│ Cycle period:    6.5 ns × 4 = 26 ns per sample            │
│ Transmission:    4 rfic_clk cycles per sample              │
│                                                              │
│ 1R1T Interleaving: Every 4 rfic_clk cycles                  │
│  ├─ Cycle 0: IA_MSB, QA_MSB (6 bits each)                   │
│  ├─ Cycle 1: IA_LSB, QA_LSB (6 bits each)                   │
│  ├─ Cycle 2: IB_MSB, QB_MSB (6 bits each)                   │
│  └─ Cycle 3: IB_LSB, QB_LSB (6 bits each)                   │
│                                                              │
│ 2R2T Interleaving: Every 4 rfic_clk cycles                  │
│  ├─ Cycle 0: I1_MSB, Q1_MSB (6 bits each)                   │
│  ├─ Cycle 1: I1_LSB, Q1_LSB (6 bits each)                   │
│  ├─ Cycle 2: I2_MSB, Q2_MSB (6 bits each)                   │
│  └─ Cycle 3: I2_LSB, Q2_LSB (6 bits each)                   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 9. SYSTEM INTEGRATION SUMMARY

### 9.1 Module Dependencies

```
ad9361/__init__.py
  └─ Imports: AD9361RFIC

ad9361/core.py (AD9361RFIC)
  ├─ Imports: AD9361PHY
  ├─ Imports: AD9361SPIMaster
  ├─ Imports: AD9361TXBitMode, AD9361RXBitMode
  ├─ Imports: AD9361PRBSGenerator, AD9361PRBSChecker
  ├─ Imports: AGCSaturationCount
  └─ Uses: GPIOTXUnpacker, GPIORXPacker (from gpio module)

ad9361/phy.py (AD9361PHY)
  └─ Handles: RX/TX LVDS signaling, clock recovery, DDR I/O

ad9361/spi.py (AD9361SPIMaster)
  └─ Handles: Register access via 4-wire SPI

ad9361/bitmode.py (AD9361TXBitMode, AD9361RXBitMode)
  └─ Handles: 12-bit/8-bit format conversion

ad9361/prbs.py (AD9361PRBSGenerator, AD9361PRBSChecker)
  └─ Handles: Test pattern generation/verification

ad9361/agc.py (AGCSaturationCount)
  └─ Handles: Signal saturation monitoring
```

### 9.2 Control/Status Register Summary

```
Core Registers:
  _config     : rst_n, enable, txnrx, en_agc
  _ctrl       : Control pins (4 bits)
  _stat       : Status pins (8 bits)
  _bitmode    : Sample format (12-bit or 8-bit)
  
Optional:
  prbs_tx     : Enable PRBS TX generation
  prbs_rx     : Read PRBS RX synchronization status
  
AGC (if add_agc() called):
  agc_count_rx1_low    : RX1 low threshold saturation count
  agc_count_rx1_high   : RX1 high threshold saturation count
  agc_count_rx2_low    : RX2 low threshold saturation count
  agc_count_rx2_high   : RX2 high threshold saturation count
```

### 9.3 Clock Domains

```
sys:    System clock (200 MHz typical)
rfic:   AD9361 recovered clock (153.6 MHz typical)
sync:   Synchronous logic in sys domain
sync.rfic: Synchronous logic in rfic domain
```

### 9.4 Data Stream Interfaces

```
self.sink:    DMA TX input (64-bit @ sys_clk)
self.source:  DMA RX output (64-bit @ sys_clk)
phy.sink:     PHY TX input (12-bit I/Q pairs @ rfic_clk)
phy.source:   PHY RX output (12-bit I/Q pairs @ rfic_clk)
```

---

## 10. CONCLUSION

The AD9361 RF transceiver integration in LiteX-M2SDR represents a sophisticated gateware design combining:

1. **Robust clock domain handling** via CDC modules for safe sys↔rfic clock crossing
2. **Full-duplex simultaneous RX/TX** with DDR serialization/deserialization
3. **Flexible sample format support** (12-bit and 8-bit modes)
4. **Comprehensive register control** via 4-wire SPI master
5. **Built-in testing capabilities** (PRBS generation/checking)
6. **AGC monitoring support** with configurable saturation thresholds
7. **Optimized timing** with stream buffers and pipelined data paths

The architecture prioritizes **timing closure**, **reliability**, and **flexibility** while maintaining clean interfaces for software control and DMA integration.

---

**File Summary:**
- `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/core.py`: 286 lines - Top-level orchestration
- `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/phy.py`: 366 lines - Physical layer (RX/TX LVDS)
- `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/spi.py`: 148 lines - SPI master control
- `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/agc.py`: 62 lines - AGC saturation monitoring
- `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/prbs.py`: 64 lines - PRBS testing
- `/home/user/litex_m2sdr/litex_m2sdr/gateware/ad9361/bitmode.py`: 74 lines - Sample format conversion

**Total:** ~1000 lines of well-structured, documented gateware code

