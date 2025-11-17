# AD9361 Data Flow and Timing Diagrams
## Visual System Architecture and Signal Timing

---

## 1. COMPLETE SYSTEM BLOCK DIAGRAM

```
┌───────────────────────────────────────────────────────────────────────────────┐
│                         LiteX-M2SDR System Integration                        │
├───────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ┌─────────────────────────────────────────────────────────────────────────┐  │
│  │                       System Clock Domain (sys_clk)                     │  │
│  │                          ~200 MHz (typical)                             │  │
│  │                                                                         │  │
│  │  ┌──────────────────┐                    ┌──────────────────┐          │  │
│  │  │                  │                    │                  │          │  │
│  │  │   DMA Engine     │                    │   DMA Engine     │          │  │
│  │  │   (TX Source)    │                    │   (RX Sink)      │          │  │
│  │  │                  │                    │                  │          │  │
│  │  └────────┬─────────┘                    └────────┬─────────┘          │  │
│  │           │                                       │                    │  │
│  │           │ data[63:0]                           │ data[63:0]          │  │
│  │           │ valid, ready                         │ valid, ready        │  │
│  │           v                                       ^                    │  │
│  │       ┌──────────┐                           ┌──────────┐             │  │
│  │       │TX Buffer │                           │RX Buffer │             │  │
│  │       │(FIFO)    │                           │(FIFO)    │             │  │
│  │       └────┬─────┘                           └────┬─────┘             │  │
│  │            │                                      │                    │  │
│  │            v                                      ^                    │  │
│  │       ┌──────────────┐                   ┌──────────────┐             │  │
│  │       │TX BitMode    │                   │RX BitMode    │             │  │
│  │       │Converter     │                   │Converter     │             │  │
│  │       │12↔8-bit      │                   │12↔8-bit      │             │  │
│  │       └────┬─────────┘                   └────┬─────────┘             │  │
│  │            │                                  │                       │  │
│  │            v                                  ^                       │  │
│  │       ┌──────────────────────────────────────────────────────┐        │  │
│  │       │  Clock Domain Crossing (CDC) - Dual-flop Sync       │        │  │
│  │       │  ┌────────────────────────────────────────────────┐ │        │  │
│  │       │  │  TX CDC (sys→rfic)   RX CDC (rfic→sys)         │ │        │  │
│  │       │  │  Stream.ClockDomainCrossing modules            │ │        │  │
│  │       │  └────────────────────────────────────────────────┘ │        │  │
│  │       └──────┬──────────────────────────────────────────────┬──┘     │  │
│  │              │                                              │        │  │
│  └──────────────┼──────────────────────────────────────────────┼────────┘  │
│                 │                                              │           │
│  ┌──────────────┼──────────────────────────────────────────────┼────────┐  │
│  │              │         RFIC Clock Domain (rfic_clk)        │        │  │
│  │              │            ~153.6 MHz (typical)             │        │  │
│  │              │                                              │        │  │
│  │              v                                              ^        │  │
│  │          ┌──────────────────┐                          ┌──────────┐  │  │
│  │          │GPIO TX Unpacker  │                          │GPIO RX   │  │  │
│  │          │                  │                          │Packer    │  │  │
│  │          │64-bit → IA/QA/   │                          │          │  │  │
│  │          │       IB/QB (12) │                          │IA/QA/   │  │  │
│  │          │       (signed)   │                          │IB/QB →  │  │  │
│  │          └────────┬─────────┘                          │64-bit    │  │  │
│  │                   │                                    │(signed)  │  │  │
│  │                   v                                    ^          │  │  │
│  │          ┌──────────────────┐                          │          │  │  │
│  │          │   AD9361 PHY     │                          └──────────┘  │  │
│  │          │  Physical Layer  │                                        │  │
│  │          │                  │                                        │  │
│  │  ┌───────┤  RX/TX LVDS      ├────────┐                              │  │
│  │  │       │  Serialization   │        │                              │  │
│  │  │       │  DDR I/O         │        │                              │  │
│  │  │       │                  │        │                              │  │
│  │  │       │  Clock Recovery  │        │                              │  │
│  │  │       │  Mode 1R1T/2R2T  │        │                              │  │
│  │  │       │  Loopback (opt)  │        │                              │  │
│  │  │       └──────────────────┘        │                              │  │
│  │  │                                   │                              │  │
│  │  │       (optional: PRBS/AGC)        │                              │  │
│  │  │                                   │                              │  │
│  │  └───────────────────────────────────┘                              │  │
│  │                                                                     │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                   SPI Control Interface                              │  │
│  │  ┌──────────────────────────────────────────────────────────────┐   │  │
│  │  │  AD9361SPIMaster (sys_clk domain)                            │   │  │
│  │  │  ├─ CPOL=0, CPHA=1, 24-bit, div=8                           │   │  │
│  │  │  ├─ CSRs: control, status, mosi, miso                       │   │  │
│  │  │  └─ Hardware: FSM, clk divider, shift regs                  │   │  │
│  │  └──────────────────────────────────────────────────────────────┘   │  │
│  │                          ↓ (SPI bus)                                │  │
│  │                    AD9361 Registers                                │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘
           │                                                           │
           │                                                           │
           └──────────────────────┬──────────────────────────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                    v                           v
         ┌──────────────────┐         ┌──────────────────┐
         │  AD9361 RFIC     │         │  AD9361 RFIC     │
         │  (RF Frontend)   │◄───────►│  Control Logic   │
         │                  │ SPI/GPIO│  (DSP, Clock)    │
         │ - Mixers         │         │                  │
         │ - LNAs           │         │  - Synthesizers  │
         │ - DACs/ADCs      │         │  - Calibration   │
         │ - Filters        │         │  - Temperature   │
         └──────┬───────────┘         └──────────────────┘
                │
       ┌────────┴────────┐
       │                 │
       v                 v
   RX Antenna        TX Antenna
    (RF In)          (RF Out)
```

