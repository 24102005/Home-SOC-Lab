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

## 6. Testing and Validation

FIM functionality is tested using controlled file operations inside the monitored Downloads directory.

| Test | Action | Expected Detection |
|---|---|---|
| File creation | Create a new `.txt` file | File added |
| File modification | Edit an existing `.txt` file | File modified |
| File deletion | Delete an existing `.txt` file | File deleted |

The generated events are verified through the Wazuh File Integrity Monitoring dashboard.

## 7. Security Significance

FIM helps security analysts identify unexpected changes to files that may indicate:

- Unauthorized file modifications
- Suspicious file creation
- Potential malware activity
- Changes to sensitive startup locations
- Possible persistence-related activity

FIM alerts provide visibility into file changes but do not independently establish that an activity is malicious.

## 8. Evidence

Screenshots demonstrating the implementation are stored in:

`screenshots/fim/`

Evidence includes:
- Wazuh agent status
- FIM configuration
- File creation detection
- File modification detection
- File deletion detection

## 9. Future Improvements

- Monitor additional sensitive Windows directories.
- Enable Windows Sysmon integration.
- Develop custom Wazuh detection rules.
- Correlate FIM events with endpoint security events.
- Investigate suspicious file changes through incident response workflows.

## 10. References

- [Wazuh File Integrity Monitoring](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html)
- [Wazuh FIM Configuration](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/basic-settings.html)
- [Wazuh FIM How It Works](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/how-it-works.html)
