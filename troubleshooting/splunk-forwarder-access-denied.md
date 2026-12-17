# Troubleshooting 001 — Splunk Forwarder Access Denied

## Problem

Sysmon events were available locally in Windows
Event Viewer but were not appearing in Splunk.

## Investigation

I verified the following:

- Sysmon was generating events locally.
- Splunk Universal Forwarder was running.
- The Sysmon event log input was enabled.
- Splunk searches returned no Sysmon events.

The forwarder logs revealed the following error:

    Unable to subscribe to Windows Event Log channel
    'Microsoft-Windows-Sysmon/Operational':
    errorCode=5 (Access Denied)

## Root Cause

The forwarder encountered a permissions issue when
attempting to access the Sysmon event log channel.

## Resolution

I investigated the forwarder service permissions
and reviewed the Windows event log configuration.

After troubleshooting, Sysmon events became
available in Splunk.

## Validation

Successful ingestion was confirmed through SPL
searches that returned Sysmon events.

## Key Takeaways

- Verify log generation at the source.
- Review forwarder logs for collection errors.
- Check service permissions.
- Validate successful ingestion in the SIEM.

## Skills Demonstrated

- SIEM troubleshooting
- Windows Event Log analysis
- Log ingestion troubleshooting
- Root cause analysis

## Status

Resolved.
