# Evidence index

These selected captures document the Jira project and the Windows verification directly supporting its service tickets. Original captures were not modified; included copies were cropped and/or irreversibly redacted. Personal names, email addresses, user avatars where relevant, and unique audit identifiers were removed. Duplicate navigation screens and unrelated material were excluded.

| Capture | Evidence |
|---|---|
| [01 — Customer portal](screenshots/01-customer-portal.webp) | Categorized self-service portal with custom request types |
| [02 — Password reset form](screenshots/02-password-reset-form.webp) | Customer intake and field guidance |
| [03 — Password change required](screenshots/03-password-change-required.webp) | Simulated expired-password scenario reproduced |
| [04 — Domain login verified](screenshots/04-domain-login-verified.webp) | Test user and destination hostname confirmed after password change |
| [05 — Missing resolutions](screenshots/05-missing-resolution-values.webp) | Empty global resolution configuration |
| [06 — Configured resolutions](screenshots/06-configured-resolution-values.webp) | Six values added to restore the selection |
| [07 — Password ticket resolved](screenshots/07-password-ticket-resolved.webp) | ITSD-1 Resolved / Fixed and met SLA indicators |
| [08 — RDP incident completed](screenshots/08-rdp-incident-completed.webp) | ITSD-2 Completed / Fixed and met SLA indicators |
| [09 — Unassigned incident](screenshots/09-unassigned-incident.webp) | ITSD-3 visible before automatic assignment |
| [10 — Automation flow](screenshots/10-automation-rule.webp) | Priority trigger, JQL condition and assignment action |
| [11 — Automated assignment](screenshots/11-automated-assignment.webp) | ITSD-3 appears in high-priority queue after assignment; identity redacted |
| [12 — Automation audit](screenshots/12-automation-audit.webp) | Successful assignment action, plus condition-only runs |
| [13 — High-priority SLA](screenshots/13-high-priority-sla.webp) | 1h first-response / 24h resolution goal |
| [14 — Medium-priority SLA](screenshots/14-medium-priority-sla.webp) | 6h first-response / 36h resolution goal |

## Validation boundaries

- ITSD-1 and ITSD-2 were resolved in the lab; the separate server crash was not diagnosed to root cause.
- Commands and observations in the runbook summarize the exercise transcripts; not every command has a corresponding screenshot.
- SLA green indicators demonstrate that the completed ticket goals were met in Jira; they do not establish exact response timestamps beyond the displayed UI.
- Audit success with only two steps is not proof an assignment was performed; the three-step run explicitly includes the assignment action.

![Automation audit](screenshots/12-automation-audit.webp)
