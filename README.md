# Jira Service Management — Corporate IT Service Desk Lab

A hands-on IT service management lab in Jira Service Management (JSM), connected to a Windows Active Directory test environment. The project demonstrates customer intake, incident triage, service request fulfillment, troubleshooting, queue management, automation and SLA validation.

**Environment:** Jira Service Management Cloud, Windows Server Active Directory (DC01), Windows 11 (WIN11-01), isolated virtual lab network.

## What I built

- A corporate IT service desk portal with categorized request types, including Password Reset and Remote Desktop Connection Failure.
- Separate incident and service request workflows using the existing JSM work types.
- Resolution values to restore a blocked resolution transition.
- JQL-based queues for unassigned requests, high-priority incidents, open incidents and resolved tickets.
- An automation flow to assign unassigned, unresolved high-priority incidents when priority changes.
- Priority-based SLA goals and validation of different targets on the same incident.

![Customer portal](screenshots/01-customer-portal.webp)

## Ticket lifecycle and outcomes

| Ticket | Scenario | Outcome |
|---|---|---|
| ITSD-1 | Expired Windows password (simulated) | Password change and domain sign-in verified; Resolved / Fixed |
| ITSD-2 | Remote Desktop connection failure | Enabled RDP, restored authorized user access and verified reconnection; Completed / Fixed |
| ITSD-3 | Unexpected DC01 system crash and reboot | Recorded and triaged; core directory services checked; crash root cause remains undetermined |

![Remote Desktop incident completion](screenshots/08-rdp-incident-completed.webp)

Both completed requests show successful first-response and resolution SLA indicators in Jira. ITSD-3 was used to test queue filtering, automatic assignment and SLA target changes without claiming an unverified fix.

## Automation and SLA validation

The audit log confirms an assignment action executed after the incident met the JQL condition. The same incident displayed a 1-hour first-response and 24-hour resolution goal at High priority, compared with 6 hours and 36 hours at Medium priority.

![Automation flow](screenshots/10-automation-rule.webp)

## Documentation

- [Configuration and troubleshooting runbook](docs/runbook.md)
- [Evidence index and validation notes](EVIDENCE.md)

## Privacy and scope

This is a personal lab, not a production environment. The screenshots are authentic captures from the exercises, cropped or redacted to remove personal account information and unique audit identifiers. The private test domain, test account, hostnames and non-routable lab addresses are retained for technical context. No passwords, tokens or memory dumps are included.
