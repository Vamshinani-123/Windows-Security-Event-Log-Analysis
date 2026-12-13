# 04. Windows Security Event Collection

## 1. Introduction

Windows Security Event Collection is an important part of endpoint security monitoring.

Windows operating systems generate security events whenever authentication, account management, process execution, and other security-related activities occur.

In this project, Windows Security Event Logs are collected using the Wazuh Agent and forwarded to the centralized Wazuh Manager for analysis.

## 2. Theoretical Background

### What is Windows Event Viewer?

Windows Event Viewer is a built-in Windows utility used to view and analyze system, application, and security-related events.

It helps administrators and security analysts investigate activities occurring on Windows endpoints.

### What are Windows Security Logs?

Windows Security Logs record security-related activities such as:

- Successful user authentication.
- Failed authentication attempts.
- Process creation.
- Account management activities.
- Security policy changes.

### What is Event Collection?

Event collection is the process of gathering security-related logs from an endpoint and forwarding them to a centralized monitoring platform.

Wazuh Agent collects configured Windows events and sends them to Wazuh Manager.

## 3. Important Windows Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful Logon |
| 4625 | Failed Logon |
| 4688 | Process Creation |
| 4634 | Account Logoff |
| 4648 | Logon Using Explicit Credentials |
| 4672 | Special Privileges Assigned to New Logon |

These event IDs provide useful information for security monitoring and investigation.

## 4. Tools Required

| Tool | Purpose |
|---|---|
| Windows Event Viewer | View Windows event logs |
| Windows 10 | Generate security events |
| Wazuh Agent | Collect endpoint logs |
| Wazuh Manager | Analyze collected events |
| Wazuh Dashboard | View security alerts |

## 5. Practical Implementation

### Step 1: Open Windows Event Viewer

Press:

```text
Win + R
```

Enter:

```text
eventvwr.msc
```

Click OK.

### Step 2: Navigate to Security Logs

Open:

```text
Event Viewer
  → Windows Logs
      → Security
```

The Security log contains authentication and other security-related events.

### Step 3: Identify Event IDs

Select an event and open its details.

Observe:

- Event ID
- Date and Time
- Account Name
- Logon Type
- Computer Name
- Event Description

### Step 4: Configure Audit Policies

Open Local Security Policy:

```text
secpol.msc
```

Navigate to:

```text
Advanced Audit Policy Configuration
  → System Audit Policies
      → Logon/Logoff
```

Configure the relevant audit subcategories:

- Audit Logon
- Audit Process Creation under Detailed Tracking

Enable successful and failed auditing where appropriate.

Note: Available policy options depend on the Windows edition and configuration.

### Step 5: Verify Wazuh Agent Event Collection

Open the Wazuh Agent configuration file:

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Check the Windows EventChannel configuration.

Example:

```xml
<localfile>
  <location>Security</location>
  <log_format>eventchannel</log_format>
</localfile>
```

This configuration tells the Wazuh Agent to collect events from the Windows Security channel.

Do not add duplicate entries if the existing configuration already collects this channel.

### Step 6: Restart Wazuh Agent

Open PowerShell as Administrator:

```powershell
Restart-Service WazuhSvc
```

Check the service:

```powershell
Get-Service WazuhSvc
```

### Step 7: Verify Events in Wazuh Dashboard

Open the Wazuh Dashboard.

Navigate to:

```text
Threat Hunting → Events
```

Search for Windows Security events and inspect the collected data.

The exact menu name may vary by Wazuh dashboard version.

## 6. Practical Verification

| Activity | Verification |
|---|---|
| Event Viewer access | Security channel opened |
| Security log generation | Events visible |
| Audit policy | Relevant auditing enabled |
| Agent service | Running |
| Event collection | Events received by Wazuh |
| Dashboard | Events searchable |

## 7. Screenshots

Include actual screenshots of:

1. Windows Event Viewer.
2. Windows Security Event Logs.
3. Audit Policy Configuration.
4. Wazuh Agent EventChannel configuration.
5. Wazuh Dashboard showing collected events.

## 8. Observations

Document:

- Windows Security logs were inspected.
- Relevant audit policies were configured.
- Wazuh Agent was configured to collect Security channel events.
- Agent service status was verified.
- Event collection was checked in the Wazuh Dashboard.

## 9. Security Importance

Windows Security Event Collection helps security analysts:

- Monitor authentication activities.
- Identify repeated failed login attempts.
- Investigate suspicious process execution.
- Detect unusual account activity.
- Maintain visibility into endpoint security events.

## 10. Conclusion

Windows Security Event Collection provides important information about endpoint activities.

By configuring Wazuh Agent to collect Windows Security Event Logs, the project establishes centralized visibility and supports further security event analysis using Wazuh SIEM.

---

**Project:** Windows Security Event Log Monitoring and Analysis Using Wazuh SIEM

**Section:** Windows Security Event Collection