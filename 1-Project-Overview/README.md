# Windows Security Event Log Monitoring and Analysis Using Wazuh SIEM

## 1. Project Introduction

Windows Security Event Log Monitoring and Analysis Using Wazuh SIEM is a practical cybersecurity project focused on monitoring, collecting, analyzing, and investigating Windows security events using an open-source Security Information and Event Management (SIEM) platform.

The project uses a Windows 10 virtual machine as the monitored endpoint and an Ubuntu-based Wazuh server for centralized security monitoring.

The main objective is to understand how security events are generated in Windows, how Wazuh collects these events, and how security analysts investigate suspicious activities through SIEM alerts.

## 2. Problem Statement

Organizations use Windows systems to manage sensitive information and business operations. Unauthorized login attempts, suspicious process execution, and other security-related activities can create security risks.

Without centralized monitoring, identifying and investigating these activities can be difficult.

This project demonstrates how Wazuh SIEM can help collect Windows security logs, detect selected activities, and provide visibility into endpoint security events.

## 3. Project Objectives

- Monitor Windows security events in real time or near real time.
- Configure Wazuh Agent on a Windows endpoint.
- Establish communication between Wazuh Agent and Wazuh Manager.
- Collect and analyze Windows Security Event Logs.
- Monitor successful login events (Event ID 4624).
- Investigate failed login events (Event ID 4625).
- Monitor process creation events (Event ID 4688).
- Configure and test custom Wazuh detection rules.
- Analyze security alerts through the Wazuh dashboard.

## 4. Theoretical Background

### What is SIEM?

Security Information and Event Management (SIEM) is a security solution that collects, centralizes, analyzes, and monitors security-related log data from multiple systems.

SIEM platforms help security teams identify suspicious activities and investigate potential security incidents.

### What is Wazuh?

Wazuh is an open-source security platform that provides security monitoring, log analysis, threat detection, and endpoint monitoring capabilities.

### What are Windows Security Event Logs?

Windows Security Event Logs record security-related activities such as user authentication, account management, and process creation.

Important Event IDs covered in this project:

| Event ID | Description |
|---|---|
| 4624 | Successful Logon |
| 4625 | Failed Logon |
| 4688 | Process Creation |

## 5. Tools and Technologies

| Tool | Purpose |
|---|---|
| Wazuh SIEM | Centralized security monitoring |
| Ubuntu Linux | Wazuh server environment |
| Windows 10 | Monitored endpoint |
| Wazuh Agent | Windows event collection |
| Oracle VirtualBox | Virtual machine environment |
| Windows Event Viewer | Security log investigation |

## 6. Lab Environment

The project uses the following virtual lab:

- Ubuntu VM – Wazuh Manager, Indexer and Dashboard.
- Windows 10 VM – Endpoint for generating security events.
- Wazuh Agent – Installed on Windows 10.
- VirtualBox – Used to run and manage virtual machines.

## 7. Project Implementation

The project implementation includes:

1. Setting up the virtual lab environment.
2. Installing and configuring Wazuh.
3. Installing and connecting the Windows Wazuh Agent.
4. Configuring Windows Security Event Log collection.
5. Generating and monitoring Event ID 4624.
6. Generating and investigating Event ID 4625.
7. Enabling and monitoring Event ID 4688.
8. Creating and testing custom Wazuh rules.
9. Investigating generated alerts.
10. Documenting testing results.

## 8. Expected Outcomes

- Understanding of SIEM architecture and operations.
- Practical experience with Wazuh Agent and Manager.
- Knowledge of Windows Security Event IDs.
- Experience with security log collection and analysis.
- Understanding of custom detection rules.
- Practical exposure to SOC monitoring and alert investigation.

## 9. Skills Demonstrated

- SIEM Monitoring
- Windows Security Log Analysis
- Event ID Investigation
- Wazuh Configuration
- Security Alert Analysis
- Log Collection and Monitoring
- Basic Incident Investigation

## 10. Conclusion

This project demonstrates how Wazuh SIEM can be used to monitor and analyze Windows security events in a virtual lab environment.

Through practical implementation, the project provides hands-on experience with endpoint monitoring, security event investigation, and SIEM-based alert analysis.

These activities build foundational technical skills relevant to SOC Analyst and Cybersecurity Analyst roles.

---

**Project Category:** Cybersecurity / SIEM / SOC Monitoring

**Platform:** Wazuh SIEM and Windows 10

**Environment:** VirtualBox Lab