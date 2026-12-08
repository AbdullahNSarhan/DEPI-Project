# Safe Handling Guidelines

This repository documents a defensive and educational malware-analysis project. The following guidelines apply when working with malware-related material.

## Analysis Environment

- Use a dedicated, isolated virtual lab.
- Never execute a sample on a production endpoint or a personal workstation.
- Do not connect the malware-analysis environment to trusted networks.
- Keep snapshots so that the lab can be restored to a known-good state.
- Limit access to the lab and its collected evidence.

## Evidence Handling

- Treat samples, extracted files, memory artifacts, and network captures as potentially harmful or sensitive.
- Do not commit live malware, extracted credentials, tokens, passwords, or private infrastructure details.
- Keep hashes and IOCs in documentation only when they are approved for sharing and do not expose sensitive information.
- Share reports and screenshots only after reviewing them for credentials, personal data, and internal network details.

## Repository Boundaries

The repository is intended for project documentation, reports, presentation material, and approved reference content. It is not intended to host:

- Live malware binaries.
- Credential dumps or stolen data.
- Unredacted secrets or private keys.
- Uncontrolled command-and-control infrastructure or payload hosting.

These guidelines are intended to keep the project material safe to review and share. They do not replace institutional lab policy or applicable law.
