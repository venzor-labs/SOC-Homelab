# Wazuh Deployment on Proxmox VE

## Overview

This document outlines the deployment and initial configuration of the **Wazuh 4.14.10 virtual appliance** within a **Proxmox VE 9.1.4** virtualization environment.

The objective of this deployment was to establish the central security monitoring infrastructure for the SOC Homelab project.

The deployment involved importing the Wazuh virtual appliance, configuring its virtual machine, establishing network connectivity, and verifying access to the Wazuh dashboard.

Endpoint monitoring, security event analysis, and incident investigations will be implemented in subsequent phases.

## Deployment Environment

| Component | Configuration |
|---|---|
| Hypervisor | Proxmox VE 9.1.4 |
| Virtual Machine | VM 103 — Wazuh |
| Security Platform | Wazuh 4.14.10 |
| Deployment Method | Official Wazuh virtual appliance (OVA) |
| Virtual Disk | 50 GiB |
| Storage | Proxmox `local` storage |
| Network | Virtual network interface with LAN connectivity |

## Deployment Process

### 1. Review Existing Virtualization Environment

**Objective:** Assess the existing Proxmox environment and prepare for deployment of the Wazuh virtual appliance.

The SOC Homelab is hosted within an existing Proxmox VE virtualization environment.

A dedicated virtual machine, **VM 103**, was configured to host the Wazuh security platform independently from other virtualized services.

![Proxmox environment](screenshots/01-wazuh-deployment/01-proxmox-environment.png)

**Outcome:** The existing virtualization environment was reviewed, and VM 103 was designated for the Wazuh deployment.

### 2. Import the Wazuh Virtual Appliance

**Objective:** Import the Wazuh virtual disk into Proxmox VE.

The official Wazuh 4.14.10 OVA was downloaded from the Wazuh package repository and extracted to obtain the virtual machine disk image (`.vmdk`).

The extracted disk image was imported into VM 103 using the Proxmox command-line interface.

```bash
qm importdisk 103 wazuh-4.14.10-disk-1.vmdk local --format qcow2
```

![Completed disk import](screenshots/01-wazuh-deployment/02-disk-import-complete.png)

**Verification:** The virtual disk import completed successfully, making the appliance disk available for attachment to the virtual machine.

**Outcome:** The Wazuh virtual appliance disk was successfully imported into Proxmox storage.

### 3. Configure Virtual Machine Boot Settings

**Objective:** Configure the virtual machine to boot from the imported Wazuh appliance disk.

Following the disk import, the virtual machine hardware configuration was reviewed to ensure the imported disk was attached and selected as the primary boot device.

![VM boot order](screenshots/01-wazuh-deployment/03-vm-boot-order.png)

**Outcome:** VM 103 was configured to boot from the Wazuh virtual appliance disk.

### 4. Boot the Wazuh Virtual Appliance

**Objective:** Verify that the imported appliance boots successfully within Proxmox.

VM 103 was started through the Proxmox management interface.

The virtual machine successfully initialized and displayed the Wazuh console login interface.

![Wazuh appliance console](screenshots/01-wazuh-deployment/04-wazuh-appliance-boot.png)

**Verification:** The Wazuh appliance completed its initial boot process and presented an interactive console.

**Outcome:** The Wazuh virtual appliance successfully started within the Proxmox environment.

### 5. Verify Network Connectivity

**Objective:** Confirm that the Wazuh appliance was accessible over the local network.

Network connectivity was reviewed to verify that the appliance had an active network interface and an assigned IP address.

Initial dashboard connectivity was tested through a web browser. Troubleshooting was performed to establish successful access to the web interface.

![Dashboard connectivity](screenshots/01-wazuh-deployment/05-dashboard-connection-troubleshooting.png)

**Outcome:** Network connectivity and dashboard accessibility were established.

### 6. Verify Wazuh Dashboard Access

**Objective:** Confirm successful access to the Wazuh web interface.

Following the initial deployment and connectivity configuration, the Wazuh dashboard was accessed through a web browser using HTTPS.

![Wazuh dashboard](screenshots/01-wazuh-deployment/06-wazuh-dashboard.png)

**Verification:** The Wazuh web interface loaded successfully, confirming that the dashboard was accessible over the network.

**Outcome:** The initial Wazuh deployment was completed, establishing the central security monitoring platform for the SOC Homelab.

## Deployment Results

The initial deployment successfully established a Wazuh virtual appliance within the existing Proxmox VE environment.

### Completed Tasks

- [x] Review the existing Proxmox virtualization environment
- [x] Create and configure a dedicated Wazuh virtual machine
- [x] Download and extract the official Wazuh virtual appliance
- [x] Import the Wazuh virtual disk into Proxmox
- [x] Configure virtual machine boot settings
- [x] Successfully boot the Wazuh appliance
- [x] Verify initial network connectivity
- [x] Access the Wazuh web dashboard

## Next Steps

The next phase will focus on configuring endpoint monitoring and validating security event collection.

- [ ] Verify Wazuh manager, indexer, and dashboard service health
- [ ] Deploy a dedicated Windows or Linux test endpoint
- [ ] Install and configure the Wazuh agent
- [ ] Verify endpoint registration and connectivity
- [ ] Collect and analyze security event logs
- [ ] Generate controlled security events
- [ ] Investigate alerts and document findings
- [ ] Map relevant detections to the MITRE ATT&CK framework

## Conclusion

The successful deployment of Wazuh on Proxmox VE establishes the foundation for a virtualized Security Operations Center.

The environment will be expanded to support endpoint monitoring, security event detection, alert investigation, and incident response exercises.

Subsequent phases will focus on developing practical security operations skills through controlled simulations, technical analysis, and documented investigations.
