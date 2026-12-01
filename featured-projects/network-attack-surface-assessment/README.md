
# Network Attack Surface & Vulnerability Assessment

## Overview

Conducted a network attack surface and vulnerability assessment within a simulated enterprise Active Directory environment. Leveraged Nmap, Wireshark, and Wazuh to identify network assets, analyze authentication traffic, enumerate exposed services, review endpoint vulnerabilities, and assess security configuration gaps.

## Tools & Technologies

- Nmap — Network discovery and service enumeration
- Wireshark — Network traffic and protocol analysis
- Wazuh — Vulnerability detection, asset inventory, and security configuration assessment
- Linux CLI — Network reconnaissance
- Windows Server 2025 and Active Directory
- CIS Security Benchmarks

## Key Findings

| Assessment Area | Finding |
|---|---|
| Network Discovery | 4 responsive hosts across 256 IP addresses |
| Service Enumeration | 15 open TCP ports on the domain controller |
| Traffic Analysis | Successful SMB2 authentication observed |
| Vulnerability Assessment | 862 reported vulnerability findings |
| Configuration Assessment | 274 failed security configuration checks |
| CIS Benchmark Score | 23% |

## Assessment Methodology

### 1. Network Discovery

Examined network interfaces and IP configurations on the SOC workstation to establish network visibility.

![Network Interfaces](screenshots/01-network-interface.png)

Performed host discovery across the client subnet using Nmap:

```bash
sudo nmap -sn 10.1.24.0/24 | tee client-discovery.txt
```

Identified four responsive hosts, establishing an initial inventory of accessible network assets.

![Host Discovery](screenshots/03-host-discovery.png)

### 2. Network Traffic Analysis

Analyzed captured network traffic using Wireshark, focusing on SMB2 authentication between a client workstation and the domain controller.

- Source: 10.1.24.104
- Destination: 10.1.16.1
- Protocol: SMB2
- Operation: Session Setup
- Authentication result: STATUS_SUCCESS

The session setup response confirmed successful authentication. This observation demonstrates authentication traffic visibility but does not independently establish malicious activity.

![SMB Authentication](screenshots/02-smb-authentication.png)

### 3. Service Enumeration

Performed Nmap service and version detection against the domain controller.

```bash
nmap -sV 10.1.16.1 | tee service-discovery.txt
```

The scan identified 15 open TCP ports and 985 filtered ports.

Key exposed ports included:

| Port | Associated Service |
|---|---|
| 53 | DNS |
| 88 | Kerberos |
| 135 | Microsoft RPC |
| 139 | NetBIOS |
| 389 | LDAP |
| 445 | SMB |
| 636 | LDAPS |
| 3268 | LDAP Global Catalog |
| 3269 | LDAPS Global Catalog |
| 3389 | RDP |

These services represent potential attack surface components that should be evaluated against operational requirements and access control policies.

![Service Discovery](screenshots/04-service-discovery.png)

### 4. Vulnerability Assessment

Reviewed Wazuh vulnerability detection findings for the domain controller.

| Severity | Findings |
|---|---:|
| Critical | 12 |
| High | 576 |
| Medium | 268 |
| Low | 6 |
| **Total** | **862** |

Reported findings were associated with the following software:

| Software | Findings |
|---|---:|
| Microsoft Windows Server 2025 Standard | 857 |
| Wireshark 4.6.0 | 4 |
| OpenSSL Light 3.3.1 | 1 |

The assessment identified 588 critical and high-severity findings requiring further validation and prioritization.

![Vulnerability Assessment](screenshots/05-vulnerability-assessment.png)

### 5. Asset and Software Inventory

Used Wazuh IT Hygiene to examine the domain controller's operating system, architecture, and installed software.

**System Information**

- Operating System: Microsoft Windows Server 2025 Standard
- OS Build: 10.0.26100.1742
- Architecture: x86_64

![System Inventory](screenshots/06-system-inventory.png)

Reviewed 20 software inventory entries, including application names, vendors, and installed versions.

Software inventory visibility supports vulnerability management, patch management, and identification of potentially unnecessary applications.

![Software Inventory](screenshots/07-software-inventory.png)

### 6. Security Configuration Assessment

Reviewed the domain controller's security configuration against the CIS Microsoft Windows Server 2025 Benchmark using Wazuh Security Configuration Assessment (SCA).

| Assessment Result | Value |
|---|---:|
| Total Checks | 359 |
| Passed | 85 |
| Failed | 274 |
| Not Applicable | 0 |
| Reported Benchmark Score | 23% |

The results indicated significant security configuration gaps and opportunities for system hardening.

![CIS Configuration Assessment](screenshots/08-cis-configuration-assessment.png)

## Recommended Remediation

- Validate critical and high-severity vulnerability findings.
- Prioritize remediation based on asset criticality, exploitability, and exposure.
- Apply relevant operating system and application security patches.
- Review exposed services and restrict unnecessary network access.
- Address failed CIS benchmark controls.
- Enforce least privilege and appropriate network segmentation.
- Perform follow-up assessments to validate remediation effectiveness.

## Skills Demonstrated

- Network reconnaissance and asset discovery
- Network traffic and authentication analysis
- Service and port enumeration
- Vulnerability assessment and risk prioritization
- Endpoint and software inventory analysis
- Security configuration auditing
- CIS benchmark assessment
- Security remediation planning
- Technical documentation

## Lab Context & Limitations

Completed as part of a guided CompTIA CySA+ practical lab in an authorized, simulated enterprise environment.

Vulnerability counts represent Wazuh-reported findings rather than independently verified exploitable vulnerabilities. Remediation recommendations were documented but not implemented or validated during this assessment.
