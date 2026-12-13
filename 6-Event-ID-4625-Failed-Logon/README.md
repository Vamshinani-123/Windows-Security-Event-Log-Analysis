# 06. Event ID 4625 – Failed Logon Monitoring

## 1. Introduction

Event ID 4625 is a Windows Security Event generated when a logon attempt fails.

Monitoring failed authentication attempts is important for identifying suspicious login activities, repeated authentication failures, and possible brute-force attempts.

In this project, Event ID 4625 is generated, collected, and investigated using Windows Event Viewer and Wazuh SIEM.

## 2. Theoretical Background

### What is Event ID 4625?

Event ID 4625 indicates that a logon attempt failed on a Windows system.

It is recorded in:

Windows Event Viewer → Windows Logs → Security.

### Why is Event ID 4625 Important?

Security analysts use this event to:

- Monitor failed login attempts.
- Identify repeated authentication failures.
- Investigate incorrect credentials.
- Identify suspicious account access attempts.
- Support brute-force attack detection.

A single failed login does not necessarily indicate an attack.

## 3. Important Event Details

| Field | Description |
|---|---|
| Event ID | 4625 |
| Account Name | Account used in the login attempt |
| Logon Type | Authentication method |
| Failure Reason | Reason for authentication failure |
| Status | Failure status code |
| Sub Status | Additional failure information |
| Workstation Name | Workstation information |
| Source Network Address | Source IP, when available |

## 4. Common Logon Types

| Logon Type | Description |
|---|---|
| 2 | Interactive Logon |
| 3 | Network Logon |
| 4 | Batch Logon |
| 5 | Service Logon |
| 7 | Unlock Workstation |
| 10 | Remote Interactive Logon |

## 5. Common Failure Information

| Status Code | Meaning |
|---|---|
| 0xC0000064 | User account does not exist |
| 0xC000006A | Incorrect password |
| 0xC000006D | Bad username or authentication information |
| 0xC0000234 | Account locked out |

The exact status and substatus should be checked in the actual event record.

## 6. Tools Required

- Windows 10
- Windows Event Viewer
- Wazuh Agent
- Ubuntu Wazuh Server
- Wazuh Dashboard
- PowerShell

## 7. Practical Implementation

### Step 1: Enable Failed Logon Auditing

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

Enable Failure auditing.

### Step 2: Generate a Failed Logon Event

On your own Windows test VM, perform a controlled login attempt using an incorrect password for an existing test account.

Do not repeatedly attempt incorrect logins.

### Step 3: Open Windows Event Viewer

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

### Step 4: Filter Event ID 4625

Select Filter Current Log.

Enter:

```text
4625
```

Click OK.

Identify the failed authentication event.

### Step 5: Analyze Event Details

Open the Event ID 4625 record.

Inspect:

- Account Name
- Logon Type
- Failure Reason
- Status
- Sub Status
- Workstation Name
- Source Network Address

Record the actual values.

### Step 6: Verify Event in Wazuh

Open the Wazuh Dashboard.

Navigate to:

```text
Threat Hunting → Events
```

Search:

```text
win.system.eventID:4625
```

Inspect the event details and confirm that the Windows endpoint's event was collected.

## 8. Security Investigation

When investigating a failed logon event, a SOC analyst should:

1. Identify the attempted account.
2. Check the event timestamp.
3. Examine the failure reason.
4. Review the logon type.
5. Identify source network information, if available.
6. Check whether multiple failures occurred.
7. Correlate failed logons with subsequent successful logons.
8. Determine whether the activity is legitimate or suspicious.

## 9. Practical Testing

| Test | Expected Result |
|---|---|
| Incorrect password | Failed logon |
| Windows Event Viewer | Event ID 4625 |
| Failure reason | Recorded in event details |
| Wazuh Agent | Collects configured event |
| Wazuh Dashboard | Event searchable |

## 10. Screenshots

Include actual screenshots of:

1. Controlled failed login test.
2. Event ID 4625 in Event Viewer.
3. Failure Reason and Status fields.
4. Event ID 4625 in Wazuh.
5. Wazuh event investigation details.

## 11. Observations

Document:

- Failed authentication event generated.
- Event ID 4625 identified.
- Failure reason investigated.
- Account and logon information examined.
- Event collection verified in Wazuh.

## 12. Security Importance

Monitoring failed logon events helps organizations identify:

- Repeated authentication failures.
- Suspicious account access attempts.
- Potential brute-force activity.
- Unauthorized login attempts.
- Possible account compromise indicators.

## 13. Conclusion

Event ID 4625 provides important information about unsuccessful authentication attempts on Windows endpoints.

By collecting and analyzing these events through Wazuh SIEM, security analysts can investigate suspicious login activity and improve endpoint security monitoring.

---

**Project:** Windows Security Event Log Monitoring and Analysis Using Wazuh SIEM

**Section:** Event ID 4625 – Failed Logon Monitoring