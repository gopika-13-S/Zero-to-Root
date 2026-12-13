# Zero to Root — Penetration Testing Lab

> A controlled cybersecurity assessment of Metasploitable2 covering reconnaissance, traffic analysis, vulnerability discovery, CVE mapping, and remediation planning.

[![Cybersecurity](https://img.shields.io/badge/Focus-Cybersecurity-111827?logo=kalilinux&logoColor=white)](https://github.com/gopika-13-S/Zero-to-Root)
[![Lab](https://img.shields.io/badge/Environment-Isolated%20Lab-0F766E)](https://github.com/gopika-13-S/Zero-to-Root)
[![Assessment](https://img.shields.io/badge/Methodology-Defensive%20%26%20Authorized-7C3AED)](https://github.com/gopika-13-S/Zero-to-Root)

## Overview

Zero to Root documents a structured penetration-testing and vulnerability-assessment lab against Metasploitable2, an intentionally vulnerable virtual machine designed for security training. The work focuses on understanding attack surface, validating findings, assessing practical risk, and proposing remediation.

All testing was performed in an isolated, host-only VirtualBox network. No production or third-party systems were tested.

## Assessment workflow

```text
Reconnaissance → Service and traffic analysis → Vulnerability scanning
       → CVE and risk mapping → Prioritized remediation plan
```

## What was covered

- TCP service, version, and OS reconnaissance with Nmap
- FTP and HTTP traffic review with Wireshark
- Vulnerability discovery with Nessus Essentials
- CVE cross-referencing and risk analysis
- Review of authentication, encryption, legacy services, and exposed shares
- Prioritized recommendations to patch, reconfigure, isolate, or replace vulnerable components

## Key learning outcomes

- How exposed services expand an attack surface
- Why end-of-life operating systems create systemic risk
- How plaintext protocols can expose credentials
- How to communicate technical findings to decision-makers
- How to connect vulnerability evidence to practical remediation

## Report preview

![Security threat identification report preview](docs/security-threat-identification-preview.png)

## Reports

- [Security Threat Identification Report](Security_Threat_Identification_Report.pdf)
- [Vulnerability Assessment Report](Vulnerability_Assessment_Report.pdf)

The reports contain the detailed evidence, severity analysis, CVE references, and remediation guidance.

## Lab environment

| Component | Details |
| --- | --- |
| Target | Metasploitable2 intentionally vulnerable VM |
| Network | Isolated VirtualBox host-only network |
| Tools | Kali Linux, Nmap, Wireshark, Nessus Essentials |
| Purpose | Authorized cybersecurity education and assessment practice |

## Ethical and legal boundary

This repository is for authorized training and defensive learning only. Do not scan, exploit, or assess any system without explicit written permission from its owner. Unauthorized security testing may be illegal and harmful.

## Author

**Gopika S** · [GitHub](https://github.com/gopika-13-S)
