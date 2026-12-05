# Cybersecurity and Cloud Projects

A curated portfolio of cloud infrastructure, Linux administration, defensive security, threat intelligence, and vulnerability assessment projects.

Each project highlights the work completed, my role, the tools applied, and the outcome produced.

---

## Featured Projects

### 1. PrestaShop Deployment and Security Assessment on AWS

#### What It Was

Deployed the PrestaShop e-commerce platform on Amazon EC2 and connected it to a MySQL database hosted on Amazon RDS.

Separated the public-facing application from the database and controlled access with AWS security groups.

> **Deployment status:** Decommissioned the AWS environment after completing the project. Preserved the configuration, screenshots, troubleshooting steps, security controls, and test results in the project documentation.

#### My Role

- Launched and configured Amazon EC2 and RDS resources
- Installed Apache, PHP, MySQL extensions, and PrestaShop
- Connected PrestaShop to the RDS database
- Restricted SSH access to an approved IP address
- Blocked direct public access to the database
- Allowed MySQL traffic only from the EC2 security group
- Resolved PHP extension and Apache rewrite errors
- Corrected package-selection and application-routing problems
- Intercepted HTTP requests with Burp Suite
- Tested controlled SQL injection and cross-site scripting scenarios
- Documented the architecture, controls, errors, and resolutions

#### Tools

`Amazon EC2` `Amazon RDS` `AWS VPC` `Security Groups` `Ubuntu` `Apache` `PHP` `MySQL` `SSH` `SCP` `PrestaShop` `Burp Suite`

#### Outcome

Delivered a working cloud-hosted application with a separate database layer, restricted administrative access, and documented security controls.

[View Project](./02-PrestaShop-Deployment/)

---

### 2. Cowrie SSH Honeypot and Attack Analysis

#### What It Was

Deployed a Cowrie SSH honeypot in a controlled Docker environment to capture and investigate simulated authentication attacks.

#### My Role

- Deployed Cowrie with Docker
- Configured the honeypot to record SSH activity
- Generated controlled authentication attempts
- Reviewed session and authentication logs
- Captured network traffic with Wireshark
- Correlated log timestamps with network packets
- Identified indicators from the simulated activity
- Recorded the investigation in an incident reportefensive controls from the evidence

#### Tools

`Cowrie` `Docker` `Linux` `SSH` `Wireshark` `Log Analysis` `Packet Analysis` `Incident Reporting`

#### Outcome

Captured simulated SSH attack activity, traced the activity across logs and network packets, and converted the evidence into a structured incident report.

[View_Project](./03-cowrie-ssh-honeypot-lab/).

---

### 3. Cyber Threat Intelligence Assessment

#### What It Was

Assessed cyber threats affecting Desert Oil, a simulated oil and gas organization operating in Saudi Arabia.

Focused the assessment on threats relevant to the organization’s sector, location, operations, and technology exposure.

#### My Role

- Collected intelligence from OpenCTI and AlienVault OTX
- Reviewed CISA advisories and industry reports
- Identified threats targeting the oil and gas sector
- Examined relevant tactics, techniques, and procedures
- Mapped adversary behavior to MITRE ATT&CK
- Evaluated potential effects on business operations
- Prioritized defensive actions from the findings
- Presented the analysis in a threat intelligence report

#### Tools and Frameworks

`OpenCTI` `AlienVault OTX` `MITRE ATT&CK` `CISA Advisories` `Threat Research` `Risk Analysis`

#### Outcome

Connected sector-specific threats to attack techniques, operational risks, and defensive priorities.

Converted intelligence from multiple sources into a focused assessment with actionable recommendations.

[View_Project](./04-Cyber-Threat-Intelligence/).

---

## Supporting Project

### Vulnerability Assessment and Exploitation Lab

#### What It Was

Assessed an intentionally vulnerable host and the Damn Vulnerable Web Application within an authorized lab environment.

#### My Role

- Scanned the target with Nmap
- Enumerated open ports and running services
- Compared service versions with known vulnerabilities
- Selected findings for controlled validation
- Demonstrated the impact of a vulnerable service with Metasploit
- Tested DVWA for SQL injection
- Collected evidence from validated findings
- Assessed the technical impact
- Recommended patches, access restrictions, and configuration changes

#### Tools

`Nmap` `Metasploit` `DVWA` `Linux` `Service Enumeration` `SQL Injection`

#### Outcome

Validated exploitable weaknesses, documented their impact, and linked each finding to remediation actions.

[View_Project](./01-Vunlnerability-Scan-Exploit/).

---

## Responsible Use

Conducted all attack simulations, vulnerability tests, and exploitation activities within controlled and authorized lab environments.

---

## Connect

[LinkedIn](https://www.linkedin.com/in/matthew-chukwuorji)