---

## 2. TX DATA FLOW - DETAILED TIMING

```
Clock Timeline:
sys_clk:  ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐
          └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘  (5 ns period)
          0   1   2   3   4   5   6   7   8   9  10  11  12

rfic_clk: ┌───┐   ┌───┐   ┌───┐   ┌───┐   ┌───┐   ┌───┐   ┌───┐
          └───┘   └───┘   └───┘   └───┘   └───┘   └───┘   └───┘ (6.5 ns period)
          0       1       2       3       4       5       6

┌─────────────────────────────────────────────────────────────────────┐
│                     TX PATH CLOCK-BY-CLOCK                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│ sys_clk cycle | DMA       | Buffer | BitMode | CDC      | State  │
│ (5 ns)        | Input     | (1)    | (1)     | (3-4)    |        │
├───────────────┼───────────┼────────┼─────────┼──────────┼────────┤
│  0            │ IA_valid  │        │         │          │ Setup │
│  1            │ IA_valid  │ →Stage1│         │          │ Stage1│
│  2            │ QA_valid  │        │ →Stage2 │          │ Stage2│
│  3            │ QA_valid  │        │         │ →Crossing│ X     │
│  4            │ IB_valid  │ →Stage3│         │          │ Stage3│
│  5            │ IB_valid  │        │ →Stage4 │          │ Stage4│
│  6            │ QB_valid  │        │         │ Data out │ Ready!│
│  7            │ QB_valid  │ New... │         │          │       │
│               │           │        │         │          │       │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                     rfic_clk TX PATH STATE                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│ rfic_clk | tx_count | sink.ready | tx_data    | TX_D[5:0] output │
│ cycle   | [1:0]    | (from CDC) | latched    |                   │
├─────────┼──────────┼────────────┼────────────┼───────────────────┤
│ 0       │    0     │     1      │ IA,QA,IB,QB│ IA[11:6] (MSB I) │
│         │          │            │ from CDC   │ QA[11:6] (MSB Q) │
│ 1       │    1     │     0      │ latch hold │ IA[5:0] (LSB I)  │
│         │          │            │            │ QA[5:0] (LSB Q)  │
│ 2       │    2     │     0      │ latch hold │ IB[11:6] (MSB I) │
│         │          │            │            │ QB[11:6] (MSB Q) │
│ 3       │    3     │     0      │ latch hold │ IB[5:0] (LSB I)  │
│         │          │            │            │ QB[5:0] (LSB Q)  │
│ 4       │    0     │     1      │ Next IA... │ ...               │
│         │          │            │            │                   │
│         (repeats every 4 rfic_clk cycles)                          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

TX Frame Patterns:
┌────────────────────────────────────────────────────────────────────┐
│ TX_FRAME (50% duty SDR):                                           │
│                                                                    │
│ 1R1T Mode:        ┌─┐   ┌─┐   ┌─┐   ┌─┐   ┌─┐                    │
│                   │ 1   │ 0   │ 1   │ 0   │ 1                     │
│                   └─┘   └─┘   └─┘   └─┘   └─┘                    │
│                    IA   IA    IB    IB    IA                       │
│                   MSB   LSB   MSB   LSB   MSB                      │
│                   tx_count: 0    1    2    3                       │
│                                                                    │
│ 2R2T Mode:        ┌──┐   ┌──┐   ┌──┐   ┌──┐                      │
│                   │ 1  │ 0  │ 1  │ 0                             │
│                   └──┘   └──┘   └──┘   └──┘                      │
│                    I1    I1    I2    I2                           │
│                   MSB   LSB   MSB   LSB                           │
│                   tx_count: 0    1    2    3                      │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘

TX_CLK Output (DDR):
┌────────────────────────────────────────────────────────────────────┐
│                                                                    │
│ TX_CLK_P  ─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─ (AD9361 sees) │
│ TX_CLK_N  ─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─                   │
│                                                                    │
│ Same frequency as rfic_clk (153.6 MHz)                          │
│ 50% duty cycle for DDR sampling                                 │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘

Total TX Pipeline Latency:
DMA → ... → PHY TX Output ≈ 25-30 ns
  + CDC settling: ~3 ns
  Total: ~28-33 ns
```

