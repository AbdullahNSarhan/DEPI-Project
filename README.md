# DEPI Cybersecurity Project — RedLine Stealer Analysis & Detection

A cybersecurity project completed as part of the **Digital Egypt Pioneers Initiative (DEPI)**, focused on the static and dynamic analysis of a .NET-based **RedLine Stealer** sample and the use of security telemetry to support investigation and detection.

The repository brings the project's reports, presentation, and supporting reference material into one organized place.

## Project at a Glance

| Area | Description |
| --- | --- |
| Project focus | Malware analysis, security monitoring, and detection |
| Analyzed sample | .NET-based RedLine Stealer |
| Analysis approach | Static analysis and controlled dynamic analysis |
| Lab platform | Isolated VirtualBox environment |
| Lab operating systems | Windows 10 and Kali Linux |
| Analysis tools | Detect It Easy (DIE), dnSpy |
| Monitoring stack | Elastic Stack and Winlogbeat |
| Investigation scope | Process, file, registry, and network activity |
| Framework | MITRE ATT&CK |

## What the Project Covers

The work follows the sample from initial static inspection through controlled execution and security-event investigation.

- **Static analysis:** inspect the PE structure, .NET assemblies, resources, configuration, and relevant code paths using Detect It Easy and dnSpy.
- **Dynamic analysis:** examine behavior in an isolated Windows 10 and Kali Linux VirtualBox lab.
- **Security monitoring:** use Winlogbeat and Elastic Stack to collect and investigate endpoint telemetry.
- **Behavior correlation:** review process, file, registry, and network activity and compare observations with static-analysis findings.
- **Threat intelligence and detection:** document Indicators of Compromise (IOCs), map observed behavior to MITRE ATT&CK techniques, and develop detection content and investigation queries.

The repository documents the project work; it is not a malware distribution repository.

## Repository Contents

| Location | Purpose |
| --- | --- |
| [presentation/](presentation/) | Project presentation |
| [reports/](reports/) | Static-analysis, comprehensive-analysis, and lab-deployment reports |
| [reference/](reference/) | Supporting malware-types reference document |
| [docs/](docs/) | Project overview, methodology, lab notes, deliverable index, and safe-handling guidance |

### Main Deliverables

- [Project presentation](presentation/DEPI_Malware_Analysis_Project_Presentation.pdf)
- [Comprehensive RedLine Stealer analysis](reports/RedLine_Stealer_Comprehensive_Analysis_Report.pdf)
- [RedLine Stealer static analysis](reports/RedLine_Stealer_Static_Analysis_Report.pdf)
- [Malware analysis and security-monitoring lab deployment report](reports/Malware_Analysis_and_Security_Monitoring_Lab_Deployment_Report.pdf)
- [Malware types reference](reference/Malware_Types_Reference.pdf)

## Documentation

- [Project overview](docs/PROJECT_OVERVIEW.md)
- [Analysis methodology](docs/ANALYSIS_METHODOLOGY.md)
- [Lab environment](docs/LAB_ENVIRONMENT.md)
- [Deliverables guide](docs/DELIVERABLES.md)
- [Safe handling guidelines](docs/SAFE_HANDLING.md)

## Team

- AbdElRahman Hamouda
- Abdallah Nasser
- AbdElRahman Radwan
- Ehab Elhadry

## Scope and Safe Use

This is a defensive and educational malware-analysis project. Malware analysis should only be performed in a purpose-built, isolated lab with controlled access and no exposure to production systems or personal networks. The repository contains project documentation and presentation material; do not add live malware samples, extracted credentials, or sensitive lab secrets.

---

**DEPI Cybersecurity Project** — RedLine Stealer Malware Analysis & Security Monitoring.
