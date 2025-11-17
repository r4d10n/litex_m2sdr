# LiteX M2SDR - Comprehensive Licensing and Legal Analysis

## 1. PROJECT LICENSE

### Primary License: BSD 2-Clause License
- **SPDX Identifier:** BSD-2-Clause
- **Copyright:** Copyright (c) 2024-2025 Enjoy-Digital
- **Location:** /home/user/litex_m2sdr/LICENSE
- **Applicability:** Primary gateware (HDL/FPGA), main software utilities, and overall project structure

**Key Terms:**
- Allows commercial and private use
- Allows modifications
- Allows distribution
- Requires retention of copyright notice and license in source and binary distributions
- Provides no warranty or liability protection
- No patent rights granted
- No trademark rights granted

**License Text Compliance:**
- Full BSD 2-Clause license text present in LICENSE file
- SPDX headers included in most Python source files
- Proper copyright attribution maintained across codebase

---

## 2. THIRD-PARTY LICENSES

### 2.1 Analog Devices AD9361 Driver Code

**License Type:** Analog Devices Custom License (BSD-like with Patent Clause)
**Copyright:** Copyright 2013-2014(c) Analog Devices, Inc.
**Files:**
- /home/user/litex_m2sdr/litex_m2sdr/software/user/ad9361/ad9361.h
- /home/user/litex_m2sdr/litex_m2sdr/software/user/ad9361/ad9361.c
- /home/user/litex_m2sdr/litex_m2sdr/software/user/ad9361/ad9361_api.c
- /home/user/litex_m2sdr/litex_m2sdr/software/user/ad9361/ad9361_conv.c
- /home/user/litex_m2sdr/litex_m2sdr/software/user/ad9361/util.c

**Key License Terms:**
```
Redistribution and use in source and binary forms permitted with conditions:
- Retain copyright notice and disclaimer
- Reproduce copyright notice in documentation/materials
- Cannot use Analog Devices name without explicit written permission
- CRITICAL: "The use of this software may or may not infringe the patent 
  rights of one or more patent holders. This license does not release you 
  from the requirement that you obtain separate licenses from these patent 
  holders to use this software."
- Requirement: "Use of the software either in source or binary form, must 
  be run on or directly connected to an Analog Devices Inc. component."
```

**Implications:**
- Users must be on hardware with Analog Devices components (AD9361 RFIC)
- Potential patent licensing required from ADI
- This is a restrictive requirement for standalone use

### 2.2 Etherbone Library (Apache License 2.0)

**License Type:** Apache License 2.0
**SPDX Identifier:** Apache-2.0
**Copyright:** Copyright (c) 2020-2025 LiteX-Hub community
**Files:**
- /home/user/litex_m2sdr/litex_m2sdr/software/user/libliteeth/etherbone.c
- /home/user/litex_m2sdr/litex_m2sdr/software/user/libliteeth/etherbone.h

**Key Terms:**
- Permits commercial use, modification, distribution
- Requires license and copyright notice
- Provides explicit patent grants from contributors
- Includes disclaimer of warranties
- Requires state changes in modifications

### 2.3 LiteEth UDP Helper (BSD 2-Clause)

**License Type:** BSD-2-Clause
**SPDX Identifier:** BSD-2-Clause
**Files:**
- /home/user/litex_m2sdr/litex_m2sdr/software/user/libliteeth/liteeth_udp.c
- /home/user/litex_m2sdr/litex_m2sdr/software/user/libliteeth/liteeth_udp.h

**Terms:** Standard BSD 2-Clause (same as project license)

### 2.4 LiteSATA Block Driver (GPL 2.0)

**License Type:** GPL v2.0
**SPDX Identifier:** GPL-2.0
**Files:**
- /home/user/litex_m2sdr/litex_m2sdr/software/kernel/litesata.c

**Key Terms:**
- GPL-2.0 required for kernel block layer interface
- Must be distributed with source code
- Derivative works must use GPL-2.0
- Does NOT affect overall project license (kernel-specific)

**Justification:**
The litesata.c file interfaces with Linux kernel block layer (GPL-2.0 compatible kernel code), hence requires GPL-2.0 license. This is standard practice for Linux kernel modules.

### 2.5 Framework Dependencies

**LiteX Framework**
- License: BSD 2-Clause
- Repository: https://github.com/enjoy-digital/litex
- Used for: HDL generation, SoC infrastructure

**LitePCIe**
- License: BSD 2-Clause
- Repository: https://github.com/enjoy-digital/litepcie
- Used for: PCIe interface, DMA operations

**LiteEth**
- License: BSD 2-Clause
- Repository: https://github.com/enjoy-digital/liteeth
- Used for: Ethernet interface

**LiteSATA**
- License: GPL-2.0 (for kernel block driver)
- Used for: SATA storage interface

