# 02. Lab Setup and Architecture

## 1. Introduction

This section explains the virtual lab environment used to implement Windows Security Event Log Monitoring and Analysis using Wazuh SIEM.

The lab consists of an Ubuntu server running Wazuh components and a Windows 10 endpoint monitored through the Wazuh Agent.

Oracle VirtualBox is used to create and manage the virtual machines.

## 2. Lab Architecture

The lab architecture contains the following components:

### Ubuntu Linux – Wazuh Server

Ubuntu acts as the centralized SIEM server.

Components:
- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard

Responsibilities:
- Receive security events from Windows endpoints.
- Analyze collected security logs.
- Apply detection rules.
- Generate security alerts.
- Display alerts through the Wazuh Dashboard.

### Windows 10 – Monitored Endpoint

Windows 10 acts as the monitored endpoint.

Responsibilities:
- Generate Windows Security Events.
- Maintain Security Event Logs.
- Run the Wazuh Agent.
- Forward configured event data to the Wazuh Manager.

### Oracle VirtualBox

VirtualBox provides the virtualization environment for running Ubuntu and Windows 10 as separate virtual machines.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Oracle VirtualBox | Virtualization |
| Ubuntu Linux | Wazuh server operating system |
| Windows 10 | Monitored endpoint |
| Wazuh Manager | Security event analysis |
| Wazuh Indexer | Security data indexing and storage |
| Wazuh Dashboard | Security monitoring interface |
| Wazuh Agent | Endpoint event collection |

## 4. Virtual Machine Configuration

The following table describes the lab configuration.

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Server OS | Ubuntu Linux |
| Endpoint OS | Windows 10 |
| SIEM Platform | Wazuh |
| Agent | Wazuh Windows Agent |
| Network | VirtualBox virtual network |

Note: Actual CPU, RAM, disk and network adapter values should be documented according to the VM configuration.

## 5. Network Architecture

The Ubuntu Wazuh server and Windows endpoint communicate through the configured VirtualBox network.

The Windows Wazuh Agent forwards collected events to the Wazuh Manager.

Important Wazuh communication ports:

| Port | Protocol | Purpose |
|---|---|---|
| 1514 | TCP/UDP | Agent communication |
| 1515 | TCP | Agent enrollment |
| 443 | TCP | Wazuh Dashboard access |
| 55000 | TCP | Wazuh API |

Actual connectivity and port usage depend on the configured Wazuh deployment.

## 6. IP Address Configuration

IP addresses are used to establish communication between the Windows endpoint and Ubuntu Wazuh server.

Document the actual addresses used in your lab:

| Machine | IP Address | Role |
|---|---|---|
| Ubuntu Wazuh Server | [Enter actual IP] | SIEM Server |
| Windows 10 | [Enter actual IP] | Monitored Endpoint |

To check the Windows IP address:

```cmd
ipconfig
```

To check the Ubuntu IP address:

```bash
ip addr
```

To test connectivity from Windows:

```cmd
ping <WAZUH_SERVER_IP>
```

Replace the placeholder with the actual Ubuntu server IP.

## 7. Lab Setup Procedure

### Step 1: Install Oracle VirtualBox

Install Oracle VirtualBox to create the virtual machine environment.

### Step 2: Configure Ubuntu VM

- Create an Ubuntu virtual machine.
- Install Ubuntu Linux.
- Configure network connectivity.
- Install Wazuh Manager, Indexer and Dashboard.

### Step 3: Configure Windows 10 VM

- Create a Windows 10 virtual machine.
- Complete the Windows installation.
- Configure network connectivity.
- Verify the IP address.

### Step 4: Configure Network Communication

- Configure the VirtualBox network adapters.
- Verify IP addressing.
- Test communication between both virtual machines.
- Ensure required Wazuh ports are reachable.

### Step 5: Prepare the Monitoring Environment

Prepare the Windows endpoint for Wazuh Agent installation and security event collection.

## 8. Architecture Workflow

1. Windows 10 generates security events.
2. Windows Security Event Logs record these activities.
3. Wazuh Agent collects configured event data.
4. Wazuh Manager receives and analyzes the events.
5. Wazuh Indexer stores and indexes security data.
6. Wazuh Dashboard displays searchable events and alerts.

## 9. Practical Verification

Windows IP verification:

```cmd
ipconfig
```

Ubuntu IP verification:

```bash
ip addr
```

Windows connectivity test:

```cmd
ping <WAZUH_SERVER_IP>
```

Ubuntu connectivity test:

```bash
ping <WINDOWS_IP>
```

Verify that the virtual machines can communicate according to the configured network rules.

## 10. Screenshots

Add actual screenshots of:

1. VirtualBox virtual machines.
2. Ubuntu Wazuh server.
3. Windows 10 virtual machine.
4. VirtualBox network adapter settings.
5. IP address configuration.
6. Lab architecture diagram.

## 11. Observations

Record:
- Virtual machines successfully configured.
- Ubuntu Wazuh server prepared.
- Windows 10 endpoint prepared.
- IP addressing verified.
- Network connectivity tested.

Update these observations according to actual test results.

## 12. Conclusion

The virtual lab environment provides the foundation for Windows endpoint security monitoring using Wazuh SIEM.

The configured architecture enables centralized security event collection, analysis and alert investigation in subsequent project stages.

---

**Project:** Windows Security Event Log Monitoring and Analysis Using Wazuh SIEM

**Section:** Lab Setup and Architecture