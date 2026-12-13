# 07. Event ID 4688 – Process Creation Monitoring

## 1. Introduction

Event ID 4688 is a Windows Security Event generated whenever a new process is created.

Process monitoring is an important part of endpoint security because attackers may execute suspicious programs, scripts, or unauthorized applications on compromised systems.

In this project, Windows process creation events are monitored through Windows Event Viewer and Wazuh SIEM.

## 2. Theoretical Background

### What is Event ID 4688?

Event ID 4688 indicates that a new process has been created on a Windows system.

It is recorded in:

Windows Event Viewer → Windows Logs → Security.

### What is a Process?

A process is an instance of a running program.

Examples:
- Notepad.exe
- PowerShell.exe
- CMD.exe
- Explorer.exe

### Why is Process Monitoring Important?

Security analysts use process monitoring to:

- Identify newly executed programs.
- Investigate suspicious process activity.
- Monitor command-line execution.
- Identify unusual parent-child process relationships.
- Support endpoint threat investigation.

## 3. Important Event Details

| Field | Description |
|---|---|
| Event ID | 4688 |
| New Process Name | Executable path |
| New Process ID | Identifier of the created process |
| Creator Process Name | Parent process information |
| Process Command Line | Command used to launch the process, if auditing is configured |
| Subject Account | Account that initiated the process |
| Token Elevation Type | Process token elevation information |

Not every field is available in every event.

## 4. Tools Required

- Windows 10
- Windows Event Viewer
- Local Security Policy
- Wazuh Agent
- Ubuntu Wazuh Server
- Wazuh Dashboard
- PowerShell

## 5. Practical Implementation

### Step 1: Enable Process Creation Auditing

Open Local Security Policy:

```text
secpol.msc
```

Navigate to:

```text
Advanced Audit Policy Configuration
→ System Audit Policies
→ Detailed Tracking
→ Audit Process Creation
```

Enable Success auditing.

### Step 2: Enable Command-Line Auditing

Navigate to:

```text
Administrative Templates
→ System
→ Audit Process Creation
```

Enable:

Include command line in process creation events.

Alternatively, the corresponding Group Policy setting can be configured through the Local Group Policy Editor.

Command-line auditing may record sensitive arguments. Avoid using real passwords or secrets in test commands.

### Step 3: Generate a Process Creation Event

Open PowerShell and execute a harmless command:

```powershell
notepad.exe
```

This creates a new process.

### Step 4: Open Event Viewer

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

### Step 5: Filter Event ID 4688

Select Filter Current Log.

Enter:

```text
4688
```

Click OK.

Identify the newly generated process creation event.

### Step 6: Analyze Event Details

Open an Event ID 4688 record.

Examine:

- New Process Name
- New Process ID
- Creator Process Name
- Process Command Line
- Subject Account
- Token Elevation Type

Record the actual values from your Windows event.

### Step 7: Verify in Wazuh Dashboard

Open the Wazuh Dashboard.

Navigate to:

```text
Threat Hunting → Events
```

Search:

```text
win.system.eventID:4688
```

Review the collected process creation event.

## 6. Security Investigation

When investigating process creation, a SOC analyst should:

1. Identify the executable path.
2. Examine the process creation timestamp.
3. Identify the user account.
4. Review the parent process.
5. Examine the command line, if available.
6. Determine whether the process is expected.
7. Correlate with other security events.
8. Document investigation findings.

A process creation event alone does not prove malicious activity.

## 7. Practical Testing

| Test | Expected Result |
|---|---|
| Enable process auditing | Audit policy configured |
| Execute Notepad | New process created |
| Event Viewer | Event ID 4688 generated |
| Command-line auditing | Command line available when configured |
| Wazuh Agent | Event collected |
| Wazuh Dashboard | Event searchable |

## 8. Screenshots

Include actual screenshots of:

1. Audit Process Creation policy.
2. Process execution using PowerShell.
3. Event ID 4688 in Event Viewer.
4. Process Command Line information.
5. Wazuh event details.

## 9. Observations

Document:

- Process creation auditing enabled.
- New process successfully executed.
- Event ID 4688 generated.
- Process information analyzed.
- Wazuh event collection verified.

## 10. Security Importance

Process creation monitoring helps identify:

- Unexpected program execution.
- Suspicious command-line activity.
- Unauthorized application execution.
- Unusual parent-child process relationships.
- Potential malicious scripts and programs.

## 11. Conclusion

Event ID 4688 provides visibility into process creation activities on Windows systems.

By collecting and analyzing these events through Wazuh SIEM, security analysts can investigate endpoint execution activities and improve threat detection capabilities.

---

**Project:** Windows Security Event Log Monitoring and Analysis Using Wazuh SIEM

**Section:** Event ID 4688 – Process Creation Monitoring