---

## 3. RX DATA FLOW - DETAILED TIMING

```
AD9361 Timing (rfic_clk domain):

RX_CLK from AD9361:     (Recovered from AD9361 RX data clock)
                        → IBUFDS → BUFG → ClockSignal("rfic")

RX_FRAME Signal:        ┌─────┐       ┌─────┐       ┌─────┐
  (50% duty SDR)        │ MSB │ LSB   │ MSB │ LSB   │ MSB │
                        └─────┘       └─────┘       └─────┘
                        0   1   2   3  0   1   2   3

RX_D[5:0] Data Flow:
                        
Rising Edge (I):  I_H[5:0] → rx_data_half_i (6 bits)
Falling Edge (Q): Q_H[5:0] → rx_data_half_q (6 bits)

12-bit Assembly (every 4 rfic_clk cycles):

rx_count[1:0]:    1   2   3   0   1   2   3   0
Assembly phase:   ↓               ↓               ↓

When rx_count[1]=0 (MSB phase):
  rx_data_ia[11:6] ← rx_data_half_i (capture I MSBs)
  rx_data_qa[11:6] ← rx_data_half_q (capture Q MSBs)
  
When rx_count[1]=1 (LSB phase):
  rx_data_ia[5:0] ← rx_data_half_i (capture I LSBs)
  rx_data_qa[5:0] ← rx_data_half_q (capture Q LSBs)
  source.valid = 1  (output ready)

┌─────────────────────────────────────────────────────────────────────┐
│                   RX PATH TIMING SEQUENCE (rfic_clk)                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│ Cycle │ rx_clk │ rx_frame │ rx_data_i │ rx_data_q │ rx_count │ rx_data_ia │
│ (6.5ns)│        │ (SDR)    │ (DDR→6b) │ (DDR→6b) │ [1:0]    │ [11:0]    │
├───────┼────────┼──────────┼──────────┼──────────┼──────────┼───────────┤
│ 0     │ rising │    1     │ I_MSB[5] │ Q_MSB[5] │    1     │ assemb.   │
│       │        │ (MSB)    │ :0 (6b)  │ :0 (6b)  │          │ In[11:6]  │
│ 1     │ rising │    0     │ I_LSB[5] │ Q_LSB[5] │    2     │ prev hold │
│       │        │ (LSB)    │ :0 (6b)  │ :0 (6b)  │          │           │
│ 2     │ rising │    1     │ I_MSB[5] │ Q_MSB[5] │    3     │ assemb.   │
│       │        │ (MSB)    │ :0 (6b)  │ :0 (6b)  │          │ Ib[11:6]  │
│ 3     │ rising │    0     │ I_LSB[5] │ Q_LSB[5] │    0     │ prev + new│
│       │        │ (LSB)    │ :0 (6b)  │ :0 (6b)  │          │ complete  │
│ 4     │ rising │    1     │ I_MSB[5] │ Q_MSB[5] │    1     │ next IA   │
│       │        │ (MSB)    │ :0 (6b)  │ :0 (6b)  │          │ MSB[11:6] │
│       │        │          │          │          │          │           │
└─────────────────────────────────────────────────────────────────────┘

source.valid Pulse:
                                ┬─────────┬
                                │ (1 cycle)
                                └─────────┘
                                rx_count==0

CDC Synchronization (rfic_clk → sys_clk):

rfic domain:    valid ─────┐ ┌─── (from PHY source)
                           └─┘
                           ├──► FF1 (rfic_clk) ──► FF2 (rfic_clk, next cycle)
                                 
sys domain:     FF2 (input) ──► FF3 (sys_clk) ──► FF4 (sys_clk, next)
                                 (synchronized to sys_clk)
                                 
Metastability window: 1 rfic_clk cycle
Settling time: 2 rfic_clk cycles

RX Pipeline @ sys_clk:

sys_clk    | GPIO Packer | CDC (FFn) | BitMode | Buffer | System |
cycle(5ns) | (comb)      | (3-4 cyc) | (1 cyc) | (1cyc) | Ready  |
───────────┼─────────────┼───────────┼─────────┼────────┼────────┤
0          │ Data→packed │           │         │        │        │
1          │             │ →FF1      │         │        │        │
2          │             │ →FF2      │ →Conv  │        │        │
3          │             │ →FF3      │         │ →FIFOin│        │
4          │             │ →FF4(sync)│         │        │→DMA    │
5          │             │ Data ready│         │        │        │

Total RX Latency: ~55-60 ns
  PHY assembly: 26 ns (4 rfic_clk cycles)
  + CDC: 15-18 ns (3 rfic_clk to sys_clk)
  + BitMode: 5 ns (1 sys_clk)
  + Buffer: 5 ns (1 sys_clk)
  = ~51-54 ns
```

---

## 4. CLOCK DOMAIN CROSSING DETAILS