**LiteScope**
- License: BSD 2-Clause
- Used for: Logic analyzer functionality

**SoapySDR**
- License: Boost Software License 1.0
- External dependency (not bundled)
- Used for: SDR driver abstraction layer

---

## 3. EXPORT CONTROL CONSIDERATIONS

### 3.1 RF/SDR Technology Export Controls

**CRITICAL ASSESSMENT:**

The LiteX M2SDR project involves RF/SDR technology with potential export control implications:

**Potential Export Control Categories:**
1. **EAR (Export Administration Regulations) - U.S. Department of Commerce**
   - Category: Software for RF equipment
   - Potential ECN: Part 740.17 (Encryption/RF Exception)
   - The AD9361 RFIC and gateware may fall under EAR controls
   - Frequency coverage extends across restricted bands

2. **ITAR (International Traffic in Arms Regulations)**
   - May apply to FPGA firmware if considered "technical data"
   - RF subsystem documentation could be controlled

3. **EU Dual-Use Export Controls**
   - RF equipment/software may require licenses
   - Especially for non-EU destinations

**Risk Areas in This Project:**
- AD9361 RFIC operates across multiple frequency bands
- 61.44 MSPS (122.88 MSPS oversampling) capability
- PCIe Gen2 x4 high-bandwidth interface
- Open-source nature may not trigger controls
- Frequency ranges: SDR typically operates across restricted RF bands

**Current Status:**
NO explicit export control notices found in repository.

**Recommendations:**
- Users should verify compliance before exporting hardware/software
- Particularly important for international distribution
- Export controls vary by jurisdiction, frequency range, and use case
- Consider consulting legal counsel for cross-border distribution

### 3.2 FPGA Vendor Restrictions

**Xilinx/AMD FPGA Constraints:**
- Hardware uses Xilinx Artix-7 XC7A200T
- Xilinx tools have their own export restrictions
- Design files (bitstream) may have restrictions depending on use
- No explicit vendor restrictions noted in project

---

## 4. PATENT ISSUES

### 4.1 AD9361 Patents

**CRITICAL CLAUSE IN AD9361 LICENSE:**

From AD9361 header file:
```
"The use of this software may or may not infringe the patent rights 
of one or more patent holders. This license does not release you 
from the requirement that you obtain separate licenses from these 
patent holders to use this software."
```

**Implications:**
- Users may need separate patent licenses from Analog Devices
- AD9361 RF circuits may be patent-protected
- Implies existing AD9361-related patents not disclosed
- No cross-license granted from this project

### 4.2 LiteX Framework Patents

**Assessment:** None known
- LiteX framework released under BSD 2-Clause
- No patent restrictions noted
- Open-source FPGA design methodology

### 4.3 FPGA Implementation Patents

**Risk Assessment:**
- FPGA designs inherently involve complex logic
- Potential overlap with existing RF/DSP patents
- No patent grant in BSD 2-Clause license
- No indemnification provided

### 4.4 Software Patent Landscape

**Assessment:**
- SD/RF software is common/unpatented domain
- SoapySDR driver is standardized interface
- FM modulation/demodulation: expired patents or prior art
- DMA/PCIe logic: well-established prior art

---

## 5. TRADEMARK USAGE

### 5.1 Identified Trademarks

**Project-Owned:**
- "LiteX" - Enjoy-Digital project name (BSD licensed, trademark not explicitly addressed)
- "LiteX M2SDR" - Product name by Enjoy-Digital
- "Enjoy-Digital" - Company name/trademark

**Third-Party Marks:**
- "Xilinx" - Trademark of Xilinx/AMD
- "Artix-7" - Trademark of Xilinx/AMD
- "AD9361" - Trademark of Analog Devices
- "M.2" - Industry standard connector type (no single owner)
- "PCIe/PCI Express" - Trademark of PCI-SIG
- "GNU Radio" - Trademark of Free Software Foundation
- "GQRX" - Third-party SDR software
- "Ubuntu" - Canonical Ltd trademark (mentioned in OrangePi docs)
- "Rockchip" - Trademark mentioned in platform docs

**Trademark Notices Found:**
- OrangePi documentation includes proper trademark disclaimers
- README references Xilinx, AD9361 by name (appropriate usage)
- No trademark licensing issues identified

### 5.2 Proper Trademark Usage

**Assessment:** COMPLIANT
- Uses product names descriptively
- No false endorsement claims
- Proper attribution to manufacturers
- References to third-party trademarks appropriately noted

---

## 6. CONTRIBUTION GUIDELINES

### 6.1 Explicit Contribution Policy

**Current Status:** No formal CONTRIBUTING.md file found

**Contribution References Found:**

