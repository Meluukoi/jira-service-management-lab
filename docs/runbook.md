# Configuration and troubleshooting runbook

## 1. Service desk setup
Create a service management space called **Corporate IT Service Desk** (key ITSD). Organize the customer portal into Common Requests, Computers, Logins and Accounts, Applications, and Servers and Infrastructure.

| Request type | Underlying work type | Portal group | Intake |
|---|---|---|---|
| Password Reset | [System] Service request | Logins and Accounts | Summary, description with affected username/system and error |
| Remote Desktop Connection Failure | [System] Incident | Computers | Summary, description with destination/error/impact, optional attachment |
| Report a system problem | [System] Incident | Existing relevant portal groups | Summary, description, service, attachment, urgency and impact |

Never request passwords or authentication codes. The RDP description was optional in the captured portal; requiring it would be an improvement for consistent triage.

## 2. Restore missing resolution options
During the first ticket's resolution transition, the Resolution field had no available values. Jira administration → Work items → Resolutions confirmed an empty list. Added these global resolution values:

| Resolution | Intended purpose |
|---|---|
| Fixed | Verified technical remediation |
| Completed | Service fulfilled |
| Duplicate | Already tracked elsewhere |
| Cannot Reproduce | Reported behavior not reproduced |
| Cancelled | Request withdrawn or no longer needed |
| Not a Bug | Behavior is expected |

Retried the transition successfully and selected Fixed. Do not set a resolution for an active ticket merely to bypass a form; Jira uses an empty resolution to represent unresolved work.

## 3. Ticket ITSD-1: password change

**Initial report:** Test user could not log in to WIN11-01 due to an expired password.
The account was initially enabled, not locked, and not expired. To reproduce the scenario in the lab, an administrator required a password change at next logon:

```powershell
Get-ADUser -Identity rdptest -Properties LockedOut,PasswordExpired,PasswordLastSet
Set-ADUser -Identity rdptest -ChangePasswordAtLogon $true
```

Confirmed the password-change prompt at the Windows console, completed the change using the test account, and verified successful domain sign-in using:

```powershell
whoami
hostname
```

Observed `corp\rdptest` on `WIN11-01`. The ticket was transitioned to Resolved with resolution Fixed. The UI indicated the 12-hour first-response and 48-hour resolution goals were met. The separate closure SLA was still running.

## 4. Ticket ITSD-2: Remote Desktop failure

**Report:** Workstation previously reachable via RDP; connection failed before the remote session appeared.

### Diagnose connectivity
From DC01, resolved the workstation hostname and tested TCP port 3389. The first connection failed using the NAT interface; after isolating the lab network, the direct IP test still failed using the correct source.

```powershell
Get-NetAdapter
Get-NetIPAddress -AddressFamily IPv4
Resolve-DnsName WIN11-01.corp.lab -Server 192.168.10.10
Test-NetConnection 192.168.10.20 -Port 3389
```

| Host | Internal address |
|---|---|
| DC01 | 192.168.10.10/24 |
| WIN11-01 | 192.168.10.20/24 |

On the Windows 11 destination:

```powershell
Get-Service TermService
(Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server').fDenyTSConnections
```

Observed Remote Desktop Services stopped and the deny-connections setting equal to 1. Enabled Remote Desktop in Windows Settings → System → Remote Desktop. A new TCP test by hostname returned `TcpTestSucceeded : True` from the internal interface.

### Diagnose authorization
The network was reachable, but login returned an account-not-authorized error (0x3, extended 0x9). On WIN11-01, an administrator checked the local Remote Desktop Users group, found it empty, and authorized the specific test account rather than granting administrator access.

```powershell
Get-LocalGroupMember -Group "Remote Desktop Users"
Add-LocalGroupMember -Group "Remote Desktop Users" -Member "CORP\rdptest"
Get-LocalGroupMember -Group "Remote Desktop Users"
```

Confirmed successful RDP access and a TerminalServices-LocalSessionManager event 25 showing session reconnection at 09:49:03 on December 23, 2026 from 192.168.10.10. An older Security event 4624 from December 18 was not used as proof of the current incident.

Sent a customer-facing update confirming connectivity and permissions restored; moved the Jira incident to Completed / Fixed. Jira displayed successful 6-hour first-response and 36-hour resolution goals. No firewall or NLA changes were documented.

