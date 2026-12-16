# SOC-002 — Network Activity Investigation

## Project Overview

This project demonstrates an endpoint network activity
investigation using Splunk Enterprise, Sysmon, and
VirusTotal in a controlled SOC home lab.

## 1. The Problem

Connections to external IP addresses may indicate
legitimate system activity or potentially malicious
communication.

The objective was to investigate an external IP address,
identify the responsible process, and assess whether
the observed activity was suspicious.

## 2. Lab Environment

- Windows 11
- Microsoft Hyper-V
- Splunk Enterprise
- Splunk Universal Forwarder
- Microsoft Sysmon
- VirusTotal

## 3. Investigation Methodology

I analyzed Sysmon events using the following Event IDs:

| Event ID | Description |
|---|---|
| 1 | Process Creation |
| 3 | Network Connection |
| 5 | Process Termination |

I used ProcessGuid to correlate events associated
with the same process throughout its lifecycle.

## 4. SPL Queries

### Identify external network destinations

    index=* source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3
    | stats count by DestinationIp
    | sort 0 - count

### Correlate process activity

    index=* source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode IN (1,3,5)
    ProcessGuid="{319430ae-49c3-6b18-5b00-000000000800}"
    | sort 0 + _time
    | table _time EventCode host Image ParentImage CommandLine User SourceIp DestinationIp DestinationPort

## 5. Investigation Findings

| Parameter | Result |
|---|---|
| Host | DESKTOP-Q7NL86V |
| Process | svchost.exe |
| Parent Process | services.exe |
| Process ID | 5132 |
| Account | NETWORK SERVICE |
| Source IP | 192.168.100.20 |
| Investigated Destination | 69.171.211.201 |
| Destination Port | 80 |
| Correlated Events | 438 |

### Process command line

    C:\WINDOWS\System32\svchost.exe -k NetworkService -p

### Correlated events

| Event Type | Count |
|---|---:|
| Process Creation | 1 |
| Network Connections | 436 |
| Process Termination | 1 |
| Total | 438 |

The process communicated with 23 distinct destination
IP and port combinations.

142 network connection events were associated with
the investigated destination IP on port 80.

## 6. Threat Intelligence

The destination IP address was investigated
using VirusTotal.

- Detection ratio: 0/92 at the time of investigation.
- Associated organization: Edgevana.
- Country: United States.

Some malicious files were associated with the IP
in VirusTotal historical data. However, no evidence
was identified linking those files to the investigated
endpoint.

A clean IP reputation result alone does not prove
that network activity is safe.

## 7. Analyst Conclusion

Verdict: Likely Benign
Confidence: Moderate

The process name, parent process, command line,
and execution account were consistent with
expected Windows service activity.

The available evidence did not establish malicious
activity or endpoint compromise.

## 8. Investigation Limitations

- DNS Query events were unavailable during
  the original investigation.
- The process digital signature was not verified.
- IP reputation alone cannot establish whether
  a connection is malicious.
- Original investigation screenshots were not retained.

The DNS logging issue was subsequently resolved
by enabling Sysmon Event ID 22 collection.

## 9. Recommended Response

In a production environment, I would:

- Verify the process digital signature.
- Correlate network connections with DNS queries.
- Review historical endpoint activity.
- Escalate if additional suspicious indicators
  are identified.

## 10. Skills Demonstrated

- Network traffic analysis
- Sysmon event analysis
- SPL query development
- ProcessGuid correlation
- Threat intelligence
- Security investigation
- Evidence-based decision-making
- Incident documentation

## Project Status

Investigation completed.