From multiple README files:
```
"We welcome feedback and contributions! If you find any issues or 
wish to add improvements, please open an issue or pull request on 
the [litex_m2sdr](https://github.com/enjoy-digital/litex_m2sdr) 
repository."
```

**Contribution Process:**
- Issues and pull requests via GitHub
- No Contributor License Agreement (CLA) requirement documented
- No Developer Certificate of Origin (DCO) requirement documented
- Implied: contributions should maintain BSD 2-Clause license compatibility

### 6.2 Missing Documentation

**Gaps:**
- No CONTRIBUTING.md file with explicit guidelines
- No CLA/DCO requirements stated
- No copyright assignment policy defined
- No code review process documented
- No release/versioning policy defined

**Recommendations:**
- Create CONTRIBUTING.md file
- Specify contribution process expectations
- Define license requirements for contributions
- Consider DCO or CLA if needed
- Document maintainer contact information

### 6.3 Existing Contribution Example

**Sylvain Munaut Contribution:**
- File: test/test_pcie_ltssm.py
- Copyright: (c) 2022 Sylvain Munaut
- License: BSD-2-Clause
- Shows external contributions are accepted and preserved with original attribution

---

## 7. LEGAL COMPLIANCE ASSESSMENT

### 7.1 Open-Source Compliance

**Overall Assessment:** GOOD with minor gaps

**Strengths:**
- ✓ Clear primary license (BSD 2-Clause)
- ✓ SPDX headers in most source files
- ✓ All third-party licenses identified
- ✓ Copyright notices preserved
- ✓ Permissive licenses minimize compatibility issues
- ✓ Ad-hoc contribution acceptance with attribution

**Weaknesses:**
- ✗ No formal contribution guidelines document
- ✗ No CLA/DCO requirement (may cause issues)
- ✗ Export control implications not addressed
- ✗ Patent disclaimer not prominent in main LICENSE
- ✗ No COPYING file or detailed license references
- ✗ Missing third-party license consolidation

### 7.2 License Compatibility

**Analysis:**

**License Mix:**
1. BSD 2-Clause (primary) - Permissive
2. Apache-2.0 (Etherbone) - Permissive
3. GPL-2.0 (Kernel driver) - Copyleft (kernel-specific)

**Compatibility Assessment:**
- ✓ BSD 2-Clause and Apache-2.0 are compatible
- ✓ GPL-2.0 for kernel-only code (isolated in kernel/)
- ✓ No license conflicts in gateware or user-space code
- ✓ GPL-2.0 component doesn't affect overall distribution

**Copyleft Risk:** MINIMAL
- GPL-2.0 only applies to kernel module (litesata.c)
- User-space code remains BSD-licensed
- No GPL contamination of proprietary derivatives

### 7.3 Derivative Work Obligations

**For BSD 2-Clause Components:**
- Must include license notice in distributions
- Must preserve copyright notices
- Can be included in proprietary products
- No source code distribution requirement

**For Apache-2.0 Components:**
- Must include license notice
- Must provide copy of Apache 2.0 license
- Must state changes to original code
- Patent grant provided by contributors

**For GPL-2.0 Components:**
- Only applies to Linux kernel modules
- Must be distributed with source code
- Derivative works must use GPL-2.0
- Does not require entire project to be GPL

### 7.4 Commercial Use

**Assessment:** PERMITTED with conditions

**Allowed:**
- Commercial use of BSD-2-Clause components
- Commercial use of Apache-2.0 components
- Commercial hardware/software products incorporating this project
- Closed-source derivatives (for non-GPL portions)

**Restrictions:**
- Must retain license notices
- Must include copyright notices
- Must comply with AD9361 patent clause
- Must not infringe third-party IP
- Must comply with export control regulations

### 7.5 Risk Areas

**HIGH RISK:**
1. **AD9361 Patent Clause**
   - "May require separate patent licenses"
   - Potentially restricts commercial use
   - Lack of clarity on which patents

2. **Export Control**
   - RF/SDR technology may require export licenses
   - No compliance guidance provided
   - User responsibility to verify

3. **No Indemnification**
   - No patent indemnity from Enjoy-Digital
   - No liability limitation for patent infringement
   - Users bear all IP risk

**MEDIUM RISK:**
1. **No Formal Contribution Policy**
   - Could lead to disputes over contributions
   - CLA/DCO absence may cause issues
   - Contributor copyright assignments undefined

2. **Trademark Usage**
   - Third-party trademarks used (Xilinx, Analog Devices)
   - Reliance on trademark fair use
   - Risk if misuse of partner brands

**LOW RISK:**
1. **License Compliance**
   - Open-source licenses well-understood
   - Proper attribution in place
   - No obvious compliance gaps

2. **Technical Debt**
   - License headers mostly complete
   - SPDX identifiers used
   - Clean license trail

---

