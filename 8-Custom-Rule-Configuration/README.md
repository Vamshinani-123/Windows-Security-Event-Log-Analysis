# 08. Custom Rule Configuration in Wazuh SIEM

## 1. Introduction

Wazuh provides a rule-based detection engine to identify and classify security events.

Custom rules allow security analysts to define additional detection conditions according to their monitoring requirements.

In this project, custom Wazuh rules are configured to identify selected Windows security events, including successful logons, failed logons, and process creation activities.

## 2. Theoretical Background

### What is a Wazuh Rule?

A Wazuh rule is a set of conditions used to identify specific security events and generate alerts.

Rules help classify events based on their characteristics and assign alert severity levels.

### Why are Custom Rules Important?

- Detect specific security activities.
- Customize alert generation.
- Improve security monitoring.
- Identify suspicious event patterns.
- Support SOC alert investigation.

### What is Rule ID?

Every Wazuh rule has a unique identifier called a Rule ID.

It helps identify and distinguish individual detection rules.

### What is Rule Level?

Rule levels indicate the severity assigned to an alert.

Wazuh rule levels range from 0 to 16.

Higher levels generally indicate greater alert severity.

## 3. Important Wazuh Components

| Component | Purpose |
|---|---|
| Wazuh Manager | Analyzes incoming events |
| Ruleset | Contains predefined detection rules |
| local_rules.xml | Stores custom local rules |
| Analysis Engine | Evaluates events against rules |
| Wazuh Dashboard | Displays generated alerts |

## 4. Custom Rule Configuration File

The local custom rules file is generally located at:

```text
/var/ossec/etc/rules/local_rules.xml
```

Custom rules should be added to this file without deleting existing configurations.

## 5. Practical Implementation

### Step 1: Access Ubuntu Wazuh Server

Open the Ubuntu terminal and log in to the Wazuh server.

### Step 2: Open Custom Rules File

Execute:

```bash
sudo nano /var/ossec/etc/rules/local_rules.xml
```

### Step 3: Understand Rule Structure

A basic Wazuh rule follows this XML structure:

```xml
<group name="local,windows,">

  <rule id="100201" level="5">
    <field name="win.system.eventID">^4625$</field>
    <description>Windows failed logon event detected</description>
  </rule>

</group>
```

Explanation:

- group: Organizes related rules.
- rule id: Unique custom rule identifier.
- level: Alert severity.
- field: Specifies the event field to match.
- description: Provides the alert description.

Important: This is an illustrative rule. Verify the actual event field name and decoder output in your Wazuh environment before using it.

### Step 4: Save the Configuration

In Nano:

- Press Ctrl + O.
- Press Enter.
- Press Ctrl + X.

### Step 5: Validate Configuration

Execute:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```

This checks the Wazuh analysis configuration for errors.

### Step 6: Restart Wazuh Manager

After successful validation:

```bash
sudo systemctl restart wazuh-manager
```

Check service status:

```bash
sudo systemctl status wazuh-manager
```

### Step 7: Verify Custom Rule Alert

Generate the corresponding test event on the Windows endpoint.

Open the Wazuh Dashboard and navigate to:

Threat Hunting → Events.

Search using the custom rule ID:

```text
rule.id:100201
```

Check whether the rule matched and the expected alert was generated.

The example rule ID is illustrative. Use the ID configured in your actual lab.

## 6. Understanding Rule Severity

| Level | General Meaning |
|---|---|
| 0 | Ignored |
| 3 | Low significance |
| 5 | Low-level alert |
| 7 | Important alert |
| 10 | High significance |
| 12 | High-severity alert |
| 15 | Critical significance |

Severity depends on the rule and event context. A higher level should not automatically be assigned to every security event.

## 7. Practical Testing

| Test | Expected Result |
|---|---|
| Open local_rules.xml | Configuration accessible |
| Add valid custom rule | XML syntax accepted |
| Run analysisd validation | No configuration errors |
| Restart manager | Service running |
| Generate matching event | Event received |
| Search rule ID | Matching alert visible |

## 8. Troubleshooting

### Configuration Validation Error

Check:
- XML opening and closing tags.
- Rule ID uniqueness.
- Rule syntax.
- Field names.
- Rule nesting.

### Custom Rule Not Triggering

Check:
- Event successfully collected.
- Actual decoded field name.
- Event ID value.
- Rule conditions.
- Rule ID and rule dependencies.
- Wazuh Manager logs.

Useful log command:

```bash
sudo tail -f /var/ossec/logs/ossec.log
```

## 9. Screenshots

Include actual screenshots of:

1. local_rules.xml.
2. Custom