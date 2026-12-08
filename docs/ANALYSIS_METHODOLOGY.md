# Analysis Methodology

This document summarizes the analysis workflow described by the project README and deliverables. It is an overview of the workstreams, not a replacement for the detailed evidence and findings in the PDF reports.

## 1. Static Analysis

The static-analysis work examines the sample without relying on its execution.

The documented inspection areas include:

- Portable Executable (PE) structure.
- .NET assemblies.
- Embedded resources.
- Configuration data.
- Relevant code paths and execution flow.

**Tools recorded:** Detect It Easy (DIE) and dnSpy.

## 2. Controlled Dynamic Analysis

Dynamic analysis observes behavior while the sample is examined in the project's isolated VirtualBox lab.

The project documentation identifies Windows 10 and Kali Linux as the lab operating systems. Execution and observation must remain within the isolated lab environment.

## 3. Security Telemetry and Monitoring

The monitoring work uses Winlogbeat and the Elastic Stack to review endpoint activity.

The documented telemetry areas are:

- Process activity.
- File activity.
- Registry activity.
- Network activity.

The purpose is to correlate observed behavior with findings from static analysis and provide evidence for the investigation.

## 4. Correlation and Detection

The project describes the following analysis outputs:

- Documented Indicators of Compromise (IOCs).
- Mapping of observed behavior to MITRE ATT&CK techniques.
- Detection content and investigation queries.
- Findings that support malware detection and threat hunting.

Do not treat a technique mapping, IOC, or detection rule as validated unless it is supported by the evidence in the detailed report.

## 5. Evidence and Reporting

Use the reports in [../reports/](../reports/) for the detailed project evidence. This overview intentionally avoids adding sample hashes, specific ATT&CK technique IDs, event IDs, rules, or behavioral claims that are not stated in the repository's project summary.
