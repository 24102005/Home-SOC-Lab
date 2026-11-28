# File Integrity Monitoring (FIM)

## 1. Overview

File Integrity Monitoring (FIM) is a security mechanism that monitors files and directories for unauthorized or unexpected changes.

This project implements real-time File Integrity Monitoring using Wazuh on a Windows endpoint connected to an Ubuntu-based Wazuh Manager.

The system detects:
- File creation
- File modification
- File deletion

## 2. Environment

| Component | Details |
|---|---|
| SIEM | Wazuh |
| Manager | Ubuntu Linux VM |
| Endpoint | Windows VM |
| Hypervisor | Oracle VirtualBox |
| Monitoring module | Wazuh Syscheck / FIM |
| Monitoring mode | Real-time |

## 3. Architecture

1. The Windows VM runs the Wazuh Agent.
2. The Wazuh Agent monitors configured directories.
3. FIM detects changes in monitored files.
4. The agent forwards security events to the Ubuntu Wazuh Manager.
5. The Wazuh dashboard displays the generated events.

## 4. Monitored Directories

The following Windows directories are configured for real-time monitoring:

- `C:\Users\<WINDOWS_USERNAME>\Downloads`
- `%PROGRAMDATA%\Microsoft\Windows\Start Menu\Programs\Startup`

The monitoring configuration uses the `realtime="yes"` attribute.

## 5. Configuration

Configuration file:

`C:\Program Files (x86)\ossec-agent\ossec.conf`

Relevant configuration:

```xml
<syscheck>
    <disabled>no</disabled>
    <frequency>43200</frequency>
    <scan_on_start>yes</scan_on_start>

    <directories realtime="yes">C:\Users\<WINDOWS_USERNAME>\Downloads</directories>

    <directories realtime="yes">%PROGRAMDATA%\Microsoft\Windows\Start Menu\Programs\Startup</directories>
</syscheck>
```

Note: This is a sanitized configuration example. Replace the username placeholder with the appropriate Windows account when configuring the endpoint.

After modifying the configuration, the Wazuh agent is restarted to apply the changes.
