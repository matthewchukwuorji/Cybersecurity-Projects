# SSH Authentication Attack Analysis Using Cowrie

## Overview

Deployed a Cowrie SSH honeypot in Docker, scanned the exposed service from Kali Linux, submitted test credentials, and correlated the captured authentication event with Wireshark network traffic.

## Lab Environment

| Component | Role |
|---|---|
| pfSense | Segmented network traffic |
| Kali Linux | Generated reconnaissance and SSH activity |
| Ubuntu Server | Hosted Docker and Cowrie |
| Cowrie | Emulated SSH and recorded session activity |
| Nmap | Identified the exposed service |
| Wireshark | Captured network traffic |

### Network Configuration

| System | Address |
|---|---|
| Kali Linux | `192.168.10.12` |
| Ubuntu Server | `192.168.10.14` |
| Cowrie SSH service | TCP `2222` |

## My Role

- Configured the segmented lab network
- Deployed Cowrie in Docker
- Published the SSH service on TCP port `2222`
- Scanned the target with Nmap
- Initiated the SSH connection
- Submitted synthetic credentials
- Reviewed Cowrie authentication logs
- Captured the session with Wireshark
- Correlated log and packet evidence
- Documented the findings and recommended controls

## Tools

`Cowrie` `Docker` `Ubuntu Server` `Kali Linux` `pfSense` `Nmap` `SSH` `Wireshark`

---

## 1. Honeypot Deployment

Installed Docker and downloaded the Cowrie image:

```bash
sudo apt update
sudo apt install docker.io -y
sudo docker pull cowrie/cowrie
```

Created the container and mapped Cowrie to TCP port `2222`:

```bash
sudo docker run -d \
  --name cowrie \
  -p 2222:2222 \
  cowrie/cowrie
```

Verified the container:

```bash
sudo docker ps
```

[![Cowrie container deployment](Screenshots/cowrie.png)](Screenshots/cowrie.png)

---

## 2. Reconnaissance

Scanned the exposed port from Kali Linux:

```bash
nmap -A -p 2222 192.168.10.14
```

Nmap identified TCP port `2222` as open and detected the SSH service.

[![Nmap service scan](Screenshots/nmap.png)](Screenshots/nmap.png)

---

## 3. SSH Authentication Test

Connected to the honeypot:

```bash
ssh root@192.168.10.14 -p 2222
```

Submitted synthetic credentials:

```text
Username: root
Password: 567890
```

Cowrie accepted the credentials through its emulated SSH environment and recorded the session.

[![SSH authentication session](Screenshots/ssh.png)](Screenshots/ssh.png)

---

## 4. Log Analysis

Filtered the Cowrie container output:

```bash
sudo docker logs cowrie | grep "login"
```

Retrieved the authentication event:

```text
login attempt [b'root'/b'567890'] succeeded
```

| Field | Observation |
|---|---|
| Source IP | `192.168.10.12` |
| Destination IP | `192.168.10.14` |
| Destination port | TCP `2222` |
| Username | `root` |
| Result | Cowrie emulated a successful login |

[![Cowrie authentication log](Screenshots/cowrie_log.png)](Screenshots/cowrie_log.png)

---

## 5. Network Traffic Analysis

Applied the following Wireshark display filter:

```text
tcp.port == 2222
```

The packet capture showed:

- TCP three-way handshake
- Traffic between the source and honeypot
- SSH protocol negotiation
- Communication over TCP port `2222`

[Wireshark capturedots/wireshark.png](Screenshots/wireshark.png)

[Pcap_File](Screenshots/cowrie_attack.pcapng)

---

## Findings

| ID | Finding | Evidence |
|---|---|---|
| CH-01 | Detected the SSH service on TCP `2222` | Nmap scan |
| CH-02 | Captured the submitted username and password | Cowrie log |
| CH-03 | Recorded the emulated SSH session | Cowrie session |
| CH-04 | Confirmed communication between the source and honeypot | Wireshark capture |

> This project simulated one SSH authentication attempt, not an automated brute-force campaign.

---

## Recommended Controls

- Disable direct root login with `PermitRootLogin no`
- Disable password authentication with `PasswordAuthentication no`
- Require SSH public-key authentication
- Restrict SSH access through pfSense or a host firewall
- Limit administrative access to approved networks or a VPN
- Deploy Fail2Ban to block repeated failed attempts
- Forward SSH logs to Microsoft Sentinel, Splunk, or Elastic Security
- Alert on repeated failures and root-login attempts
- Patch OpenSSH and the host operating system
- Isolate honeypots from production systems

---

## Outcome

Deployed an SSH honeypot, detected the exposed service, captured a controlled authentication attempt, correlated host and network evidence, and produced defensive recommendations from the findings.

---

## Responsible Use

Conducted all activity within an authorized lab using synthetic credentials.

---
