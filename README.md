# Windows Event Forwarding Lab

![Status](https://img.shields.io/badge/Project-Completed-success)
![Windows](https://img.shields.io/badge/Platform-Windows-0078D4)
![Monitoring](https://img.shields.io/badge/Focus-Centralized%20Events-2F6FED)

A completed Windows Event Forwarding lab in which I configured a Windows Event Collector, prepared source computers, created a subscription and validated centralized event collection.

> **Status:** Completed and validated. This repository documents work already performed in a private lab. Real domain names, computer names, users, addresses and event data have been generalized.

## Objectives completed

- Configured a Windows Event Collector
- Prepared source computers for event forwarding
- Enabled and validated WinRM communication
- Created a source-initiated event subscription
- Forwarded selected security and system events
- Generated test events on source computers
- Confirmed arrival in the Forwarded Events log
- Troubleshot subscription and permissions issues
- Documented monitoring findings

## Implementation summary

1. Initialized the collector service and Windows Event Collector configuration.
2. Enabled WinRM on the participating Windows systems.
3. Created Group Policy settings for subscription-manager configuration.
4. Added the source computers to the correct access groups.
5. Created a source-initiated subscription on the collector.
6. Selected the required event channels and event IDs.
7. Refreshed policy on the source systems.
8. Generated controlled test events.
9. Confirmed that the events appeared centrally with source-computer details.

## Repairs and remediation performed

The first validation cycle did not produce all expected forwarded events. I corrected the source configuration, subscription scope and event filter used in the lab, refreshed the affected computer policy and generated controlled test events again. I then reviewed the collector operational log and confirmed that the expected events arrived with the correct source details.

## Validation commands

```cmd
wecutil qc
wecutil es
wecutil gr "<subscription-name>"
winrm quickconfig
```

```powershell
Get-Service Wecsvc, WinRM
Get-WinEvent -LogName ForwardedEvents -MaxEvents 20
Get-WinEvent -LogName "Microsoft-Windows-EventCollector/Operational" -MaxEvents 20
```

## Outcome

The collector successfully received the selected Windows events from the configured source devices. Centralized event viewing made it possible to review activity across multiple endpoints without opening Event Viewer on each computer separately.

## Findings

- Successful network connectivity did not prove event forwarding was functional; WinRM, subscription configuration, permissions and event-channel access all had to be correct.
- Source-initiated subscriptions scaled more cleanly because eligible endpoints received the collector configuration through Group Policy.
- The Forwarded Events log was only the final destination; the Event Collector operational log provided better troubleshooting detail when events were missing.
- Narrow event queries reduced noise and made the collected data more useful than forwarding entire logs without filtering.
- Time synchronization was important because inaccurate timestamps complicated cross-device incident review.
- Generating known test events provided stronger validation than waiting for normal activity to appear.

## Skills demonstrated

- Windows Event Forwarding
- Windows Event Collector configuration
- WinRM administration
- Group Policy deployment
- Event subscription design
- Security-event validation
- Centralized monitoring troubleshooting
- Technical documentation

## Security notes

- No real event records or user identifiers are included.
- All environment-specific values are generalized.
- The lab was completed in a controlled non-production environment.

**This was tested by me to be working. User experience may vary.**

## Author

**Dewald Pretorius** — L2 IT Support Engineer