## 8. SPECIFIC COMPLIANCE REQUIREMENTS

### 8.1 BSD 2-Clause Compliance Checklist

For binary distributions:
- [ ] Include copy of LICENSE file
- [ ] Include copyright notice
- [ ] Include disclaimer text
- [ ] Preserve notices in object code

For source distributions:
- [ ] Include LICENSE file
- [ ] Include all copyright notices
- [ ] Include SPDX headers in source files
- [ ] Maintain modification records

### 8.2 Apache 2.0 Compliance (Etherbone)

- [ ] Include Apache 2.0 license text
- [ ] Include copyright notice
- [ ] Document changes if modified
- [ ] Provide patent grant notice

### 8.3 GPL-2.0 Compliance (litesata.c)

For kernel module distribution:
- [ ] Provide source code for litesata.c
- [ ] Include GPL-2.0 license text
- [ ] Document any modifications
- [ ] Preserve copyright notices

### 8.4 AD9361 Compliance

- [ ] Run only on AD9361-equipped hardware
- [ ] Obtain separate patent licenses if required
- [ ] Cannot use Analog Devices name without permission
- [ ] Acknowledge patent risk

---

## 9. RECOMMENDATIONS

### 9.1 Immediate Actions

1. **Create CONTRIBUTING.md**
   - Define contribution process
   - Specify license requirements
   - Add code review guidelines
   - Include DCO/CLA decision

2. **Create THIRD_PARTY_LICENSES.md**
   - Consolidate all third-party license information
   - Include Apache-2.0, Etherbone details
   - Add AD9361 license full text
   - Include GPL-2.0 specifics

3. **Add EXPORT_CONTROL notice**
   - Warn about potential export restrictions
   - Recommend legal consultation
   - Reference EAR, ITAR considerations
   - Advise on jurisdiction-specific compliance

4. **Complete License Headers**
   - Add SPDX headers to remaining files
   - Verify all .c and .h files have headers
   - Update gateware (HDL) files

### 9.2 Medium-Term Improvements

1. **Formalize Contribution Policy**
   - Implement DCO (Developer Certificate of Origin)
   - Create PR review template
   - Define release process
   - Establish versioning scheme

2. **IP Audit**
   - Review for potential patent conflicts
   - Assess AD9361 patent coverage
   - Consider patent search for RF/DSP algorithms
   - Document IP clearance

3. **Documentation**
   - Create comprehensive IP/License FAQ
   - Document commercial use guidelines
   - Provide trademark usage guidelines
   - Create legal compliance checklist

### 9.3 Legal Structure

1. **Contributor License Agreement (Optional)**
   - If seeking institutional contributions
   - Protects project maintainers
   - Allows dual licensing if needed

2. **Code of Conduct**
   - Not license-related but complements policy
   - Useful for community building

3. **Security Policy**
   - Vulnerability disclosure process
   - Security patch procedures

---

## 10. LICENSES SUMMARY TABLE

| Component | License | SPDX ID | Risk | Notes |
|-----------|---------|---------|------|-------|
| LiteX M2SDR (main) | BSD 2-Clause | BSD-2-Clause | LOW | Primary license, well-defined |
| AD9361 Driver | Analog Devices BSD | None | HIGH | Patent clause, HW-dependent |
| Etherbone | Apache 2.0 | Apache-2.0 | LOW | Compatible, patent grant |
| LiteEth UDP | BSD 2-Clause | BSD-2-Clause | LOW | Standard license |
| LiteSATA (kernel) | GPL 2.0 | GPL-2.0 | LOW | Kernel-specific, isolated |
| LiteX Framework | BSD 2-Clause | BSD-2-Clause | LOW | External, verified |
| LitePCIe | BSD 2-Clause | BSD-2-Clause | LOW | External, verified |
| SoapySDR (ext) | Boost 1.0 | BSL-1.0 | LOW | External, optional |

---

## 11. CONCLUSION

**Overall License Compliance Grade: B+**

The LiteX M2SDR project maintains good open-source licensing practices with clear attribution and proper license headers. The use of permissive licenses (BSD 2-Clause, Apache 2.0) facilitates wide adoption.

**Critical Issues to Address:**
1. Export control implications for RF/SDR software
2. AD9361 patent licensing requirements
3. Formal contribution guidelines documentation

**Strengths:**
- Clear primary BSD 2-Clause license
- Proper third-party license attribution
- Minimal license conflicts
- Good SPDX compliance
- Accepts external contributions

**For Users:**
- Verify export control compliance before distribution
- Understand AD9361 patent restrictions
- Maintain BSD license notices in distributions
- Refer to manufacturer licenses for third-party components

**For Contributors:**
- Follow BSD 2-Clause license
- Maintain copyright/SPDX headers
- Document modifications
- Expect eventual DCO/contribution guidelines
