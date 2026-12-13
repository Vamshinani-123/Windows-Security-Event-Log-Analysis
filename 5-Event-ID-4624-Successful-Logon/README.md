# 05. Event ID 4624 – Successful Logon Monitoring

## 1. Introduction

Event ID 4624 is a Windows Security Event generated when a logon session is successfully created.

Monitoring successful authentication activities is important for understanding user access patterns and investigating potentially unauthorized access.

In this project, Event ID 4624 is monitored using Windows Event Viewer and Wazuh SIEM.

## 2. Theoretical Background

### What is Event ID 4624?

Event ID 4624 indicates that a user or account successfully authenticated and a logon session was created on a Windows system.

It is recorded in:

Windows Event Viewer → Windows Logs → Security.

### Why is Event ID 4624 Important?

Security analysts use this event to:

- Monitor successful user logins.
- Identify account access activity.
- Investigate unexpected login activity.
- Review logon types.
- Correlate authentication events with other security logs.

## 3. Important Event Details

When analyzing Event ID 4624, examine the following fields:

| Field | Description |
|---|---|
| Event ID | 4624 |
| Account Name | User account involved |
| Account Domain | Account domain |
| Logon Type | Type of authentication session |
| Logon ID | Identifier for the logon session |
| Source Network Address | Source IP, when available |
| Workstation Name | Workstation information, when available |
| Authentication Package | Authentication method |

Some fields may be unavailable depending on the logon scenario.

## 4. Windows Logon Types

| Logon Type | Description |
|---|---|
| 2 | Interactive Logon |
| 3 | Network Logon |
| 4 | Batch Logon |
| 5 | Service Logon |
| 7 | Unlock Workstation |
| 8 | NetworkCleartext |
| 9 | NewCredentials |
| 10 | Remote Interactive Logon |
| 11 | Cached Interactive Logon |

Logon Type helps analysts understand how a user accessed the system.

## 5. Tools Required

- Windows 10
- Windows Event Viewer
- Wazuh Agent
- Ubuntu Wazuh Server
- Wazuh Dashboard
- PowerShell

## 6. Practical Implementation

### Step 1: Enable Successful Logon Auditing

Open Local Security Policy:

```text
secpol.msc
```

Navigate to:

```text
Advanced Audit Policy Configuration
→ System Audit Policies
→ Logon/Logoff
→ Audit Logon
```

Enable Success auditing.

### Step 2: Generate a Successful Logon

Log out of Windows and sign in again using a valid account.

Windows should record a successful logon event.

### Step 3: Open Event Viewer

Press:

```text
Win + R
```

Enter:

```text
eventvwr.msc
```

Navigate to:

```text
Windows Logs → Security
```

### Step 4: Filter Event ID 4624

Select Filter Current Log.

Enter:

```text
4624
```

Click OK.

Review the generated successful logon events.

### Step 5: Analyze Event Details

Open an Event ID 4624 record.

Inspect:

- Account Name
- Logon Type
- Logon ID
- Account Domain
- Source Network Address
- Authentication Package

Record the actual values from your event.

### Step 6: Verify in Wazuh Dashboard

Open the Wazuh Dashboard.

Navigate to:

```text
Threat Hunting → Events
```

Search for:

```text
win.system.eventID:4624
```

Inspect the collected Windows event and its available fields.

Note: Field names and dashboard navigation can vary by Wazuh version.

## 7. Practical Analysis

Example investigation:

If an unexpected successful login occurs, a SOC analyst should:

1. Identify the account involved.
2. Check the event timestamp.
3. Review the logon type.
4. Investigate source IP information, if available.
5. Correlate with nearby failed logon events.
6. Determine whether the login is expected or suspicious.

A successful login alone does not indicate malicious activity.

## 8. Screenshots

Include actual screenshots of:

1. Successful login activity.
2. Event ID 4624 in Event Viewer.
3. Event details and Logon Type.
4. Event ID 4624 in Wazuh.
5. Wazuh event details.

## 9. Observations

Document:

- Successful logon event generated.
- Event ID 4624 identified.
- Logon Type examined.
- Account information analyzed.
- Wazuh event collection verified.

## 10. Security Importance

Monitoring successful logons helps security analysts understand account access patterns and identify unusual authentication activity.

It is also useful when correlating successful access with suspicious events such as repeated failed logons.

## 11. Conclusion

Event ID 4624 provides valuable information about successful authentication activity on Windows systems.

Through Windows Event Viewer and Wazuh SIEM, security analysts can collect, monitor and investigate successful logon events as part of endpoint security monitoring.

---

**Project:** Windows Security Event Log Monitoring and Analysis Using Wazuh SIEM

**Section:** Event ID 4624 – Successful Logon Monitoring