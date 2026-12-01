
# Network Attack Surface & Vulnerability Assessment

## Overview

Conducted a network attack surface assessment in a simulated enterprise Active Directory environment using Nmap, Wireshark, and Wazuh. The assessment focused on network discovery, authentication traffic analysis, exposed services, endpoint vulnerabilities, and security configuration gaps.

## Tools & Technologies

- Nmap
- Wireshark
- Wazuh SIEM
- Linux CLI
- Windows Server 2025
- Active Directory
- CIS Benchmarks
- TCP/IP, SMB, LDAP, Kerberos

## Key Findings

| Assessment Area | Finding |
|---|---|
| Network Discovery | 4 responsive hosts identified on the client subnet |
| Service Discovery | 15 open TCP ports identified on the domain controller |
| Network Traffic | Successful SMB2 session establishment observed |
| Vulnerability Detection | 862 reported vulnerability findings |
| Configuration Assessment | 274 failed CIS benchmark checks |
| Security Baseline | 23% CIS assessment score |

## Assessment Methodology

### 1. Network Discovery

Examined network interfaces and performed Nmap host discovery to identify responsive systems within the client subnet.
![Network Interfaces](./screenshots/01-network-interface.png)

![Host Discovery](./screenshots/03-host-discovery-validation.png)


### 2. Network Traffic Analysis

Analyzed captured network traffic in Wireshark and examined SMB2 session setup packets, identifying successful authentication through the STATUS_SUCCESS response.
![Suspicious SMB Authentication](./screenshots/02-smb-authentication.png)


### 3. Service Enumeration

Performed Nmap service detection against the domain controller, identifying exposed ports associated with DNS, Kerberos, LDAP, SMB, RPC, and RDP.

Evaluated how accessible services contribute to the organization's attack surface.
![Nmap Service Discovery](./screenshots/04-service-discovery.png)


### 4. Vulnerability Assessment

Reviewed endpoint vulnerability findings using Wazuh.

| Severity | Count |
|---|---:|
| Critical | 12 |
| High | 576 |
| Medium | 268 |
| Low | 6 |
| **Total** | **862** |

The domain controller represents a high-priority asset because of its role in centralized authentication and identity management.
![Wazuh Vulnerability Assessment](./screenshots/05-vulnerability-assessment.png)


### 5. Asset and Software Inventory

Reviewed operating system information, installed software, and version details to understand the endpoint's potential vulnerability footprint.
![System Inventory](./screenshots/06-system-inventory.png)

![Software Inventory](./screenshots/07-software-inventory.png)


### 6. Security Configuration Assessment

Evaluated the domain controller against the CIS Microsoft Windows Server 2025 Benchmark.

- Total checks: 359
- Passed: 85
- Failed: 274
- Reported assessment score: 23%

The results highlighted opportunities for system hardening and security configuration improvements.

## Recommended Remediation

- Validate and prioritize critical and high-severity vulnerability findings.
- Review unnecessary services and restrict network access where appropriate.
- Apply relevant security patches.
- Address failed CIS benchmark controls.
- Implement least-privilege access and network segmentation.
- Conduct recurring vulnerability and configuration assessments.
![CIS Configuration Assessment](./screenshots/08-cis-configuration-assessment.png)


## Skills Demonstrated

- Network reconnaissance and asset discovery
- Packet and protocol analysis
- Service enumeration
- Vulnerability assessment
- Security configuration auditing
- Risk identification and prioritization
- Technical security documentation

## Evidence

Assessment screenshots are available in the [screenshots](./screenshots/) directory.

## Lab Context

Completed as part of a guided CompTIA CySA+ practical lab in an authorized, simulated enterprise environment.

Vulnerability findings represent scanner-reported results, not independently verified exploits. Remediation recommendations were developed from the assessment findings; remediation was not performed or validated.
