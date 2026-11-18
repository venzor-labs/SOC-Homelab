# Wazuh Deployment on Proxmox VE

## Scope

This document records the deployment of the Wazuh 4.14.10 virtual appliance on a Proxmox VE 9.1.4 host, as captured in a screen recording made on November 16, 2026. The screenshots document the virtual machine deployment, startup, connectivity checks, and initial dashboard access. They do **not** establish that endpoint monitoring, alert triage, or all service health checks are complete.

## Deployment evidence

### 1. Review existing virtualization environment
![Proxmox environment](screenshots/01-wazuh-deployment/01-proxmox-environment.png)

The recording shows the Proxmox node and its existing virtual machines. The Wazuh appliance was deployed as VM **103**.

### 2. Import the Wazuh appliance disk
![Completed disk import](screenshots/01-wazuh-deployment/02-disk-import-complete.png)

The Wazuh **4.14.10 OVA** was downloaded from the official Wazuh packages host and extracted to obtain its VMDK image. The Proxmox shell shows the subsequent import completing successfully onto configured `local` storage, transferring a 50 GiB virtual disk.

### 3. Configure virtual machine boot order
![VM boot order](screenshots/01-wazuh-deployment/03-vm-boot-order.png)

The VM's boot-order configuration was reviewed to boot from the imported appliance disk.

### 4. Boot the Wazuh appliance
![Appliance console](screenshots/01-wazuh-deployment/04-wazuh-appliance-boot.png)

The appliance displayed the Wazuh console banner after booting. This confirms that the imported system image started in the Proxmox VM.

### 5. Check network and dashboard access
![Dashboard troubleshooting](screenshots/01-wazuh-deployment/05-dashboard-connection-troubleshooting.png)

An initial browser connection was refused. The recording shows troubleshooting around appliance access and network configuration before a later successful browser connection.

### 6. Verify dashboard access
![Wazuh dashboard](screenshots/01-wazuh-deployment/06-wazuh-dashboard.png)

The recording concludes with the Wazuh dashboard displayed in a browser. **Dashboard access is verified**; agent enrollment, event ingestion, and alert investigations remain separate follow-up milestones.

## Troubleshooting summary

| Observation | Outcome |
| --- | --- |
| Initial browser connection refused | Dashboard subsequently displayed in browser |

## Next verification tasks

- [ ] Confirm `wazuh-dashboard`, `wazuh-manager`, and `wazuh-indexer` service health.
- [ ] Record exact VM CPU, memory, storage and network configuration from Proxmox.
- [ ] Enroll a dedicated test endpoint.
- [ ] Validate endpoint events are arriving in Wazuh.
- [ ] Investigate and document a controlled security alert.

> Evidence note: Images were extracted from the user's screen recording. Browser address bars and taskbars have been cropped. Review all screenshots before publishing, particularly private hostnames, local network details and account identifiers. Do not upload the original recording without checking for secrets and credentials.
