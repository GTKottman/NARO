# NARO, Inc. -- Single Source of Truth

> This file consolidates every known fact about Not A Real Organization (NARO) from the cybersecurity assessment report. Use it as a reference to keep content consistent across sessions and agents. All facts are sourced from the completed sections of `naro_report_overview.html`.

---

## Organization

- **Full name:** Not A Real Organization, Inc. (NARO)
- **Type:** Small business
- **Industry:** Not specified; processes sensitive customer information including credit card data
- **CEO:** William Donaldson III
- **Office Manager:** Karen (last name withheld)
- **External IT Consultant:** James (last name withheld)
- **Workforce:** Small (exact headcount not confirmed)
- **IT staffing:** No full-time internal IT department; IT operations managed by an external IT consultant
- **Prior incidents:** No known security breach or significant cyber incident prior to this assessment
- **Prior assessments:** None -- this is NARO's first formal cybersecurity assessment
- **Assessment firm:** Core Defend Consulting
- **Course context:** CS 3113 -- Principles of Cybersecurity (UTSA)
- **Report date:** 3/29/2026, Rough Draft v1.0
- **Triggering event:** AOTIR, Inc. (Another Organization That Isn't Real) suffered a ransomware attack in early 2026, taking operations offline for ~2 months

---

## Facilities

- **Location:** Single-floor leased suite in the CyberTower commercial office building (NARO is a tenant)
- **Suite size:** ~3,000 square feet
- **Building controls:** Lobby and elevator access managed by CyberTower landlord (out of scope)

### Suite layout

| Area | Description | Access Control | Notes |
|------|-------------|----------------|-------|
| Main entrance | Suite entry door | Proximity card reader (recognized standard) | All employees carry prox cards; visitors signed in and escorted |
| Reception area | Small area just inside entrance | Suite-level prox card | First area inside the suite |
| Open workspace | General staff area | Suite-level prox card | Contains shared network printer/copier |
| Conference room | Meeting space | Suite-level prox card | Common area |
| Break room | Employee break area | Suite-level prox card | Common area |
| Executive offices | CEO and key personnel | Standard interior door locks | No electronic access control observed |
| Server closet | Dedicated closet | Proximity card (restricted to IT consultant + management) | Houses server, network rack, switch, firewall, backup media |
| Labs area | Separate enclosed space | PIN-only keypad [W-PHY-002] | Separate from main office area |

### After-hours security

- Suite entrance restricted by proximity card system
- Labs area PIN-protected at all times
- Building-level after-hours controls managed by landlord
- No independent NARO alarm system confirmed
- No surveillance camera system confirmed

---

## Network Infrastructure

### Hardware assets

| Asset | Quantity | Owner | OS/Platform | Notes |
|-------|----------|-------|-------------|-------|
| User workstations | ~10 (desktops + laptops) | External IT consultant | Windows (version not confirmed) | Antivirus installed; laptops support remote wipe |
| Servers | 1 | External IT consultant | Windows Server (version not confirmed) | File/application server |
| Network devices | ~3 | External IT consultant | Make/model not confirmed | Firewall/router, managed switch, wireless AP |
| Printers/copiers | 1 | External IT consultant | Make/model not confirmed | Network-connected, in open workspace |

### Network topology

- **Architecture:** Flat network with no segmentation between general workstations, servers, and labs equipment [W-NET-001]
- **Exception:** Dedicated VLAN for accounting department
- **Firewall/router:** Perimeter device at network edge; make, model, and ruleset not confirmed; managed by IT consultant
- **Managed switch:** Present; connects internal devices
- **Wireless AP:** At least one; broadcasts two SSIDs:
  - Corporate SSID (connects to internal network)
  - Guest SSID (no password required [O-NET-001]; isolation from business network not confirmed)

### Security tools

- **Antivirus:** Installed on workstations and server; product name not confirmed; auto-updates appear enabled; compliance not independently verified
- **Centralized logging:** Deployed to monitor network activity [S-MON-001]
- **Intrusion detection:** Tools deployed [S-MON-001]
- **Patch management:** No formal process or schedule; ad hoc by IT consultant; no patch log [W-PAT-010]
- **Software inventory:** None maintained [W-INV-001]
- **Hardware asset register:** None provided to assessment team

---

## Remote Access and Cloud Services

### Remote access

- Employees can work remotely (confirmed)
- Specific remote access method not confirmed (VPN, RDP, or cloud portal)
- No MFA required for any remote access [W-MFA-009]
- All remote authentication relies on username + password only

### Cloud/SaaS services

| Service | Provider | MFA | Notes |
|---------|----------|-----|-------|
| Cloud email | Not confirmed | Not enabled | Routine business communication |
| Cloud file storage | Not confirmed | Not enabled | Document storage and sharing |
| Payment/accounting | Not confirmed | Not enabled | Processes credit card data; on-site access via accounting VLAN |
| IT remote management | External IT consultant tooling | Not confirmed | RMM for monitoring, patching, remote wipe |

### BYOD

- Personal device use for work appears permitted (scope references it)
- No formal BYOD policy provided to assessment team
- No MDM solution for personal devices confirmed
- IT consultant remote wipe applies to company-owned laptops only (confirmation for personal devices lacking)

### External IT consultant

- Manages all IT infrastructure (server, network devices, workstations, cloud accounts)
- Has administrative access to all systems
- Remote monitoring and management (RMM) capabilities
- Can remotely wipe company laptops [S-RMT-004]
- Can deploy patches remotely
- Consultant's own internal infrastructure, policies, and staffing are out of scope

---

## People and Policies

### Password policy

- Minimum length: 8 characters [W-PWD-007]
- Complexity rules exist
- Password change frequency: Once per year [W-PWD-007]
- Conflicting statements about password expiration from CEO vs. IT consultant (not resolved before report submission)

### Access management

- Individual user accounts set up for employees
- Role-based access controls inconsistent; some privileged accounts lack clearly defined restrictions [W-ACC-002]
- Account disablement/removal procedures not confirmed

### Training

- Security awareness training programs exist
- Effectiveness depends on continued reinforcement and testing [O-TRN-001]
- Completion rates and test results not provided

### Documentation

- Some security documentation exists but may benefit from consolidation [O-DOC-006]
- Policies, inventory, and response plans infrequently updated [O-POL-001]
- Not all policies available in written/formalized form at time of assessment

### Interview and Meeting Log

| Date | Participant | Role | Topics Discussed |
|------|------------|------|-----------------|
| 3/10/2026 | William Donaldson III | CEO | Business context and assessment motivation; organizational structure and staffing; employee access and permissions; password policies; security awareness training; prior incidents; business continuity priorities |
| 3/10/2026 | Karen | Office Manager | Day-to-day office operations; visitor sign-in and escort procedures; physical access controls (proximity cards, PIN keypad); suite layout and equipment areas; after-hours access; labs area usage |
| 3/12/2026 | James | External IT Consultant | Network architecture and segmentation; server and workstation management; backup procedures (local and off-site); patch management; antivirus and endpoint protection; remote access and cloud services; MFA status; remote monitoring and wipe capabilities |

### Visitor management

- Visitors required to be escorted while on-site [S-IDT-001]
- Visitor sign-in process in place

---

## Backup and Recovery

- **On-site backups:** Stored in server closet on backup media; NOT encrypted [W-ENC-001]
- **Off-site backups:** Maintained (details not confirmed) [S-BKP-005]
- **Recovery capability:** NARO has successfully restored data from backups multiple times
- **Recovery concerns:** Relies on older spare systems; informal processes; not fully standardized [O-REC-004]
- **Formal DR plan:** Not confirmed

---

## Assessment Findings Summary

### Weaknesses (Section 6.1)

| ID | Severity | Title |
|----|----------|-------|
| W-MFA-009 | High | No Multi-Factor Authentication Required |
| W-ENC-001 | High | On-Site Backups Not Encrypted |
| W-NET-001 | High | Limited or No Network Segmentation |
| W-PWD-007 | High | Weak Password Policy |
| W-PAT-010 | Moderate | Unstructured Patch Management Process |
| W-INV-001 | Moderate | No Software Inventory Maintained |
| W-ACC-002 | Moderate | Inconsistent User Account Access Management |
| W-AUD-008 | Moderate | No Regular Internal Security Audits |
| W-PHY-002 | Moderate | PIN-Only Access Control for Labs Area |

### Strengths (Section 6.2)

| ID | Title |
|----|-------|
| S-BKP-005 | Backup copies kept locally and off-site |
| S-IDT-001 | Adequate employee and visitor identification policies |
| S-PHY-001 | Proximity card access control with recognized standard |
| S-MON-001 | Centralized logging and intrusion detection |
| S-RMT-004 | Remote monitoring and wipe capability for laptops |

### Observations (Section 6.3)

| ID | Title |
|----|-------|
| O-DOC-006 | Security Documentation May Benefit from Consolidation |
| O-POL-001 | Policies, Inventory, and Response Plans Infrequently Updated |
| O-TRN-001 | Security Awareness Training Effectiveness Depends on Reinforcement |
| O-REC-004 | Backup Recovery Procedures Not Fully Standardized |
| O-NET-001 | Guest Wireless Network Requires No Password |

---

## Scope Boundaries

### In scope

- People, processes, technology assets, and facilities associated with NARO operations
- Identity and access management policies
- Communication and network security (including remote access, WFH, BYOD)
- Cybersecurity training programs
- Data collection, storage, retention, and destruction
- Physical security
- Continuity of operations, disaster recovery, data backups
- Technical vulnerabilities

### Out of scope

- CyberTower building internal security controls (lobby, elevators, stairwells, common areas)
- External IT consultant's own internal infrastructure, policies, staffing
- Internal security controls of third-party cloud/SaaS providers
- Active penetration testing, vulnerability scanning, or exploitation of production systems

### Limitations

- First formal assessment; no historical baseline
- Some production systems could not be taken offline for testing
- Some information from NARO personnel was incomplete or contradictory
- Not all policies available in written form
- Fixed timeframe limited depth of technical validations
