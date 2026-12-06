# SSH Authentication Attack Analysis Using Cowrie

## Project Overview

Deployed a Cowrie SSH honeypot in Docker on an Ubuntu server, simulated an unauthorized SSH authentication attempt from Kali Linux, captured the activity, and correlated Cowrie logs with Wireshark network traffic.

Conducted all scanning and authentication activity within an isolated, authorized lab environment.

---

## Objectives

- Deploy an SSH honeypot with Docker
- Identify the exposed service with Nmap
- Simulate an unauthorized SSH authentication attempt
- Capture submitted credentials with Cowrie
- Analyze the network session with Wireshark
- Correlate reconnaissance, authentication, and packet evidence
- Document the activity as an incident investigation

---

## Lab Environment

| Component | Role |
|---|---|
| pfSense | Segmented lab traffic |
| Kali Linux | Generated reconnaissance and SSH activity |
| Ubuntu Server | Hosted Docker and Cowrie |
| Cowrie | Emulated the SSH service and recorded activity |
| Docker | Isolated the honeypot service |
| Nmap | Identified the exposed SSH service |
| Wireshark | Captured and analyzed network traffic |

### Network Configuration

| System | Address | Function |
|---|---|---|
| Kali Linux | `192.168.10.12` | Source system |
| Ubuntu Server | `192.168.10.14` | Honeypot host |
| Cowrie | TCP `2222` | Emulated SSH service |

> The private IP addresses operated only inside the isolated lab network.

---

## Attack Flow

```text
Kali Linux
    |
    | 1. Nmap service scan
    | 2. SSH connection to TCP 2222
    v
Ubuntu Server
    |
    v
Cowrie Container
    |
    | Records credentials and session activity
    v
Cowrie Logs + Wireshark Capture
```

---

## My Role

- Configured the segmented lab environment
- Deployed Cowrie in a Docker container
- Published the honeypot on TCP port `2222`
- Scanned the target with Nmap
- Initiated a controlled SSH connection
- Submitted test credentials to the honeypot
- Extracted authentication events from Cowrie logs
- Captured the network session with Wireshark
- Correlated source, destination, port, and timestamp evidence
- Assessed the event’s potential production impact
- Recommended SSH hardening and monitoring controls
- Documented the investigation and findings

---

## Tools and Technologies

`Cowrie` `Docker` `Ubuntu Server` `Kali Linux` `pfSense`  
`Nmap` `SSH` `Wireshark` `TCP/IP` `Log Analysis`

---

## Honeypot Deployment

Installed Docker and downloaded the Cowrie image:

```bash
sudo apt update
sudo apt install docker.io -y
sudo docker pull cowrie/cowrie
```

Created the Cowrie container and mapped its SSH service to TCP port `2222`:

```bash
sudo docker run -d \
  --name cowrie \
  -p 2222:2222 \
  cowrie/cowrie
```

Verified the running container:

```bash
sudo docker ps
```

### Deployment Evidence

Configured and started the Cowrie container on the Ubuntu server.

[![Cowrie Docker deployment](Screenshots/cowrie.png)](Screenshots/cowrie.png)

---

## Reconnaissance

Scanned TCP port `2222` from Kali Linux:

```bash
nmap -A -p 2222 192.168.10.14
```

### Result

- Identified TCP port `2222` as open
- Detected the emulated SSH service
- Confirmed network access from Kali Linux to the honeypot

### Reconnaissance Evidence

Captured the Nmap service-detection result from the source system.

[![Nmap scan of Cowrie SSH service](Screenshots/nmap.png)](Screenshots/nmap.png)

---

## SSH Authentication Simulation

Connected to the Cowrie service from Kali Linux:

```bash
ssh root@192.168.10.14 -p 2222
```

Submitted synthetic test credentials:

```text
Username: root
Password: 567890
```

Cowrie emulated a successful login to retain the session and record the submitted activity. The emulated response did not grant access to the underlying Ubuntu server.

### Session Evidence

Captured the controlled SSH interaction with the honeypot.

[![Controlled SSH authentication attempt](Screenshots/ssh.png)](Screenshots/ssh.png)

---

## Log Analysis

Filtered the Cowrie container output for authentication activity:

```bash
sudo docker logs cowrie | grep "login"
```

Observed the controlled credential attempt:

```text
login attempt [b'root'/b'567890'] succeeded
```

The success message records Cowrie’s emulated authentication response, not access to the underlying Ubuntu host.

