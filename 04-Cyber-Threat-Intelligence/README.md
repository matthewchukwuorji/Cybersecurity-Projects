# Cyber Threat Intelligence Assessment: Desert Oil

## Overview

Assessed cyber threats affecting Desert Oil, a simulated oil and gas organization headquartered in Saudi Arabia.

Analyzed sector, regional, vulnerability, and operational technology intelligence through OpenCTI, AlienVault OTX, MITRE ATT&CK, and CISA advisories. Converted the findings into prioritized risks and defensive actions.

## Assessment Scope

- Oil and gas sector threats
- Saudi Arabian threat activity
- Internet-facing infrastructure
- Credential-based attacks
- Operational technology exposure
- Third-party and supply-chain risk

## My Role

- Collected intelligence from OpenCTI and AlienVault OTX
- Reviewed CISA advisories and industry reporting
- Identified actors relevant to the energy sector and Saudi Arabia
- Mapped adversary behavior to MITRE ATT&CK
- Evaluated vulnerabilities associated with remote-access infrastructure
- Applied the Diamond Model and Cyber Kill Chain
- Assessed operational and business impact
- Prioritized defensive controls

## Tools and Frameworks

`OpenCTI` `AlienVault OTX` `MITRE ATT&CK` `CISA Advisories`  
`Diamond Model` `Cyber Kill Chain` `CVSS` `Threat Intelligence Analysis`

---

## Threat Landscape

Prioritized four actors based on sector targeting, regional relevance, documented behavior, and exposure to energy infrastructure.

| Threat actor | Relevance | Primary attack paths |
|---|---|---|
| OilRig / APT34 | Targets energy, government, chemical, financial, and telecommunications organizations | Phishing, credential theft, fake portals, web shells |
| MuddyWater | Targets government, telecommunications, finance, defense, and oil and gas | Malicious documents, password spraying, PowerShell, public-facing application exploitation |
| Fox Kitten | Targets oil and gas, telecommunications, aviation, government, and IT | VPN exploitation, remote-access compromise, credential harvesting |
| HEXANE | Targets oil and gas, telecommunications, aviation, and internet service providers | Phishing, compromised accounts, DNS tunneling, scheduled tasks |

### Sector Evidence

![OpenCTI oil and gas sector threat landscape](Screenshots/sector_threat_landscape.png)

### Regional Evidence

![OpenCTI Saudi Arabian threat landscape](Screenshots/national_threat_landscape.png)

---

## Priority Attack Patterns

### Phishing and Credential Theft

OilRig, MuddyWater, and HEXANE use malicious attachments, links, fraudulent portals, password spraying, or compromised accounts to obtain access.

### Internet-Facing Infrastructure Exploitation

MuddyWater and Fox Kitten exploit exposed applications, VPN appliances, and remote-access services.

### Post-Compromise Activity

The prioritized actors use PowerShell, credential dumping, scheduled tasks, registry changes, web shells, remote desktop access, and DNS-based command-and-control channels.

---

## MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|---|---|---|
| Initial Access | Spearphishing Attachment | `T1566.001` |
| Initial Access | Spearphishing Link | `T1566.002` |
| Initial Access | Exploit Public-Facing Application | `T1190` |
| Initial Access | Valid Accounts | `T1078` |
| Initial Access | External Remote Services | `T1133` |
| Execution | PowerShell | `T1059.001` |
| Persistence | Scheduled Task/Job | `T1053.005` |
| Persistence | Registry Run Keys/Startup Folder | `T1547.001` |
| Persistence | Web Shell | `T1505.003` |
| Credential Access | OS Credential Dumping | `T1003` |
| Credential Access | Password Spraying | `T1110.003` |
| Command and Control | Web Protocols | `T1071.001` |
| Command and Control | DNS | `T1071.004` |
| Exfiltration | Exfiltration to Cloud Storage | `T1567.002` |

---

## Vulnerability Analysis

Identified four remote-access vulnerabilities associated with Fox Kitten activity. These vulnerabilities affect technologies that organizations use to provide external connectivity.

| CVE | Product | CVSS | Security impact |
|---|---|---:|---|
| `CVE-2019-11510` | Pulse Secure Connect | 10.0 | Enables unauthorized access to sensitive VPN data |
| `CVE-2018-13379` | Fortinet FortiOS SSL VPN | 9.8 | Exposes sensitive files through path traversal |
| `CVE-2019-1579` | Palo Alto GlobalProtect | 9.8 | Enables unauthenticated remote code execution |
| `CVE-2019-19781` | Citrix ADC / NetScaler Gateway | 9.8 | Enables directory traversal and code execution |

### Vulnerability Evidence

