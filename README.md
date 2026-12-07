# Linux System Administration & Network Security Assessment

A hands-on cybersecurity project focused on Linux system administration, network security assessment, authorised network discovery and packet analysis using an isolated VirtualBox lab.

## Project Overview

This individual practical project involved conducting a baseline security assessment of two Ubuntu virtual machines within a controlled VirtualBox environment.

The project focused on understanding Linux system configurations, reviewing user access and permissions, analysing processes and services, investigating authentication logs, assessing network configurations, identifying exposed services and analysing network traffic.

The assessment followed six practical areas (Parts A–F), progressing from Linux system fundamentals to network discovery and packet analysis.

## Objectives

- Understand and inspect Linux system configurations using command-line utilities.
- Examine Linux users, groups, permissions and access controls.
- Analyse running processes, system services and authentication logs.
- Assess SSH configuration and investigate authentication events.
- Identify network interfaces, IP addressing, routing, DNS and DHCP configurations.
- Perform authorised network discovery and TCP port scanning using Nmap.
- Capture and analyse network traffic using Wireshark and tcpdump.
- Document security observations and provide practical security recommendations.

## Laboratory Environment

| Component               | Configuration                           |
| ----------------------- | --------------------------------------- |
| Host operating system   | Windows 11                              |
| Virtualisation platform | Oracle VirtualBox                       |
| Assessment machine      | Ubuntu Desktop 24.04.5 LTS              |
| Laboratory target       | Ubuntu Server 24.04.2 LTS               |
| Network configuration   | VirtualBox Host-only and NAT adapters   |
| Host-only network       | 192.168.56.0/24                         |
| Assessment approach     | Controlled baseline security assessment |

**Network architecture:**

- Ubuntu Desktop VM – assessment machine, SSH client and packet-capture machine.
- Ubuntu Server VM – laboratory target, SSH server and authentication log source.
- Host-only networking – isolated communication between the laboratory VMs.
- NAT networking – outbound connectivity for controlled internet connectivity and packet-analysis exercises.

## Practical Activities

### Part A – Linux System Fundamentals

- Identified Linux distribution, kernel version, hostname, architecture and logged-in user.
- Explored the Linux filesystem hierarchy.
- Inspected directories, hidden files, file types and permissions.
- Used `find` and `grep` for file searching and content investigation.
- Reviewed mounted filesystems and storage utilisation using Linux utilities.

**Key tools:** `hostnamectl`, `uname`, `ls`, `find`, `grep`, `df`, `du`, `lsblk`.

### Part B – Linux System Administration and Security

**B1 – User, Group and Permission Management**

- Inspected user accounts, UIDs, GIDs and group memberships.
- Reviewed administrative privileges using `sudo`.
- Examined ownership and permissions of important system paths.
- Practised `chmod` and `chown` in a dedicated project directory.
- Applied the principle of least privilege.

**B2 – Process and Service Management**

- Examined running processes and process hierarchies.
- Monitored CPU and memory utilisation.
- Reviewed running and enabled system services.
- Identified listening network sockets and associated processes.

**B3 – Linux Logs and SSH Security**

- Investigated Linux system logs and authentication records.
- Examined SSH service status and effective SSH configuration.
- Created a dedicated low-privilege laboratory account.
- Performed controlled successful and incorrect-password SSH login tests.
- Analysed authentication events and developed an event timeline.

**Key tools:** `id`, `groups`, `getent`, `chmod`, `chown`, `ps`, `top`, `systemctl`, `ss`, `journalctl`, `ssh`, `sshd`.

### Part C – Network Configuration and Connectivity Assessment

- Identified network interfaces and MAC addresses.
- Inspected IPv4 and IPv6 addressing.
- Examined subnet masks, CIDR notation and network ranges.
- Investigated routing tables, default gateways and neighbour entries.
- Tested network connectivity using ICMP.
- Investigated DNS resolution and DHCP configuration.
- Tested HTTP and HTTPS connectivity.

**Key tools:** `ip`, `ping`, `traceroute`, `dig`, `nslookup`, `resolvectl`, `nmcli`, `curl`.

### Part D – Network Discovery and Nmap Assessment

- Defined the authorised laboratory scanning scope.
- Performed host discovery across the isolated laboratory subnet.
- Conducted TCP SYN and TCP connect scans.
- Identified open and closed ports.
- Performed service and version detection.
- Conducted an all-TCP-port scan.
- Attempted operating system detection.
- Saved scan results in normal text and XML formats.

