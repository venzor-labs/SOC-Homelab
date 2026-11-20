# Phase 4 — Wazuh Endpoint Monitoring and Agent Enrollment

## Overview

This phase extends the existing Wazuh 4.14.10 deployment on Proxmox VE by enrolling two virtualized endpoints: a Kali GNU/Linux VM and a Windows 11 Pro VM running under VirtualBox.

**Objective:** Install and register endpoint agents and verify that each agent establishes an active connection with the Wazuh manager.

## Environment

| Component | Observed configuration |
|---|---|
| Security platform | Wazuh 4.14.10 |
| Wazuh host | Proxmox VE, existing Wazuh virtual appliance |
| Linux endpoint | Kali GNU/Linux 2025.2, agent `Kali1` |
| Windows endpoint | Windows 11 Pro, agent `Win11` |
| Endpoint virtualization | Oracle VirtualBox |
| Agent group | `default` |

## Implementation and verification

### 1. Configure the Linux endpoint agent

The Wazuh agent deployment interface was used to select a Linux installation package, assign a manager address, and specify an agent name. Wazuh generated the installation and service-start instructions for the Kali VM.

![Kali agent deployment configuration](../screenshots/02-endpoint-monitoring/01-kali-agent-configuration.png)

**Evidence:** The Linux deployment configuration was prepared for agent registration.

The Kali Linux VM was used to download and install the Wazuh agent package, then enable and start the agent service with `systemctl`.

![Kali VM running the Wazuh agent setup](../screenshots/02-endpoint-monitoring/06-kali-vm-agent-installation.png)

**Verification:** The terminal shows the installation commands completing and the agent service being started; Wazuh manager connectivity was verified separately in the dashboard.

### 2. Verify Kali connectivity

After the Linux agent setup, the Wazuh Endpoints page listed `Kali1` as **Active**, running agent version **4.14.10**.

![Kali agent active in Wazuh](../screenshots/02-endpoint-monitoring/02-kali-agent-active.png)

**Verification:** Wazuh recognized an active Linux agent. This establishes endpoint communication, but does not by itself verify collection of a particular security event.

### 3. Install and start the Windows 11 agent

A Windows 11 Pro virtual machine was configured as the second monitored endpoint. The Windows agent installation was performed using an elevated PowerShell session. The agent service was subsequently started and the terminal reported that it started successfully.

![Windows agent service start](../screenshots/02-endpoint-monitoring/03-windows-agent-service-start.png)

**Verification:** The Windows service-start command returned a success message. Agent connection status was checked separately in Wazuh.

### 4. Observe initial Windows agent registration

The Wazuh Endpoints view showed both agent records, with `Kali1` **Active** and `Win11` initially **Pending**.

![Windows agent initially pending](../screenshots/02-endpoint-monitoring/04-windows-agent-pending.png)

**Observation:** The agent had been registered, but its active connection was not yet confirmed at this stage.

### 5. Confirm both endpoints are active

A later Wazuh Endpoints view showed **2 Active agents, 0 Pending, and 0 Disconnected**. Both `Kali1` and `Win11` were listed with Wazuh agent version **4.14.10**.

![Both agents active](../screenshots/02-endpoint-monitoring/05-both-agents-active.png)

**Verification:** Both the Kali Linux and Windows 11 agents were actively communicating with the Wazuh server.

## Results

- [x] Configure Linux agent deployment in Wazuh
- [x] Register Kali Linux endpoint and verify Active status
- [x] Install/start Windows 11 agent service
- [x] Observe Windows registration progress from Pending to Active
- [x] Verify both endpoints Active in the Wazuh dashboard
- [ ] Demonstrate ingestion of a specific Windows security event
- [ ] Demonstrate ingestion of a specific Linux security event
- [ ] Investigate and classify a controlled security alert

## Technical observations

- Wazuh distinguishes registered agents from actively connected agents: **Pending** is not equivalent to successful monitoring.
- A successful local Windows service start is useful evidence, but the **Active** status in the Wazuh dashboard provides separate confirmation of manager communication.
- Endpoint enrollment and connectivity are foundational milestones; meaningful SOC detection work also requires verifying the contents and context of ingested events.

## Next steps

1. Verify that the Windows endpoint produces a testable security event and that the event is visible in Wazuh.
2. Verify Linux log ingestion, including a controlled authentication or file-integrity event.
3. Record event timestamps, rule IDs, severity, agent identity, and relevant source data.
4. Document a first investigation, including true/false-positive assessment and MITRE ATT&CK mapping when applicable.
5. Explore a custom detection rule or a small automation script after collecting baseline events.

## Publication review

Screenshots have been cropped and selected to minimize unrelated desktop content; some local-address information has been obscured. Check every image for remaining hostnames, account information, and other details before publishing the repository.