### Observed Event

| Field | Value |
|---|---|
| Source IP | `192.168.10.12` |
| Destination IP | `192.168.10.14` |
| Destination port | TCP `2222` |
| Username | `d the submitted username, password, and emulated authentication result in the Cowrie log.

Screenshots/cowrie_log.png](Screenshots/cowrie_log.png)

---

## Network Traffic Analysis

Captured the SSH session with Wireshark and isolated the traffic with:

```text
tcp.port == 2222
```

### Observations

- Captured the TCP three-way handshake
- Identified traffic between `192.168.10.12` and `192.168.10.14`
- Observed SSH protocol negotiation
- Confirmed communication over TCP port `2222`
- Correlated the network session with the Cowrie authentication event

SSH encryption prevented Wireshark from displaying the submitted password in plaintext. Cowrie recorded the credential because the honeypot terminated and emulated the SSH session.

### Packet Evidence

Captured traffic exchanged between Kali Linux and the Cowrie service.

Screenshots/wireshark.png](Screenshots/wireshark.png)

Screenshots/cowrie_attack.pcapng

---

## Incident Analysis

### Classification

**Unauthorized SSH Authentication Attempt**

### Detection Sources

- Cowrie honeypot logs
- Nmap reconnaissance evidence
- Wireshark packet capture
- Controlled SSH session records

### Timeline

1. Scanned the Ubuntu host from Kali Linux.
2. Identified the SSH service on TCP port `2222`.
3. Initiated an SSH connection to the Cowrie service.
4. Submitted controlled test credentials.
5. Recorded the authentication attempt in Cowrie.
6. Captured the corresponding network session in Wireshark.
7. Correlated the log and packet evidence.

### Scope

Confined the activity to the Cowrie container and isolated lab network. Did not compromise the underlying Ubuntu server or an external system.

> This lab simulated one controlled SSH authentication attempt, not an automated brute-force campaign.

---

## Findings

| ID | Finding | Evidence | Assessment |
|---|---|---|---|
| CH-01 | Detected an exposed SSH service on TCP `2222` | Nmap scan | Expected lab exposure |
| CH-02 | Captured a root credential attempt | Cowrie log | Confirmed |
| CH-03 | Emulated a successful login | Cowrie session and log | Expected honeypot behavior |
| CH-04 | Confirmed source-to-destination communication | Wireshark capture | Confirmed |
| CH-05 | Contained the interaction within Cowrie | Lab design and session evidence | No host compromise observed |

---

## Risk Assessment

### Lab Impact

Recorded the simulated activity without exposing a production asset. Cowrie contained the interaction within the honeypot environment.

### Production Relevance

Similar activity against a production SSH service could indicate:

- Unauthorized access attempts
- Credential guessing
- Password spraying
- Reconnaissance preceding exploitation
- Attempts to establish remote access

The captured event alone does not demonstrate a brute-force campaign because the documented test used one controlled credential attempt.

---

## Recommended Controls

- Disable direct root login with `PermitRootLogin no`
- Disable password authentication with `PasswordAuthentication no`
- Require SSH public-key authentication
- Restrict SSH access with pfSense or host firewall rules
- Limit administrative access to approved management networks or VPN connections
- Deploy Fail2Ban to block repeated failed attempts
- Forward authentication logs to Microsoft Sentinel, Splunk, or Elastic Security
- Alert on repeated failures, root-login attempts, and unusual source addresses
- Patch OpenSSH and the host operating system
- Separate honeypots from production systems
- Monitor honeypot outbound connections

---

## Outcome

- Deployed Cowrie with Docker
- Published the emulated SSH service on TCP port `2222`
- Detected the service with Nmap
- Captured a controlled credential attempt
- Recorded an emulated SSH session
- Correlated Cowrie logs with Wireshark traffic
- Preserved the packet capture for review
- Converted the evidence into a structured incident analysis

---

## Evidence Summary

| Evidence | File |
|---|---|
| Cowrie deployment | Screenshots/cowrie.png |
| Nmap reconnaissance | Screenshots/nmap.png |
| SSH session | Screenshots/ssh.png |
| Cowrie authentication log | Screenshots/cowrie_log.png |
| Wireshark analysis | Screenshots/wireshark.png |
| Packet capture | Screenshots/cowrie_attack.pcapng |

---

## Responsible Use

Performed all scanning and authentication activity against an isolated, authorized lab environment. Used synthetic credentials created only for the simulation.

---

../README.md
