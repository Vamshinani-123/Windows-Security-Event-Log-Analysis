# 03. Wazuh Agent Installation and Configuration

## 1. Introduction

The Wazuh Agent is an endpoint monitoring component installed on monitored systems such as Windows and Linux machines.

In this project, the Wazuh Agent is installed on a Windows 10 virtual machine to collect security-related event logs and forward them to the centralized Ubuntu Wazuh Manager.

The agent enables centralized monitoring and investigation of Windows security activities.

## 2. Theoretical Background

### What is Wazuh Agent?

Wazuh Agent is a lightweight software component that runs on an endpoint and collects security information for centralized analysis.

### Why is Wazuh Agent Required?

- Collects Windows Security Event Logs.
- Monitors endpoint activities.
- Forwards collected data to Wazuh Manager.
- Supports centralized security monitoring.
- Helps security analysts investigate endpoint activities.

### Wazuh Architecture

The communication process involves:

1. Wazuh Agent runs on Windows 10.
2. The agent collects configured event data.
3. The agent communicates with Wazuh Manager.
4. The manager analyzes incoming events.
5. Relevant alerts are displayed on the Wazuh Dashboard.

## 3. Tools Required

| Tool | Purpose |
|---|---|
| Windows 10 | Monitored endpoint |
| Ubuntu Linux | Wazuh server |
| Wazuh Agent | Endpoint monitoring |
| Wazuh Manager | Event analysis |
| Wazuh Dashboard | Monitoring interface |
| VirtualBox | Virtual lab environment |

## 4. Agent Communication Ports

| Port | Protocol | Purpose |
|---|---|---|
| 1514 | TCP/UDP | Agent communication |
| 1515 | TCP | Agent enrollment |

Port availability depends on the configured Wazuh deployment.

## 5. Practical Implementation

### Step 1: Download Wazuh Agent

Open the Wazuh Dashboard or official Wazuh documentation and obtain the Windows Agent installer.

Official website:

https://wazuh.com/

### Step 2: Install Wazuh Agent

Install the downloaded Windows Agent package.

During installation, configure:

- Wazuh Manager IP address.
- Agent name.
- Agent group, if required.

Use your actual Ubuntu Wazuh Manager IP address.

### Step 3: Configure Agent Connection

The Windows agent must know the address of the Wazuh Manager.

The manager address is configured in the agent configuration file.

Default Windows configuration path:

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

The manager configuration uses the following structure:

```xml
<client>
  <server>
    <address>YOUR_WAZUH_MANAGER_IP</address>
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
</client>
```

Note: Adapt the configuration to your existing file. Do not replace the complete configuration with this example.

### Step 4: Start Wazuh Agent Service

Open PowerShell as Administrator.

Check the service:

```powershell
Get-Service WazuhSvc
```

Start the service if it is stopped:

```powershell
Start-Service WazuhSvc
```

Restart the service after configuration changes:

```powershell
Restart-Service WazuhSvc
```

### Step 5: Verify Agent Status

Run:

```powershell
Get-Service WazuhSvc
```

Expected status:

```text
Status: Running
Name: WazuhSvc
```

If the service is already running, it does not need to be started again.

### Step 6: Verify Agent Connection

Open the Wazuh Dashboard.

Navigate to:

**Wazuh Dashboard → Endpoint Security → Agents**

Check whether the Windows endpoint is listed and its connection status is Active.

## 6. Troubleshooting

### Issue 1: Agent Service Not Running

Solution:

```powershell
Start-Service WazuhSvc
```

### Issue 2: Agent Not Connected

Check:

- Manager IP address.
- Network connectivity.
- Firewall configuration.
- Port 1514 availability.
- Agent configuration.
- Wazuh Manager service status.

### Issue 3: Agent Already Running

If PowerShell displays that the requested service has already been started, verify its status:

```powershell
Get-Service WazuhSvc
```

## 7. Practical Verification

Verify the following:

| Test | Expected Result |
|---|---|
| Agent installation | Successfully installed |
| Agent service | Running |
| Manager IP | Correctly configured |
| Network connectivity | Verified |
| Dashboard registration | Agent listed |
| Agent connection | Active |

Document the actual result of each test.

## 8. Screenshots

Include actual screenshots of:

1. Wazuh Agent installer.
2. Agent installation process.
3. Agent configuration.
4. PowerShell service status.
5. Windows endpoint listed in Wazuh Dashboard.
6. Active agent connection.

## 9. Observations

Record the following observations:

- Wazuh Agent installed on Windows 10.
- Agent service configured and running.
- Manager communication configured.
- Endpoint registration verified.
- Agent connection status checked through the dashboard.

## 10. Conclusion

The Wazuh Agent was configured on the Windows 10 endpoint to enable centralized security event collection and monitoring.

This configuration establishes communication between the monitored endpoint and the Wazuh Manager, providing the foundation for Windows Security Event Log analysis.

---

**Project:** Windows Security Event Log Monitoring and Analysis Using Wazuh SIEM

**Section:** Wazuh Agent Installation and Configuration