![OpenCTI vulnerability analysis](Screenshots/vulnerability_analysis.png)

---

## National Threat Priorities

### MuddyWater

Prioritized MuddyWater because of its regional activity and targeting of government, telecommunications, finance, defense, and oil and gas organizations.

Mapped its activity to:

- Spearphishing attachments
- Public-facing application exploitation
- Password spraying
- PowerShell execution
- Remote Desktop Protocol
- Credential dumping
- Cloud-storage exfiltration

![OpenCTI MuddyWater intelligence](Screenshots/muddywater.png)

### HEXANE

Prioritized HEXANE because of its focus on oil and gas, telecommunications, aviation, and regional targets.

Mapped its activity to:

- Phishing
- Valid account abuse
- Registry persistence
- Scheduled tasks
- WMI event subscriptions
- Credential dumping
- Cloud-storage exfiltration

![OpenCTI HEXANE intelligence](Screenshots/hexane.png)

---

## Operational Technology Threat

Assessed CyberAv3ngers as an OT-relevant threat because of its attacks against exposed industrial infrastructure, default credentials, Unitronics programmable logic controllers, and fuel-management systems.

Although the assessment found no evidence that CyberAv3ngers directly targeted Desert Oil, the group’s behavior demonstrates how exposed devices, weak credentials, and poor IT/OT segmentation could disrupt energy operations.

![OpenCTI CyberAv3ngers intelligence](Screenshots/cyberavengers.png)

---

## Cross-Sector Analysis

Reviewed government, finance, and technology victim profiles to identify attack paths that could affect Desert Oil through shared services, vendors, or trusted relationships.

| Sector | Lead threat | Relevant exposure |
|---|---|---|
| Government | CL-CRI-1171 | Phishing, malware delivery, cookie theft, browser compromise |
| Finance | Cerberus | Credential theft, input capture, SMS interception, remote control |
| Technology | PolinRider | Supply-chain compromise, token theft, cloud abuse, browser credential theft |

### Government Evidence

![Government-sector threat analysis](Screenshots/government.png)

### Finance Evidence

![Cerberus threat analysis](Screenshots/cerberus.png)

### Technology Evidence

![Technology-sector threat analysis](Screenshots/technology.png)

---

## Key Findings

1. **Phishing and credential theft create the most consistent initial-access risk.**
2. **Exposed VPNs and public-facing applications provide high-impact entry points.**
3. **Third-party and technology-sector compromise can create indirect access paths.**
4. **Internet-exposed OT devices can enable operational disruption.**
5. **Credential dumping, scheduled tasks, web shells, and cloud exfiltration support continued access after compromise.**
6. **Destructive energy-sector incidents demonstrate potential production and business-service impact.**

### Industry Alert Evidence

![Energy-sector threat alert](Screenshots/industry_alert.png)

---

## Business Impact

| Risk | Potential effect |
|---|---|
| Operational disruption | Interrupts production or forces manual operations |
| Business-system downtime | Disables services through destructive Recommended Actions

### 1. Protect Identities

- Enforce phishing-resistant MFA for privileged, remote-access, and third-party accounts
- Disable dormant accounts
- Monitor password spraying and impossible-travel events
- Separate administrative accounts from standard user accounts

### 2. Secure Internet-Facing Assets

- Maintain an inventory of public IP addresses, domains, VPNs, and remote-access services
- Prioritize remediation of known exploited and critical vulnerabilities
- Remove unsupported services
- Restrict management interfaces to approved networks or VPN access

### 3. Protect Operational Technology

- Remove direct internet exposure from PLCs and industrial devices
- Replace default credentials
- Segment IT and OT networks
- Restrict remote access through controlled jump hosts
- Monitor changes to industrial controllers and engineering workstations

### 4. Detect Priority Techniques

- Alert on password spraying and unusual valid-account use
- Monitor suspicious PowerShell execution
- Detect new scheduled tasks, registry persistence, and web shells
- Inspect unusual DNS traffic and cloud-storage uploads
- Correlate VPN, identity, endpoint, and firewall logs

### 5. Reduce Third-Party Risk

- Require MFA and least-privilege access for vendors
- Review vendor access regularly
- Restrict supplier connections by system and time
- Include incident-notification requirements in service agreements

---

## Outcome

Prioritized energy-sector and regional threats, mapped their behavior to MITRE ATT&CK, connected remote-access vulnerabilities to likely attack paths, assessed OT and third-party exposure, and translated the intelligence into defensive actions for Desert Oil.

---

## Responsible Use

Used Desert Oil as a simulated organization. Conducted no scanning, exploitation, or testing against a real company or production system.

---

../README.md
