# FPGA Resource Analysis - Complete Documentation Index

## Overview

This directory contains comprehensive analysis of FPGA resource utilization and architecture for the LiteX-M2SDR project. The analysis covers all aspects of the Xilinx Artix-7 XC7A200T FPGA device used in the M.2 2280 SDR board.

---

## Document Guide

### 1. **FPGA_RESOURCE_SUMMARY.txt** (Quick Reference)
**Start here for a quick overview**

- Executive summary of FPGA specifications
- Resource inventory breakdown
- Baseline design resource usage
- Typical expansion scenarios
- Power consumption estimates
- Quick recommendation

**Best for**: Getting a 2-minute overview of FPGA capabilities and constraints

---

### 2. **FPGA_RESOURCE_ANALYSIS.md** (Comprehensive Technical Analysis)
**Complete technical reference**

#### Sections:
1. **Target FPGA Devices Supported**
   - Device specifications (XC7A200T)
   - Package and speed grade details
   - Selection rationale

2. **Logic Resource Usage Estimates**
   - LUT inventory (126,800 total)
   - Register inventory (253,600 total)
   - Module-by-module resource breakdown
   - Baseline utilization (22%)
   - Remaining capacity (78%)

3. **Memory/BRAM Allocation**
   - BRAM36K inventory (270 total)
   - Allocated resources by function
   - Distributed RAM availability
   - Trade-off analysis (BRAM vs LUTRAM)

4. **DSP Slice Usage**
   - DSP48E1 inventory (740 total)
   - Current usage (0.5%)
   - Recommended DSP implementations
   - Example use cases

5. **High-Speed Transceivers (GTX/GTH)**
   - GTP transceiver specifications
   - QPLL configuration
   - Transceiver allocation patterns
   - Mutually exclusive interface constraints

6. **Clock Resources (PLLs, MMCMs)**
   - Clock domain architecture
   - PLL configuration details
   - MMCM usage patterns
   - Clock tree hierarchy

7. **Optimization Strategies**
   - Logic optimization techniques
   - Memory optimization methods
   - High-speed I/O techniques
   - Clock optimization approaches
   - Power optimization strategies
   - Design-specific optimizations
   - Place & Route optimization

**Best for**: Understanding detailed resource allocation and implementing optimizations

---

### 3. **FPGA_OPTIMIZATION_GUIDE.md** (Design Expansion Guide)
**Practical guide for expanding the design**

#### Sections:

1. **Quick Reference**
   - Resource budget at a glance
   - Current utilization percentages
   - Available headroom by resource type

2. **Design Expansion Scenarios**
   - Adding custom DSP blocks (FIR filters)
   - Multi-channel AD9361 (MIMO)
   - Ethernet + White Rabbit timing
   - Deep LiteScope analyzer buffers
   - Impact analysis for each scenario

3. **Timing Closure Best Practices**
   - Multi-clock domain design patterns
   - CDC primitive usage
   - False path constraints
   - Clocking strategy

4. **Memory Optimization Checklist**
   - BRAM allocation strategy
   - BRAM vs LUTRAM selection criteria
   - FIFO depth tuning guidelines

5. **DSP Slice Utilization**
   - FIR filter banks
   - CIC filter chains
   - CORDIC rotation
   - Complex multipliers
   - Example DSP pipelines

6. **Clock Resources Management**
   - PLL/MMCM usage table
   - Constraint documentation
   - Valid interface combinations
   - Custom clock domain creation

7. **Power Optimization**
   - Current power estimates
   - Power reduction strategies
   - Feature disabling impact
   - Thermal management

8. **Verification Checklist**
   - Pre-build verification steps
   - Post-build verification
   - Post-load testing procedures

9. **Expansion Recommendations**
   - Recommended use cases (with feasibility ratings)
   - Timeline estimates
   - Resource requirements
   - Not recommended scenarios

10. **Reference Implementation Examples**
    - Polyphase decimator code example
    - Custom analyzer probe example

**Best for**: Planning and implementing design modifications

---

## Quick Navigation by Topic

### By Resource Type

**Logic Resources (LUTs & Registers)**
- See: FPGA_RESOURCE_ANALYSIS.md Section 2
- See: FPGA_OPTIMIZATION_GUIDE.md Section 1

**Memory (BRAM & LUTRAM)**
- See: FPGA_RESOURCE_ANALYSIS.md Section 3
- See: FPGA_OPTIMIZATION_GUIDE.md Section 4

**DSP Slices**
- See: FPGA_RESOURCE_ANALYSIS.md Section 4
- See: FPGA_OPTIMIZATION_GUIDE.md Section 5

**High-Speed Transceivers**
- See: FPGA_RESOURCE_ANALYSIS.md Section 5
- See: FPGA_OPTIMIZATION_GUIDE.md Scenario 3

**Clock Resources**
- See: FPGA_RESOURCE_ANALYSIS.md Section 6
- See: FPGA_OPTIMIZATION_GUIDE.md Section 6

**Power Consumption**
- See: FPGA_OPTIMIZATION_GUIDE.md Section 7

---

### By Task

**Planning a Design Expansion**
1. Read: FPGA_RESOURCE_SUMMARY.txt
2. Reference: FPGA_OPTIMIZATION_GUIDE.md Section 2
3. Detailed: FPGA_RESOURCE_ANALYSIS.md relevant sections

**Implementing DSP Block**
1. Reference: FPGA_OPTIMIZATION_GUIDE.md Section 5
2. Detailed: FPGA_RESOURCE_ANALYSIS.md Section 4
3. Example: FPGA_OPTIMIZATION_GUIDE.md Section 10

