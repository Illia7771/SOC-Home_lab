SOC-001 — Brute Force Detection & Investigation

Project Overview

This project demonstrates the detection and investigation of potential brute-force authentication activity using Splunk and Windows Security Event Logs in a controlled SOC home lab.

1. The Problem

Repeated failed authentication attempts may indicate an attempt to gain unauthorized access to a Windows system.

The objective was to create, validate, and investigate a detection rule that identifies suspicious authentication activity.

2. Lab Environment

* Windows 11
* Microsoft Hyper-V
* Splunk Enterprise
* Splunk Universal Forwarder
* Windows Security Event Logs

3. Detection Logic

The detection rule monitors Windows Security Event ID 4625 and identifies five or more failed logon attempts within a five-minute time bucket.

SPL query:

index=* source="WinEventLog:Security" EventCode=4625
| eval TargetUser=mvindex(Account_Name,1)
| bin _time span=5m
| stats count by _time TargetUser host Source_Network_Address
| where count>=5

Alert configuration:

* Search frequency: Every 5 minutes
* Search window: Last 5 minutes
* Trigger condition: Number of results greater than 0
* Severity: Medium

## 4. Detection Validation

| Test | Failed Attempts | Alert Triggered | Result |
|---|---:|---|---|
| Positive Test | 6 | Yes | Passed |
| Negative Test | 3 | No | Passed |

Both tests were performed in a controlled lab environment.

5. Investigation Findings

* Target account: soc-test-user
* Affected host: DESKTOP-Q7NL86V
* Failed logon Event ID: 4625
* Successful logon Event ID investigated: 4624
* Successful logons identified: 0
* Source network address: 0.0.0.0 during the positive test

The source address was unspecified and could not be used to identify a remote attacker.

No evidence of a successful logon was found during the investigation.

6. Analyst Conclusion

The detection rule successfully identified authentication activity that exceeded the configured threshold.

The negative test confirmed that activity below the threshold did not trigger an alert.

The observed activity was generated intentionally for testing purposes. No evidence of account compromise was identified within the investigated data.

7. Recommended Response

In a production environment, I would:

* Review the source IP address and authentication details.
* Check for successful logons following failed attempts.
* Assess whether the activity is authorized.
* Escalate confirmed suspicious activity according to incident response procedures.

8. MITRE ATT&CK Mapping

* T1110 — Brute Force
* Tactic: Credential Access

9. Detection Limitations

* Fixed five-minute time buckets may split related authentication attempts.
* A missing source IP address limits attribution.
* The detection rule identifies suspicious behavior but does not independently confirm account compromise.

10. Skills Demonstrated

* SIEM monitoring
* SPL query development
* Detection engineering
* Windows authentication log analysis
* Alert validation
* Security investigation
* Incident documentation

Project status: Detection and investigation completed.