## 5. Ticket ITSD-3: DC01 unexpected crash

A separate domain controller incident occurred during the RDP exercise. Captured the unexpected shutdown and Windows bugcheck 0x0000000A in the system log. Windows reported that a memory dump was written; the dump was not included in this repository.

```powershell
Get-Service NTDS,DNS,Netlogon
dcdiag /q
dcdiag /test:Advertising
dcdiag /test:Services
dcdiag /test:NetLogons
dcdiag /test:DNS
Resolve-DnsName -Name _ldap._tcp.corp.lab -Type SRV -Server 192.168.10.10
Resolve-DnsName WIN11-01.corp.lab -Server 192.168.10.10
```

- AD DS, DNS and Netlogon were running.
- Connectivity, Advertising, Services and NetLogons tests passed.
- The SystemLog test failed due to unexpected shutdown and bugcheck entries.
- DNS reported a warning involving the NAT adapter and failed LDAP lookup via 10.0.2.10; the intended internal DNS server successfully returned the LDAP SRV and workstation A records.
- Core services were available after restarting, but the crash's root cause was not identified.

Logged the incident separately through Report a system problem and tested High-priority assignment and SLA behavior with the ticket open. Further work would include reviewing the crash dump and investigating VM stability and DNS adapter settings. Do not mark Fixed without sufficient evidence.

## 6. Queue configuration

The space already scoped queues to Corporate IT Service Desk. JQL filters:

| Queue | JQL |
|---|---|
| Unassigned Requests | `assignee IS EMPTY AND resolution IS EMPTY ORDER BY priority DESC, created ASC` |
| High Priority Incidents | `issuetype = "[System] Incident" AND priority IN (Highest, High) AND resolution IS EMPTY ORDER BY priority DESC, created ASC` |
| Open Incidents | `issuetype = "[System] Incident" AND resolution IS EMPTY ORDER BY priority DESC, created ASC` |
| Resolved Tickets | `resolution IS NOT EMPTY ORDER BY resolved DESC` |

Included the Priority column in the high-priority queue. Verified ITSD-3 appeared in Unassigned Requests before assignment and High Priority Incidents after assignment. The screenshots do not independently establish a Resolved Tickets queue test.

## 7. Automatic assignment

Flow name: **Auto-assign High Priority Incidents**

1. Trigger: Field value changed → Priority; any changes to field value; all work item operations.
2. JQL condition:

```jql
project = ITSD
AND issuetype = "[System] Incident"
AND priority IN (Highest, High)
AND assignee IS EMPTY
AND resolution IS EMPTY
```

3. Action: Assign work item → specify the designated lab agent.
4. Enable flow and test with an unassigned incident by changing its priority to High.

The empty-assignee condition avoids overwriting an existing assignment. The empty-resolution condition avoids assigning resolved work. Audit evidence shows a successful three-step run including Assign work item and other successful runs with only trigger and condition steps. This rule was tested on priority changes; a new incident created directly at High priority was not independently tested.

## 8. SLA configuration

The incident first-response goals were adjusted in the existing SLA configuration. Calendar: Sample 9-5 Calendar.

| Priority | Incident response | Service request response (unchanged) |
|---|---:|---:|
| Highest | 30m | 4h |
| High | 1h | 8h |
| Medium | 6h | 12h |
| Low | 8h | 16h |
| All remaining | 12h | 20h |

Existing resolution targets were retained. The same open incident was tested at High and Medium priorities:

| Priority tested | First response target displayed | Resolution target displayed |
|---|---:|---:|
| High | 1h | 24h |
| Medium | 6h | 36h |

The screenshots establish target changes, not a completed SLA cycle for ITSD-3. The Highest-priority target was configured but not separately validated in a captured ticket. Business-hours calendars affect displayed deadlines.

## 9. Operational lessons
- Separate service requests from unplanned incidents.
- Trace connectivity, service state and authorization independently.
- Validate a fix with the affected test account, not only an administrator.
- Keep the resolution field empty until work is actually resolved.
- Use least-privilege assignment and preserve existing ownership.
- Distinguish restored availability from confirmed root cause and closure.
