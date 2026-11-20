# SOC Homelab | Security Monitoring & Threat Detection

## Project Overview

This project documents the development of a virtualized Security Operations Center (SOC) homelab using **Proxmox VE, Wazuh, Kali Linux, and Windows 11**.

The purpose of this project is to develop practical experience in security monitoring, endpoint visibility, threat detection, alert triage, incident investigation, and security operations.

The environment provides a controlled setting for generating security events, analyzing endpoint activity, investigating suspicious behavior, and documenting findings using established cybersecurity practices.

The project is being developed in multiple phases, with each phase documenting the technical implementation, verification procedures, and results.

## Lab Architecture

The SOC environment consists of a centralized Wazuh security monitoring platform and two monitored virtual machines.

| Component | Technology | Purpose |
|---|---|---|
| Hypervisor | Proxmox VE 9.1.4 | Hosts the Wazuh security platform |
| SIEM/XDR | Wazuh 4.14.10 | Centralized security monitoring and alert management |
| Virtualization | Oracle VirtualBox | Hosts the monitored test endpoints |
| Linux Endpoint | Kali Linux | Linux security monitoring and testing |
| Windows Endpoint | Windows 11 Pro | Windows event monitoring and security testing |
| Networking | Virtualized networking | Communication between the Wazuh manager and endpoints |
| Security Framework | MITRE ATT&CK | Planned threat classification and investigation |
| Automation | Python | Planned security scripting and detection improvements |

### Architecture Overview

- **Wazuh Server:** Deployed as VM 103 on Proxmox VE.
- **Kali Linux:** VirtualBox endpoint with the Wazuh agent installed and connected.
- **Windows 11:** VirtualBox endpoint with the Wazuh agent installed and connected.
- **Wazuh Dashboard:** Centralized interface for managing monitored endpoints and reviewing security information.

Both monitored endpoints have successfully registered with the Wazuh manager and reached Active status.

## Project Objectives

- Deploy and configure a functional Wazuh SIEM environment.
- Establish centralized monitoring for Windows and Linux endpoints.
- Collect and analyze security event logs.
- Generate controlled security events within the lab environment.
- Investigate suspicious activity and evaluate security alerts.
- Map applicable detections to the MITRE ATT&CK framework.
- Document incident findings, evidence, and remediation recommendations.
- Explore custom detection rules and Python-based security automation.

## Project Progress

| Phase | Description | Status |
|---|---|---|
| Phase 1 | Planning and environment assessment | Completed |
| Phase 2 | Virtual infrastructure deployment | Completed |
| Phase 3 | Wazuh deployment and dashboard access | Completed |
| Phase 4 | Endpoint monitoring and log collection | In Progress |
| Phase 5 | Security event simulation | Not Started |
| Phase 6 | Alert triage and incident investigation | Not Started |
| Phase 7 | Automation and detection improvements | Not Started |

## Phase 3 — Wazuh Deployment

Deployed the Wazuh 4.14.10 virtual appliance using Proxmox VE 9.1.4.

### Completed Tasks

- [x] Reviewed the existing Proxmox environment.
- [x] Created and configured a dedicated Wazuh virtual machine.
- [x] Imported the Wazuh virtual appliance disk.
- [x] Configured virtual machine boot settings.
- [x] Successfully booted the Wazuh appliance.
- [x] Established network connectivity.
- [x] Accessed the Wazuh web dashboard.

**[View Wazuh Deployment Documentation](WAZUH-DEPLOYMENT.md)**

## Phase 4 — Endpoint Monitoring and Log Collection

Configured Kali Linux and Windows 11 virtual machines as monitored endpoints using Oracle VirtualBox.

Both endpoints were enrolled with the Wazuh manager to establish centralized endpoint visibility.

### Completed Tasks

- [x] Configured a Kali Linux virtual machine.
- [x] Verified connectivity between Kali Linux and the Wazuh server.
- [x] Installed and configured the Wazuh agent on Kali Linux.
- [x] Verified the Kali Linux agent reached Active status.
- [x] Configured a Windows 11 virtual machine.
- [x] Installed and started the Windows Wazuh agent.
- [x] Registered the Windows 11 endpoint with Wazuh.
- [x] Verified the Windows 11 agent reached Active status.
- [x] Confirmed both endpoints appeared as Active in the Wazuh dashboard.

### Remaining Tasks

- [ ] Verify Windows security event collection.
- [ ] Verify Linux security event collection.
- [ ] Review endpoint events in the Wazuh dashboard.
- [ ] Validate logging and monitoring configurations.

**[View Endpoint Monitoring Documentation](02-endpoint-monitoring.md)**

## Phase 5 — Security Event Simulation

**Status: Planned**

Generate controlled security events on monitored endpoints to evaluate Wazuh's detection capabilities.

Planned exercises include:

- Failed authentication attempts.
- File integrity monitoring.
- Suspicious process execution.
- Changes to monitored system files.
- Security log analysis.

Each exercise will include event generation, detection verification, supporting evidence, and documented results.

## Phase 6 — Alert Triage and Incident Investigation

**Status: Planned**

Investigate security alerts generated during controlled simulations.

Each investigation will document:

- Alert description and detection source.
- Relevant endpoint information.
- Event timeline and supporting logs.
- Indicators of suspicious activity.
- True-positive or false-positive assessment.
- Applicable MITRE ATT&CK techniques.
- Investigation findings and recommended remediation.

The objective is to develop a repeatable investigation methodology similar to workflows used by Security Operations Center analysts.

## Phase 7 — Automation and Detection Improvements

**Status: Planned**

Explore ways to improve security monitoring through custom detection logic and automation.

Planned activities include:

- Developing custom Wazuh detection rules.
- Investigating security alert enrichment.
- Writing Python scripts for log analysis.
- Testing detection accuracy and identifying false positives.
- Documenting detection improvements.

## Project Documentation

| Document | Description |
|---|---|
| [Wazuh Deployment](WAZUH-DEPLOYMENT.md) | Wazuh virtual appliance installation, configuration, and verification |
| [Endpoint Monitoring](02-endpoint-monitoring.md) | Kali Linux and Windows 11 agent deployment and connectivity verification |

Additional technical documentation and investigation reports will be added as the project progresses.

## Current Status

**Phase 4 — Endpoint Monitoring and Log Collection**

The Wazuh server is deployed and accessible, with both Kali Linux and Windows 11 agents successfully connected.

The next milestone is to verify security event ingestion from both endpoints before beginning controlled security simulations and incident investigations.

## Security Considerations

All security testing is conducted on systems owned or explicitly authorized for testing.

The lab is intended for controlled security monitoring, investigation, and educational exercises.

Credentials, authentication tokens, sensitive configurations, and identifying network information will not be intentionally published.

## Future Development

The SOC Homelab will continue to expand with security event simulations, detection engineering, incident investigation reports, MITRE ATT&CK mapping, and security automation.

The long-term goal is to build a documented collection of practical cybersecurity projects demonstrating hands-on security operations, analytical thinking, troubleshooting, and technical communication skills.