**Key tool:** Nmap 7.94SVN.

**Key result:** The Ubuntu Server target exposed one open TCP service: SSH on port 22, running OpenSSH 9.6p1. The remaining 65,534 TCP ports were reported closed, with no filtered ports.

### Part E – Wireshark Packet Analysis

- Captured network traffic on the Ubuntu Desktop NAT interface.
- Investigated DNS queries and responses.
- Analysed TCP three-way handshakes.
- Examined ICMP echo requests and replies.
- Investigated HTTP requests and responses.
- Analysed HTTPS/TLS session metadata.
- Applied Wireshark display filters to isolate relevant traffic.
- Investigated unexpected background connectivity-check traffic.

**Key tool:** Wireshark.

### Part F – Command-Line Packet Analysis with tcpdump

- Identified available packet-capture interfaces.
- Captured traffic using tcpdump.
- Applied filters for DNS, TCP, UDP and ICMP.
- Practised host, source-host, destination-host and port-based filtering.
- Used numeric output to avoid reverse DNS lookups.
- Saved captured traffic to a PCAP file.
- Read and analysed previously saved packet captures.

**Key tool:** tcpdump 4.99.4 with libpcap 1.10.4.

## Key Findings and Observations

The assessment produced 13 documented findings and observations:

| Category                                  | Result |
| ----------------------------------------- | -----: |
| Low-rated configuration hardening finding |      1 |
| Informational observations                |     12 |
| Critical findings                         |      0 |
| High findings                             |      0 |
| Medium findings                           |      0 |

Important observations included:

- SSH password authentication was enabled on the laboratory server.
- Root SSH login was configured as key-only.
- Three controlled incorrect-password attempts were recorded in the SSH authentication logs, following one successful login.
- Only SSH was exposed during the TCP assessment of the target.
- The server's host-only network interface initially required a Netplan configuration correction.
- Network traffic analysis demonstrated the visibility of DNS and HTTP information and the encryption of TLS application payloads.
- Additional service and network configuration observations were documented for follow-up.

These results represent a baseline assessment of the tested laboratory environment, not proof that the systems are free from vulnerabilities.

## Security Recommendations

The report provides practical recommendations, including:

- Establish key-based SSH authentication and disable password-based SSH authentication after validating key access.
- Disable SSH when it is not required or restrict access to the authorised laboratory interface.
- Review unnecessary services and remote-access configurations.
- Apply least-privilege access controls.
- Monitor authentication logs for repeated failed attempts.
- Review network configuration and DNS settings.
- Perform regular vulnerability assessments and security updates.
- Maintain network traffic baselines.
- Inspect and redact sensitive information before publishing packet captures and screenshots.

## Project Deliverables

The project documentation is organised into the following practical areas:

- Part A – Linux System Fundamentals
- Part B – Linux System Administration and Security
- Part C – Network Configuration and Connectivity Assessment
- Part D – Network Discovery and Nmap Assessment
- Part E – Wireshark Packet Analysis
- Part F – Command-Line Packet Analysis with tcpdump
- Final Security Assessment Report

The final report consolidates the assessment methodology, laboratory environment, technical observations, findings register, security recommendations, limitations and evidence index.

## Scope and Limitations

- Conducted entirely within a controlled VirtualBox laboratory.
- No production, university, employer or third-party systems were scanned.
- Public endpoints were contacted only for controlled connectivity and packet-analysis exercises.
- The assessment was a baseline security review, not a penetration test.
- No exploitation, password cracking or denial-of-service testing was performed.
- TCP ports were assessed; UDP port scanning was outside the scope.
- Vulnerability exploitation and exploitability verification were not performed.

## Skills Practised

- Linux System Administration
- User and Permission Management
- Process and Service Monitoring
- Linux Log Analysis
- SSH Security
- TCP/IP Networking
- IP Addressing and Subnetting
- DNS and DHCP
- Network Discovery and Port Scanning
- Nmap
- Wireshark
- tcpdump
- Network Traffic Analysis
- Security Assessment Documentation
- Technical Findings and Reporting

## Project Outcome

This project provided practical experience in Linux administration, network configuration, security monitoring, authorised network assessment and packet-level investigation.

It also strengthened my understanding of how host-level evidence, authentication logs and network traffic can be used together to establish a security baseline and identify areas requiring further investigation.

---

**Project:** Linux System Administration & Network Security Assessment
**Assessment period:** 30 November – 6 December 2026
**Environment:** Windows 11, Oracle VirtualBox and Ubuntu Linux
