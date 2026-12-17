# Troubleshooting 002 — Missing Sysmon DNS Events

## Problem

During the SOC-002 network investigation, DNS Query
events (Sysmon Event ID 22) were unavailable in Splunk.

This limited my ability to correlate network connections
with domain names.

## Investigation

I performed the following checks:

- Searched Splunk for Sysmon Event ID 22.
- Checked Windows Event Viewer.
- Generated DNS queries to test event logging.
- Reviewed the active Sysmon configuration.
- Examined the Sysmon XML configuration file.

## Root Cause

The Sysmon configuration included NetworkConnect
logging but did not include a DnsQuery rule.

DNS Query events were not being generated at the source.

## Resolution

I backed up the existing Sysmon configuration
and updated the following file:

    C:\Windows\sysmon-config.xml

I added the DNS Query rule inside EventFiltering:

    <DnsQuery onmatch="exclude" />

I applied the updated configuration:

    sysmon64 -c C:\Windows\sysmon-config.xml

## Validation

I generated DNS requests using PowerShell:

    Resolve-DnsName google.com
    Resolve-DnsName microsoft.com

I confirmed that Event ID 22 appeared in Windows
Event Viewer and was successfully ingested into Splunk.

Validation query:

    index=* source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=22
    | stats count by QueryName

I also verified the following event fields:

- QueryName
- QueryResults
- QueryStatus
- Image
- ProcessGuid

## Key Takeaways

- Verify event generation at the source before
  troubleshooting SIEM ingestion.
- Review logging configuration when expected
  event types are missing.
- Validate configuration changes through controlled tests.
- DNS queries provide additional context for
  network investigations but do not prove that
  a network connection occurred.

## Limitations

Enabling DNS logging does not recover historical
DNS events that were never collected.

## Skills Demonstrated

- Sysmon configuration
- XML configuration management
- DNS log analysis
- SIEM troubleshooting
- Root cause analysis
- End-to-end log validation

## Related Project

[SOC-002 — Network Activity Investigation](../soc-002-network-investigation/README.md)

## Status

Resolved.
