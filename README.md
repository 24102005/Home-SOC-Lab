# Home SOC Lab: SIEM & File Integrity Monitoring

## Overview

A hands-on Security Operations Center (SOC) lab built using Wazuh SIEM, Ubuntu Linux, and Windows virtual machines. The project demonstrates endpoint monitoring, centralized security event collection, and real-time File Integrity Monitoring (FIM).

## Objectives

- Deploy a Wazuh SIEM environment using VirtualBox.
- Configure an Ubuntu VM as the Wazuh Manager.
- Connect a Windows VM using the Wazuh Agent.
- Implement File Integrity Monitoring on selected Windows directories.
- Detect file creation, modification, and deletion events.
- Visualize security events through the Wazuh dashboard.

## Lab Architecture

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| SIEM Manager | Ubuntu Linux |
| Endpoint | Windows VM |
| SIEM Platform | Wazuh |
| Monitoring | File Integrity Monitoring |
| Communication | Wazuh Agent-Manager |

## Implemented Features

### 1. Wazuh SIEM Deployment
- Deployed Wazuh Manager on Ubuntu.
- Connected a Windows endpoint using the Wazuh Agent.
- Verified agent connectivity through the Wazuh dashboard.

### 2. File Integrity Monitoring
- Configured Windows directories for monitoring.
- Enabled real-time monitoring for selected directories.
- Configured FIM alerts for newly detected files.
- Tested file activity and verified detection through the dashboard.

## Testing

The lab is being tested using controlled file operations:

- File creation
- File modification
- File deletion

## Repository Structure

```text
home-soc-lab-wazuh/
├── README.md
├── architecture/
├── configuration/
├── screenshots/
├── detection-rules/
└── incident-reports/
```

## Future Enhancements

- Windows Sysmon log integration.
- Custom Wazuh detection rules.
- Windows failed-login monitoring.
- Brute-force attack detection.
- Suricata IDS integration.
- MITRE ATT&CK technique mapping.
- Incident investigation and documentation.

## Disclaimer

This project is developed in an isolated virtual lab for educational and cybersecurity learning purposes. Any attack simulations will be performed only on authorized lab systems.


## File Integrity Monitoring (FIM)

Implemented real-time File Integrity Monitoring using Wazuh to detect file creation, modification, and deletion events on a Windows endpoint.

**Features:**
- Real-time monitoring of Windows Downloads and Startup directories.
- Detection of file creation, modification, and deletion.
- Centralized event collection through the Wazuh Manager.
- Security event visualization through the Wazuh dashboard.

**Implementation evidence:**

See the [FIM documentation](documentation/file-integrity-monitoring.md) for configuration, testing procedures, and screenshots.

![FIM File Added](screenshots/fim/file-added.png)

![FIM File Modified](screenshots/fim/file-modified.png)

![FIM File Deleted](screenshots/fim/file-deleted.png)

