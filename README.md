# SOC Homelab | Security Monitoring & Threat Detection

## Project Overview

This project documents the design, deployment, and ongoing development of a virtualized Security Operations Center (SOC) homelab using Proxmox VE and Wazuh.

The objective is to develop hands-on experience in security monitoring, threat detection, alert triage, incident investigation, and security operations.

The lab is designed to simulate security events in a controlled environment, providing opportunities to analyze logs, investigate suspicious activity, and document findings using industry-standard security practices.

## Project Objectives

- Deploy and configure Wazuh as a SIEM/XDR platform.
- Monitor Windows and Linux endpoints.
- Collect and analyze security event logs.
- Simulate suspicious activity in a controlled environment.
- Investigate alerts and identify potential security threats.
- Map relevant findings to the MITRE ATT&CK framework.
- Document investigation findings and remediation recommendations.
- Develop security automation skills using Python.

## Technologies

| Technology | Purpose |
|---|---|
| Proxmox VE 9.1.4 | Virtualization platform |
| Wazuh 4.14.10 | Security monitoring and threat detection |
| Wazuh Virtual Appliance | Preconfigured SIEM deployment |
| Windows / Linux | Planned monitored endpoints |
| Wireshark | Planned network traffic analysis |
| Python | Planned security automation |
| MITRE ATT&CK | Planned threat classification and investigation |

## Project Phases

- [x] Phase 1: Planning and environment assessment
- [x] Phase 2: Initial virtual infrastructure deployment
- [x] Phase 3: Wazuh appliance installation and initial dashboard access
- [ ] Phase 4: Endpoint monitoring and log collection
- [ ] Phase 5: Security event simulation
- [ ] Phase 6: Alert triage and incident investigation
- [ ] Phase 7: Automation and detection improvements

## Current Status

**Phase 4 — Endpoint Monitoring and Log Collection (Next)**

### Completed Milestones

- Deployed the Wazuh 4.14.10 virtual appliance on Proxmox VE.
- Imported and configured the virtual appliance disk.
- Configured virtual machine boot settings.
- Successfully booted the Wazuh appliance.
- Established access to the Wazuh web dashboard.
- Captured screenshots documenting the deployment process.

### Upcoming Tasks

- Verify Wazuh manager, indexer, and dashboard service health.
- Deploy and configure a Windows or Linux test endpoint.
- Install and enroll the Wazuh agent.
- Verify security log collection.
- Generate controlled security events.
- Investigate alerts and document findings.

## Deployment Documentation

### Wazuh Deployment on Proxmox VE

The Wazuh deployment documentation covers the initial installation and configuration of the virtual appliance, including disk import, virtual machine configuration, appliance startup, and dashboard connectivity.

**[View Wazuh Deployment Walkthrough](WAZUH-DEPLOYMENT.md)**

Additional documentation will be added as endpoint monitoring and security investigations are completed.

## Security Considerations

All security simulations will be conducted in a controlled environment using systems owned or explicitly authorized for testing.

Credentials, sensitive configurations, and identifying network information will not be published.

## Future Development

The project will continue expanding into endpoint monitoring, security event analysis, threat detection, incident response documentation, and Python-based security automation.
