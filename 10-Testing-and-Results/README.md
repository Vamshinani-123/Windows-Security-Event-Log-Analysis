# 10. Testing and Results

## 1. Introduction

Testing and Results is an important phase of the Windows Security Event Log Monitoring project.

The purpose of testing is to verify whether Windows Security Events are generated, collected by the Wazuh Agent, processed by the Wazuh Manager, and displayed in the Wazuh Dashboard.

This section documents the practical test scenarios and their results.

## 2. Testing Objectives

- Verify Wazuh Agent connectivity.
- Verify Windows Security Event generation.
- Test successful logon monitoring.
- Test failed logon monitoring.
- Test process creation monitoring.
- Verify custom Wazuh rule functionality.
- Confirm event visibility in the dashboard.

## 3. Test Environment

| Component | Description |
|---|---|
| Operating System | Windows 10 |
| SIEM Server | Ubuntu Linux |
| SIEM Platform | Wazuh |
| Endpoint Agent | Wazuh Agent |
| Virtualization | Oracle VirtualBox |
| Monitoring Interface | Wazuh Dashboard |

## 4. Test Case 1 – Wazuh Agent Connectivity

### Objective

Verify that the Windows endpoint is connected to the Wazuh Manager.

### Procedure

Open PowerShell as Administrator:

```powershell
Get-Service WazuhSvc
```

Check the Wazuh Dashboard for the Windows endpoint.

### Expected Result

- Wazuh Agent service is running.
- Windows endpoint is registered.
- Agent connection status is Active.

### Actual Result

Record the result observed in your lab.

## 5. Test Case 2 – Successful Logon (Event ID 4624)

### Objective

Verify successful authentication event collection.

### Procedure

1. Sign in to the Windows test machine.
2. Open Event Viewer.
3. Navigate to Windows Logs → Security.
4. Filter Event ID 4624.
5. Search for the event in Wazuh Dashboard.

### Expected Result

Event ID 4624 is generated and collected by Wazuh.

### Actual Result

Record the actual event and dashboard result.

## 6. Test Case 3 – Failed Logon (Event ID 4625)

### Objective

Verify failed authentication event collection.

### Procedure

1. Perform a controlled failed login attempt using a test account.
2. Open Windows Event Viewer.
3. Filter Event ID 4625.
4. Inspect failure information.
5. Search for the event in Wazuh Dashboard.

### Expected Result

Event ID 4625 is generated and collected by Wazuh.

### Actual Result

Record the actual event and dashboard result.

## 7. Test Case 4 – Process Creation (Event ID 4688)

### Objective

Verify process creation monitoring.

### Procedure

1. Enable Process Creation auditing.
2. Execute a harmless program such as Notepad.
3. Open Windows Event Viewer.
4. Filter Event ID 4688.
5. Search for the event in Wazuh Dashboard.

### Expected Result

Event ID 4688 is generated and collected by Wazuh.

### Actual Result

Record the actual event and dashboard result.

## 8. Test Case 5 – Custom Wazuh Rule

### Objective

Verify the configured custom detection rule.

### Procedure

1. Open local_rules.xml.
2. Review the configured custom rule.
3. Validate the Wazuh configuration.
4. Restart the Wazuh Manager if required.
5. Generate the matching test event.
6. Search using the custom rule ID.

### Expected Result

The matching event triggers the configured custom rule.

### Actual Result

Record whether the rule generated the expected alert.

## 9. Test Results Summary

| Test Case | Expected Result | Actual Status |
|---|---|---|
| Wazuh Agent Connectivity | Active connection | Update after testing |
| Event ID 4624 | Event collected | Update after testing |
| Event ID 4625 | Event collected | Update after testing |
| Event ID 4688 | Event collected | Update after testing |
| Custom Rule | Matching alert generated | Update after testing |

## 10. Testing Observations

During testing, observe:

- Whether events appear in Windows Event Viewer.
- Whether the Wazuh Agent collects the events.
- Whether events are visible in Wazuh.
- Whether custom detection rules match the intended events.
- Whether any configuration or connectivity issues occur.

Document actual results rather than assuming every test passed.

## 11. Screenshots

Include actual screenshots of:

1. Wazuh Agent service status.
2. Event ID 4624.
3. Event ID 4625.
4. Event ID 4688.
5. Custom rule configuration and alert.
6. Final Wazuh Dashboard.

## 12. Results and Analysis

The testing phase demonstrates the event collection and monitoring workflow between Windows 10 and Wazuh SIEM.

The results should establish whether:

- Windows security events were generated.
- The Wazuh Agent collected configured events.
- The Wazuh Manager processed the events.
- The dashboard displayed the expected information.
- Custom detection rules worked as configured.

## 13. Conclusion

Testing and validation help confirm the functionality of the Windows Security Event Log Monitoring environment.

The test cases provide practical evidence of endpoint monitoring, event collection, SIEM analysis, and custom rule verification.

---

**Project:** Windows Security Event Log Monitoring and Analysis Using Wazuh SIEM

**Section:** Testing and Results