**Adding New Interface (Ethernet/SATA)**
1. Reference: FPGA_OPTIMIZATION_GUIDE.md Scenario 3
2. Detailed: FPGA_RESOURCE_ANALYSIS.md Section 5
3. Timing: FPGA_OPTIMIZATION_GUIDE.md Section 3

**Optimizing for Timing Closure**
1. Guide: FPGA_OPTIMIZATION_GUIDE.md Section 3
2. Details: FPGA_RESOURCE_ANALYSIS.md Section 7.4

**Optimizing Power Consumption**
1. Strategies: FPGA_RESOURCE_ANALYSIS.md Section 7.5
2. Options: FPGA_OPTIMIZATION_GUIDE.md Section 7

**Debugging with Logic Analyzer**
1. Memory: FPGA_OPTIMIZATION_GUIDE.md Scenario 4
2. Implementation: FPGA_OPTIMIZATION_GUIDE.md Section 10

---

## Key Resource Tables

### Logic Resources Summary
| Resource | Total | Baseline | Available | % Used |
|----------|-------|----------|-----------|--------|
| LUTs | 126,800 | 28,000 | 98,800 | 22% |
| Registers | 253,600 | 15,000 | 238,600 | 6% |

### Memory Resources Summary
| Resource | Total | Baseline | Available | % Used |
|----------|-------|----------|-----------|--------|
| BRAM36K | 270 | 40 | 230 | 15% |
| DSP48E1 | 740 | 4 | 736 | 0.5% |

### Clock Resources Summary
| Resource | Total | Used | Available |
|----------|-------|------|-----------|
| S7PLL | 2 | 2 | 0 |
| S7MMCM | 4 | 0-4 | 0-4 |
| BUFG | 32 | 6 | 26 |

### Transceiver Resources
| Interface | Lanes | Status | QPLL |
|-----------|-------|--------|------|
| PCIe Gen2 | 1-4 | Default | QPLL0 |
| Ethernet | 1 | Optional | QPLL1 |
| SATA | 1 | Optional | QPLL1 |
| White Rabbit | 1 | Optional | QPLL1 |

---

## File Map

```
/home/user/litex_m2sdr/
├── litex_m2sdr_platform.py           (Device definition)
├── litex_m2sdr.py                    (SoC implementation)
├── FPGA_RESOURCE_SUMMARY.txt          (This - Quick reference)
├── FPGA_RESOURCE_ANALYSIS.md          (Detailed analysis)
├── FPGA_OPTIMIZATION_GUIDE.md         (Design guide)
└── litex_m2sdr/gateware/
    ├── ad9361/                        (RF interface)
    ├── qpll.py                        (Clock resources)
    ├── si5351.py                      (Clock generator)
    └── ...other modules
```

---

## Design Capacity Assessment

### ✅ EXCELLENT Capacity For:
- Custom DSP/RF processing blocks
- Complex filtering implementations
- Multi-channel signal processing
- Advanced synchronization features
- Prototype RF applications

### ⚠️ LIMITED Capacity For:
- Very large FFT processors (>64-point)
- Full LTE/5G modem implementation
- Extreme low-latency requirements
- Multi-independent SDR chains

### ❌ NOT Suitable For:
- Production base stations (use Zynq/Virtex-7)
- ASIC migration path
- Extreme latency-critical apps (Artix-7 -3 speed)

---

## Quick Design Guidelines

### Always Consider:
1. **Timing Path**: RFIC domain @ 245.76 MHz is critical
2. **PCIe Bandwidth**: Limits to ~7.9 Gbps (61.44 MSPS 2T2R)
3. **Clock Domain Crossing**: Use LiteX CDC primitives
4. **Power Budget**: M.2 slot provides 10W, design uses ~3.5W
5. **Memory Bottleneck**: BRAM > LUTs for large buffers

### Optimization Tips:
1. Keep RFIC path latency-minimal
2. Use DSP slices for multiplication-heavy operations
3. Distribute random logic across slices
4. Place critical path components near GTP/QPLL
5. Use false path constraints for asynchronous domains

---

## External References

**Device Documentation**
- Xilinx Artix-7 FPGA Datasheet
- 7-Series FPGA Clocking Resources User Guide
- 7-Series FPGA Transceivers User Guide

**LiteX Resources**
- https://github.com/enjoy-digital/litex
- https://github.com/enjoy-digital/litepcie
- https://github.com/enjoy-digital/liteeth

**Tool Documentation**
- Vivado Design Suite User Guide
- UltraFast Design Methodology Guide

---

## Document Metadata

**Project**: LiteX-M2SDR
**FPGA Device**: Xilinx Artix-7 XC7A200T
**Generated**: 2025-11-17
**Analysis Coverage**: Complete resource utilization and architecture
**Document Version**: 1.0

---

## How to Use This Documentation

### For Beginners:
1. Start with FPGA_RESOURCE_SUMMARY.txt (5 min read)
2. Review FPGA_OPTIMIZATION_GUIDE.md Section 2 (10 min)
3. Check example scenarios relevant to your needs

### For Advanced Users:
1. Reference specific sections of FPGA_RESOURCE_ANALYSIS.md
2. Use FPGA_OPTIMIZATION_GUIDE.md for detailed design guidance
3. Cross-reference with source code in litex_m2sdr/ directory

### For Debugging/Optimization:
1. Consult FPGA_OPTIMIZATION_GUIDE.md verification checklists
2. Reference timing/power sections of FPGA_RESOURCE_ANALYSIS.md
3. Use examples from Section 10 of optimization guide

---

## Questions? Need More Information?

Refer to the detailed sections in the respective documents:
- **Resource Limits**: FPGA_RESOURCE_ANALYSIS.md
- **Design Changes**: FPGA_OPTIMIZATION_GUIDE.md
- **Quick Answers**: FPGA_RESOURCE_SUMMARY.txt

---

*End of Index*