```
┌──────────────────────────────────────────────────────────────────────┐
│           Clock Domain Crossing (CDC) Architecture                  │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│ TX CDC (sys_clk → rfic_clk):                                        │
│                                                                      │
│  SYS Domain              RFIC Domain                                 │
│  ┌──────────────┐        ┌──────────────────────────────────────┐   │
│  │              │        │                                      │   │
│  │ sink.valid ──┤        ├──→ FF1 ──→ FF2 ──→ source.valid     │   │
│  │              │  FIFO  │  (meta)    (sync)  (rfic_clk)       │   │
│  │ sink.data ──┤────────┤──→ FIFO data path ──→ source.data    │   │
│  │              │        │                                      │   │
│  │ sink.ready ◄─┤        │  source.ready ─→ FF1 ──→ FF2 ──→    │   │
│  │              │        │                (meta)   (back-sync)  │   │
│  └──────────────┘        │                                      │   │
│       ↓                   │  Handshake Protocol:                 │   │
│  sys_clk ~200 MHz        │  - Valid rises in source clk         │   │
│                          │  - Synchronized to sink clk via FFn  │   │
│                          │  - Ready flows back (cross-domain)   │   │
│                          │  - Dual-flop metastability protect   │   │
│                          │                                      │   │
│                          └──────────────────────────────────────┘   │
│                                ↓                                    │
│                          rfic_clk ~153.6 MHz                        │
│                                                                      │
│                                                                      │
│ RX CDC (rfic_clk → sys_clk): Similar structure, reverse direction  │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘

Metastability Analysis:

FF1 (input flop in dest domain):
  Setup violation → metastable state (50/50 output)
  Window: 1 rfic_clk period (6.5 ns)
  
FF2 (resolution flop):
  Gives time for FF1 to resolve
  Probability of metastability reaching FF2 output: <1e-12

Timing: 
  Input to FF1: 0 ns (violates setup)
  FF1 to FF2:   6.5 ns (rfic_clk period)
  FF2 output:   13 ns (resolved, safe)
  
Valid signal path: 3 rfic_clk cycles total
  + async path delay (~3 ns) = ~21.5 ns total crossing time
```

---

## 5. SPI TIMING DIAGRAM

