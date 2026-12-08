# Project Overview

## Project

**DEPI Cybersecurity Project — RedLine Stealer Analysis & Detection**

This team project focuses on examining a .NET-based RedLine Stealer sample through static and dynamic malware analysis, then using endpoint telemetry to investigate behavior and develop defensive detection material.

## Goals

1. Understand the sample's structure and relevant .NET components through static inspection.
2. Observe its behavior in a controlled, isolated virtual lab.
3. Collect and review endpoint telemetry related to process, file, registry, and network activity.
4. Correlate dynamic observations with findings from static analysis.
5. Document Indicators of Compromise (IOCs) and map observed behavior to MITRE ATT&CK.
6. Prepare detection content and investigation queries that support malware detection and threat hunting.

## Project Workstreams

| Workstream | Focus | Tools recorded in the project |
| --- | --- | --- |
| Static analysis | PE structure, .NET assemblies, resources, configuration, and code paths | Detect It Easy, dnSpy |
| Dynamic analysis | Controlled execution and behavioral observation | VirtualBox, Windows 10, Kali Linux |
| Security monitoring | Endpoint telemetry collection and investigation | Winlogbeat, Elastic Stack |
| Detection and reporting | IOC documentation, ATT&CK mapping, and investigation queries | Elastic Stack and documented analysis |

## Project Outputs

The repository is organized around four types of material:

- A project presentation.
- Reports covering static analysis, comprehensive RedLine Stealer analysis, and lab deployment.
- A supporting malware-types reference document.
- Markdown documentation explaining the project, workflow, lab context, and document locations.

For the exact list of files, see [Deliverables](DELIVERABLES.md).

## Team

- AbdElRahman Hamouda
- Abdallah Nasser
- AbdElRahman Radwan
- Ehab Elhadry

## Scope Notes

This repository is a project documentation and deliverables space. It does not provide a production malware-analysis platform, a reusable detection product, or a malware sample for execution. Detailed observations and evidence should be taken from the linked project reports rather than inferred from this overview.
