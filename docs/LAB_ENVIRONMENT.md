# Lab Environment

## Documented Setup

The project README records an isolated VirtualBox lab built around:

- Windows 10.
- Kali Linux.
- Elastic Stack for security-event investigation.
- Winlogbeat for endpoint telemetry collection.

The project documents investigation of process, file, registry, and network activity.

## High-Level Workflow

```text
RedLine Stealer sample
        |
        v
Static inspection
(Detect It Easy / dnSpy)
        |
        +------------------------------+
        |                              |
        v                              v
Controlled dynamic observation    Static findings
in the isolated VirtualBox lab         |
        |                              |
        v                              |
Endpoint telemetry                    |
(Winlogbeat)                           |
        |                              |
        v                              |
Elastic Stack investigation <----------+
        |
        v
Behavior correlation
        |
        v
IOCs / MITRE ATT&CK mapping
/ detection content / investigation queries
```

This diagram represents the documented work at a high level. It does not specify virtual-network topology, IP addressing, VM resource allocations, Elastic component versions, or exact host/guest roles; consult the [Lab Deployment Report](../reports/Malware_Analysis_and_Security_Monitoring_Lab_Deployment_Report.pdf) for the deployment details that were recorded.

## Monitoring Areas

| Telemetry area | Investigation purpose |
| --- | --- |
| Process | Review process activity observed during analysis |
| File | Review file-system activity |
| Registry | Review registry activity |
| Network | Review network-related activity |

## Isolation and Operational Safety

Malware analysis must remain confined to a dedicated, isolated environment.

- Do not run samples on a personal or production workstation.
- Do not bridge the analysis VM to a trusted production or home network.
- Keep shared folders, clipboard sharing, and host integration disabled unless the lab design specifically requires them and the risk is understood.
- Use disposable VM snapshots and restore the lab after testing.
- Do not upload live samples or extracted secrets to this repository.
- Keep network capture and other evidence within the controlled lab.

These are safe-handling recommendations; they are not claims that each setting is already configured in the documented lab.