```
┌──────────────────────────────────────────────────────────────────────┐
│              SPI Master Timing (CPOL=0, CPHA=1)                      │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│ Bit timing (with clk_divider=8):                                    │
│                                                                      │
│ sys_clk:  ┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐  │
│           └─┘└─┘└─┘└─┘└─┘└─┘└─┘└─┘└─┘└─┘└─┘└─┘└─┘└─┘└─┘└─┘└─┘      │
│           0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 (clk_count repeats)        │
│                                                                      │
│ clk_count: ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─ (wraps to 0)       │
│            0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7                           │
│                                                                      │
│ clk_set:   ────┐ ┌─────────────┐ ┌─────────────┐ ┌──── (@ count=3) │
│               (assert at count=3, divider/2-1)                      │
│                                                                      │
│ clk_clr:   ─────────────────┐ ┌─────────────┐ ┌──────── (@ count=7)│
│                 (assert at count=7, divider-1)                      │
│                                                                      │
│ SPI_CLK:   ────────────┐                  ┐ ┌─────────────┐        │
│ (to AD9361)            └──────────────────┘ └──────────────── 50% │
│            clk stays high when cs=0, low when cs=1                 │
│            (CPOL=0: idle low)                                      │
│                                                                      │
│ CS_N:      ─────────────────────────┐                  ┌───────── │
│ (to AD9361) (high=inactive, active=low)                             │
│                                                                      │
│ MOSI Setup: ┌──────────────┐      ┌──────────────┐      ┌────────┐ │
│ (MSB first) │ Bit7 (MSB)   │ → Bit6 → ... → Bit0 (LSB)             │
│             └──────────────┘      └──────────────┘      └────────┘ │
│                    ↑ Set on rising edge (CPHA=1)                    │
│                                                                      │
│ MISO Sampled:    ┌─┐        ┌─┐        ┌─┐        ┌─┐             │
│ (MSB first)      │ │ Bit7   │ │ Bit6   │ │       │ │ Bit0         │
│                  └─┘        └─┘        └─┘        └─┘             │
│                    ↑ Read on falling edge (CPHA=1)                 │
│                                                                      │
│ 24-bit Transfer Timing:                                             │
│   ├─ Wait for clk_clr (enter SHIFT state): ~3.5 cycles             │
│   ├─ Shift 24 bits @ 8 cycles/bit:          ~192 cycles            │
│   ├─ End state clk_set:                      ~5 cycles             │
│   └─ Total: ~200-250 sys_clk cycles ≈ 1-1.25 µs                   │
│                                                                      │
│ Register Access:                                                    │
│   Write: Load MOSI → Start → Wait done → Result in MISO            │
│   Time: ~1.25 µs                                                    │
│   Read: Set MOSI addr → Start → Wait → Read MISO                   │
│   Time: ~1.25 µs per register                                       │
│                                                                      │
│ Frequency Calculation:                                              │
│   sys_clk = 200 MHz (5 ns period)                                   │
│   SPI clk divider = 8 → SPI period = 2 × 8 × 5 ns = 80 ns         │
│   SPI frequency = 12.5 MHz                                          │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 6. PHY RX ASSEMBLY TIMING (Detailed)

```
┌──────────────────────────────────────────────────────────────────────┐
│            AD9361PHY RX Data Assembly State Machine                  │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│ 1R1T Mode Example (Single RX/TX channel pair):                      │
│                                                                      │
│ Timing (rfic_clk = 153.6 MHz, period = 6.5 ns):                    │
│                                                                      │
│ rfic_clk │ rx_frame │ rx_count │ rx_data │ Assembly  │ Output Valid│
│ phase    │ (SDR)    │ [1:0]    │ half_i/q│ action    │             │
├──────────┼──────────┼──────────┼─────────┼───────────┼─────────────┤
│  Rising  │          │          │         │           │             │
│  0       │ 1(MSB)   │ 1        │ IA_MSB[5:0]  → rx_data_ia[11:6]│  
│          │          │          │         │           │             │
│  Rising  │          │          │         │           │             │
│  1       │ 0(LSB)   │ 2        │ IA_LSB[5:0]  → hold  │             │
│          │          │          │         │           │             │
│  Rising  │          │          │         │           │             │
│  2       │ 1(MSB)   │ 3        │ IB_MSB[5:0]  → hold  │             │
│          │          │          │         │           │             │
│  Rising  │          │          │         │           │             │
│  3       │ 0(LSB)   │ 0        │ IB_LSB[5:0]  → combine │ VALID ───┐
│          │  ↑       │          │         │           │             │
│          │  │       │          │         │           │             │
│ Frame    │  └──────┘           │         │           │             │
│ rising   │  (triggers          │         │           │             │
│ edge at  │   rx_count reset)   │         │           │             │
│0→1      │                     │         │           │             │
│          │                     │         │           │             │
│          │                     │         │           │             │
│ IA/QA Assembly (rx_count[1]=0):                       │             │
│ ┌────────────────────────────────────────────────────┐ │             │
│ │ Cycle 0 (cycle 0):                                 │ │             │
│ │   rx_data_ia[11:6] = rx_data_half_i[5:0]          │ │             │
│ │   rx_data_ia[5:0]  = (hold previous)               │ │             │
│ │   rx_data_qa[11:6] = rx_data_half_q[5:0]          │ │             │
│ │   rx_data_qa[5:0]  = (hold previous)               │ │             │
│ └────────────────────────────────────────────────────┘ │             │
│                                                                      │
│ IB/QB Assembly (rx_count[1]=1, then [1]=0):                         │
│ ┌────────────────────────────────────────────────────┐              │
│ │ Cycle 2 (rx_count[1]=1):                           │              │
│ │   rx_data_ib[11:6] = rx_data_half_i[5:0]          │              │
│ │   rx_data_ib[5:0]  = (hold)                        │              │
│ │   rx_data_qb[11:6] = rx_data_half_q[5:0]          │              │
│ │   rx_data_qb[5:0]  = (hold)                        │              │
│ │                                                    │              │
│ │ Cycle 3 (rx_count[1]=0 transition):                │              │
│ │   rx_count wraps to 0, rx_frame_d detects rise    │              │
│ │   Complete 4-sample set ready                      │              │
│ │   source.valid = 1 (output strobe)                 │              │
│ └────────────────────────────────────────────────────┘              │
│                                                                      │
│ Sample Assembly Detail:                                             │
│                                                                      │
│ Two's Complement 12-bit samples (from AD9361 ADC):                 │
│   MSB (6 bits): IA_MSB[5:0] = bits [11:6]                          │
│   LSB (6 bits): IA_LSB[5:0] = bits [5:0]                           │
│                                                                      │
│ Example: Positive value +500 (0x1F4):                              │
│   Binary: 0001 1111 0100                                           │
│   MSB[5:0]: 000111 (bits [11:6])                                   │
│   LSB[5:0]: 110100 (bits [5:0])                                    │
│   → rx_data_ia[11:6] = 0b000111                                    │
│   → rx_data_ia[5:0] = 0b110100                                     │
│   → Result: 0x1F4 ✓                                                 │
│                                                                      │
│ Example: Negative value -100 (0xF9C, two's complement):            │
│   12-bit: 1111 1001 1100                                           │
│   MSB[5:0]: 111110 (bits [11:6], sign bit included)               │
│   LSB[5:0]: 011100 (bits [5:0])                                    │
│   → rx_data_ia[11:6] = 0b111110                                    │
│   → rx_data_ia[5:0] = 0b011100                                     │
│   → Result: 0xF9C ✓ (preserves sign)                               │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘

2R2T Mode Timing:

Same assembly logic applies, but with different frequency:
- 4 samples per cycle (IA, QA, IB, QB)
- Interleaved across 4 rfic_clk cycles
- Both RX channels transmitted on same frame

Two channels (Ch1 and Ch2) time-multiplexed:
  rx_frame high:  Ch1 data (2 cycles)
  rx_frame low:   Ch2 data (2 cycles)
  Then repeats

Same 4-cycle assembly period maintained
```

---

## 7. SYSTEM FREQUENCY RELATIONSHIPS

```
┌──────────────────────────────────────────────────────────────────────┐
│          Clock Frequency Synchronization Matrix                      │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│ Clock          │ Typical      │ Source              │ Tolerance    │
│ Domain         │ Frequency    │                     │              │
├────────────────┼──────────────┼─────────────────────┼──────────────┤
│ sys_clk        │ 200 MHz      │ FPGA oscillator     │ ±100 ppm     │
│                │ (5 ns)       │ (system reference)  │              │
├────────────────┼──────────────┼─────────────────────┼──────────────┤
│ rfic_clk       │ 153.6 MHz    │ AD9361 RX_CLK       │ ±10 ppm      │
│                │ (6.5 ns)     │ (recovered from     │ (AD9361      │
│                │              │  RX data strobe)    │  oscillator) │
├────────────────┼──────────────┼─────────────────────┼──────────────┤
│ SPI_CLK        │ 12.5 MHz     │ sys_clk / 16        │ Same as      │
│ (to AD9361)    │ (80 ns)      │ (divider=8,÷2)      │ sys_clk      │
├────────────────┼──────────────┼─────────────────────┼──────────────┤
│ TX_CLK         │ 153.6 MHz    │ AD9361 rfic_clk     │ Same as      │
│ (to AD9361)    │ (6.5 ns)     │ (feedback clock,    │ rfic_clk     │
│                │              │  DDR output)        │              │
├────────────────┼──────────────┼─────────────────────┼──────────────┤
│ RX_CLK         │ 153.6 MHz    │ AD9361 (DATA_CLK)   │ AD9361       │
│ (from AD9361)  │ (6.5 ns)     │ (recovered from     │ oscillator   │
│                │              │  RX data stream)    │              │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘

Frequency Relationships:

rfic_clk / sys_clk = 153.6 MHz / 200 MHz = 0.768
  Ratio: 768/1000 = 96/125 (when normalized)
  LCM(96, 125) = 12000 (not a simple ratio)
  
This asynchronous clock relationship requires:
  ✓ Dual-flop CDC (metastability protection)
  ✓ Stream handshake (valid/ready crossing)
  ✓ No phase alignment (async crossing handled)

Data Path Sample Rates:

12-bit Mode:
  sys_clk: 4 samples/20 ns = 200 Msamp/s (TX & RX combined)
  
8-bit Mode:
  sys_clk: 8 samples/20 ns = 400 Msamp/s (TX & RX combined)
  
rfic_clk domain:
  TX: 1 sample / 4 cycles = 38.4 Msamp/s
  RX: 1 sample / 4 cycles = 38.4 Msamp/s
  
Bandwidth Utilization (12-bit, 64-bit DMA):
  Sustained: 4 samples × 12 bits = 48 bits/cycle
  Packed: 64-bit container
  Efficiency: 48/64 = 75% (sparse 12-bit packing)
  
Bandwidth Utilization (8-bit, 64-bit DMA):
  Sustained: 8 samples × 8 bits = 64 bits/cycle
  Packed: 64-bit container
  Efficiency: 64/64 = 100% (full utilization)
```

---

## 8. PRBS TEST SEQUENCE TIMING

```
┌──────────────────────────────────────────────────────────────────────┐
│         PRBS Testing Timeline (with loopback)                        │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│ Time    │ Software Action         │ Hardware State                  │
│ ────────┼─────────────────────────┼─────────────────────────────────│
│ T=0     │ Write prbs_tx=1         │ PRBS generator enables         │
│ (init)  │ Write PHY.loopback=1    │ TX→RX loopback active         │
│         │                         │ IA gets pattern, IB=pattern   │
│         │                         │ QA,QB not driven (0)           │
│         │                         │                               │
│ T=0-1µs │ Pattern generation      │ PRBS cycles through 65535      │
│         │                         │ states at 153.6 MHz            │
│         │ Read prbs_rx=?          │ synced=0 (not locked yet)     │
│         │                         │                               │
│ T=1-7µs │ TX→RX propagation       │ TX data loops back through PHY │
│         │                         │ Arrives at RX PRBS checker    │
│         │                         │ Checker correlates with ref    │
│         │                         │                               │
│ T=7µs   │ Pattern arrives         │ Checker1 starts comparing     │
│ (approx)│                         │ Checker2 starts comparing     │
│         │                         │                               │
│ T=7-13µs│ Lock Acquisition        │ 1024 error-free cycles needed │
│ (wait)  │ Poll prbs_rx            │ Counter decrements from 1024  │
│         │                         │                               │
│ T=13µs  │ Check synced status     │ synced=1 (locked!)           │
│ (expect)│ Pattern confirmed       │ Link verified                │
│         │                         │                               │
│ T>13µs  │ Monitor sync            │ synced=1 (stable)            │
│         │ Optional: prbs_tx=0     │ Stop pattern generation       │
│         │           loopback=0    │ Return to normal operation    │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘

PRBS Checker Lock Timing Details:

Reference: AD9361PRBSGenerator (seed=0x0A54)
  Initial state: 0x0A54
  Period: 2^16 - 1 = 65535 samples

Input: phy.source.ia (or ib, both checked)
  
Error detection (combinational):
  error = (input[11:0] != prbs_ref[11:0])

Lock state machine:
  ┌────────────────┐
  │ sync_timer.wait= ~error
  │ (wait=1 if no error)
  └────────────────┘
  
  Timer counts 1024 cycles when wait=1:
    0 → 1 → 2 → ... → 1023 → 1024 (DONE)
  
  If error occurs at any time:
    ├─ PRBS generator resets
    ├─ Timer resets to 0
    └─ Restart acquisition
  
  When timer reaches 1024 consecutive error-free samples:
    └─ synced = 1 (asserted and held)

Lock time calculation:
  1024 samples @ 153.6 MHz = 1024 / 153.6e6 = 6.665 µs
  
  Practical lock time in system:
    + generation time (µs)
    + TX→RX loopback (ns to µs)
    + CDC settling (≤50 ns)
    + Total: ~7-10 µs typical

Pattern Properties (PRBS-15 variant):
  Seed: 0x0A54
  Polynomial taps: [1,2,4,5,6,7,8,9,10,11,12,13,14,15]
  Shift direction: Right (MSB → LSB)
  Feedback: XOR of taps
  Output: Entire 16-bit state (supplies 12-bit to checker)
  
  Sequence guarantees:
    ✓ Long period (65535 states)
    ✓ Good statistical properties
    ✓ Easy to verify (same seed generates reference)
    ✓ Fast convergence (1024 cycle lock window)
```

---

## 9. COMPLETE END-TO-END DATA FLOW

```
┌───────────────────────────────────────────────────────────────────────┐
│                   END-TO-END SYSTEM DATA FLOW                         │
├───────────────────────────────────────────────────────────────────────┤
│                                                                       │
│                      APPLICATION / SOFTWARE LAYER                    │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ DMA Engine (PCIe/AXI)                                          │  │
│  │ ├─ TX: Load 64-bit samples from host memory                   │  │
│  │ └─ RX: Capture 64-bit samples to host memory                  │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                        ↓ TX Stream / ↑ RX Stream                     │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │           CSR CONTROL REGISTERS (Software→Hardware)            │  │
│  │                                                                │  │
│  │  _config.rst_n ←──── AD9361.rst_n (Reset)                     │  │
│  │  _config.enable ←─── AD9361.enable (Power on/off)             │  │
│  │  _config.txnrx ←──── AD9361.txnrx (Mode select)               │  │
│  │  _config.en_agc ←─── AD9361.en_agc (AGC enable)               │  │
│  │  _bitmode.mode ←───── PHY.bitmode (12/8-bit select)          │  │
│  │  prbs_tx.enable ←──── PRBS Generator enable                   │  │
│  │  PHY.loopback ←──────  TX→RX loopback                         │  │
│  │                                                                │  │
│  │  SPI Master Registers:                                         │  │
│  │  ├─ _control.start ←─ Pulse to initiate SPI transfer          │  │
│  │  ├─ _control.length ← Bits to transfer (typically 24)         │  │
│  │  ├─ _mosi.storage ←── Register address + write data           │  │
│  │  ├─ _miso.status ──→ Register readback data                   │  │
│  │  └─ _status.done ───→ Transfer complete flag                  │  │
│  │                                                                │  │
│  │  AGC Status (when add_agc() called):                           │  │
│  │  ├─ agc_count_rx1_low ──→ RX1 saturation count (low)          │  │
│  │  ├─ agc_count_rx1_high ─→ RX1 saturation count (high)         │  │
│  │  ├─ agc_count_rx2_low ──→ RX2 saturation count (low)          │  │
│  │  └─ agc_count_rx2_high ─→ RX2 saturation count (high)         │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                       │
│                    HARDWARE ABSTRACTION LAYER                        │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ TX Data Path (sys_clk domain)                                 │  │
│  │ DMA → Buffer → BitMode → CDC → GPIO Unpacker → PHY Sink      │  │
│  │ IA/QA/IB/QB (12-bit) ←─ 64-bit from DMA                       │  │
│  └────────────────────────────────────────────────────────────────┘  │
│          ↓ (via CDC to rfic_clk)                                     │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ TX PHY (rfic_clk domain)                                       │  │
│  │ Sink IA/QA/IB/QB (12-bit) → DDR Serialization → TX_D[5:0]    │  │
│  │ Clock: TX_CLK_P/N (FB_CLK feedback)                            │  │
│  │ Frame: TX_FRAME_P/N (SDR, mode-dependent)                     │  │
│  └────────────────────────────────────────────────────────────────┘  │
│          ↓                                                            │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ SPI Control Bus (sys_clk domain)                               │  │
│  │ CSRs ←→ AD9361SPIMaster ←→ SPI Pads (clk/mosi/miso/cs_n)     │  │
│  │                                                                │  │
│  │ Sets AD9361 Registers:                                         │  │
│  │  ├─ TX/RX path configuration                                  │  │
│  │  ├─ Frequency tuning                                          │  │
│  │  ├─ Gain/attenuation                                          │  │
│  │  ├─ Filter bandwidth                                          │  │
│  │  └─ Calibration parameters                                    │  │
│  └────────────────────────────────────────────────────────────────┘  │
│          ↓ SPI (12.5 MHz, ~1-2 µs per register)                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ AD9361 RFIC Frontend                                           │  │
│  │                                                                │  │
│  │  TX Path:                                                      │  │
│  │  TX_D[5:0] ──→ Deserializers (6-bit → 12-bit I/Q)            │  │
│  │  TX_FRAME ──→ Frame strobe (2R2T mode)                        │  │
│  │  TX_CLK ──→ DDR clock (recovered from tx_clk_p/n)            │  │
│  │           ↓                                                    │  │
│  │        [Interpolation Filters] ──→ NCO Upconverter           │  │
│  │           ↓                                                    │  │
│  │        [DAC (16-bit)] ──→ TX RF Mixer ──→ PA ──→ TX Antenna  │  │
│  │                                                                │  │
│  │  RX Path:                                                      │  │
│  │  RX Antenna ──→ LNA ──→ RX RF Mixer ──→ ADC (12-bit)         │  │
│  │           ↓                                                    │  │
│  │        [NCO Downconverter] ──→ [Decimation Filters]          │  │
│  │           ↓                                                    │  │
│  │  RX_D[5:0] ←─ Serializers (12-bit I/Q → 6-bit)               │  │
│  │  RX_FRAME ←─ Frame strobe (2R2T mode)                        │  │
│  │  RX_CLK ─← Data clock (recovered from Rx_clk_p/n)            │  │
│  │                                                                │  │
│  │  Clock:                                                        │  │
│  │  40 MHz Ref (ext) → [Synthesizers] → All clocks              │  │
│  │                      & data clocks                            │  │
│  └────────────────────────────────────────────────────────────────┘  │
│          ↑ (RX data path)        ↓ (TX data path)                    │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ RX PHY (rfic_clk domain)                                       │  │
│  │ RX_D[5:0] ────→ DDR Deserialization → IA/QA/IB/QB (12-bit)   │  │
│  │ RX_FRAME_P/N ─→ SDR Input (mode-dependent)                    │  │
│  │ RX_CLK_P/N ───→ Clock recovery → rfic_clk (BUFG)             │  │
│  │ Source IA/QA/IB/QB (12-bit, valid every 4 cycles)             │  │
│  └────────────────────────────────────────────────────────────────┘  │
│          ↓ (via CDC to sys_clk)                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ RX Data Path (sys_clk domain)                                 │  │
│  │ GPIO Packer → CDC → BitMode → Buffer → DMA                    │  │
│  │ IA/QA/IB/QB (12-bit) → 64-bit to DMA                          │  │
│  └────────────────────────────────────────────────────────────────┘  │
│          ↓                                                            │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ Status Monitoring (rfic_clk domain, optional)                 │  │
│  │                                                                │  │
│  │  PRBS Testing (when add_prbs() called):                        │  │
│  │  ├─ TX: PRBS Generator ──→ phy.sink.ia/ib                    │  │
│  │  └─ RX: PRBS Checkers ←── phy.source.ia/ib                   │  │
│  │         → synced status to CSR prbs_rx                        │  │
│  │                                                                │  │
│  │  AGC Monitoring (when add_agc() called):                       │  │
│  │  ├─ Monitors: rx_cdc.source (64-bit, 4×16-bit I/Q)           │  │
│  │  ├─ Saturations counted per threshold                         │  │
│  │  ├─ Separate counters for low/high gain settings              │  │
│  │  └─ Results visible in CSR status registers                   │  │
│  └────────────────────────────────────────────────────────────────┘  │
│          ↓                                                            │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ Statistics/Monitoring (sys_clk domain)                         │  │
│  │ Software reads AGC counters, PRBS sync status, etc.           │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                       │
│                         RF SIGNALS                                   │
│                     ┌──────────┬──────────┐                          │
│                     v          v          v                          │
│              [RX Antenna] [TX Antenna] [Ref Clock]                   │
│                                                                       │
└───────────────────────────────────────────────────────────────────────┘
```

---

## Summary

This document provides detailed timing and data flow information for the AD9361 RF transceiver integration. Key takeaways:

1. **TX Path:** 28-33 ns latency from DMA to PHY output
2. **RX Path:** 51-54 ns latency from PHY input to DMA
3. **Clock Domains:** Asynchronous crossing (sys_clk ↔ rfic_clk) via CDC
4. **SPI Control:** ~1.25 µs per 24-bit register access
5. **Interleaving:** 4-cycle serialization (1R1T) or 8-cycle (2R2T)
6. **PRBS Testing:** ~7 µs lock time with loopback
7. **AGC Monitoring:** 4 independent saturation counters

