# Approval workflow design

## Summary

- **Scope:** [company alias / record types / new design or review]
- **BC version, localization, extensions:**
- **Readiness:** Ready for sandbox / Blocked by decisions / Partial
- **Most important finding:**

## Evidence and coverage

| ID | Source (file or screenshot, rows) | Snapshot | Filters | Complete? |
| --- | --- | --- | --- | --- |

## Policy rules

| Rule | Testable statement | Owner | Result (met / met with conditions / not met) | Design element |
| --- | --- | --- | --- | --- |

## Approval matrix

Amounts in LCY, excluding VAT unless stated.

| Record type | Condition | Up to | Approver(s) | Order | Cover |
| --- | --- | --- | --- | --- | --- |

## Approval User Setup

| User (alias) | Approver | Sales limit | Purchase limit | Request limit | Substitute | Sales/purch. code | Admin | Source (given / derived / proposed) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

Write "None" for no authority and "Unlimited" for the checkbox. Do not leave blanks.

## Workflow User Groups

| Group | Member | Sequence | Effect |
| --- | --- | --- | --- |

## Workflows

| Workflow | Template | Event and condition | Approver Type | Limit Type | Due | Delegate after | Other responses |
| --- | --- | --- | --- | --- | --- | --- | --- |

- Records in scope that match no workflow:
- Records that match more than one workflow:

## Request traces (expected, not tested)

| ID | Requester | Record and amount | Approval entries in order, with status | Final approver | Basis (Docs / Code 29.1 / Assumption) | Expected? |
| --- | --- | --- | --- | --- | --- | --- |

## Control checks

| Check | Result | Level | Evidence or trace | Options | Decision owner |
| --- | --- | --- | --- | --- | --- |
| Self-approval | | | | | |
| Dead ends | | | | | |
| Loops | | | | | |
| Zero limits | | | | | |
| Ignored limits | | | | | |
| Cover | | | | | |
| Bypass | | | | | |
| Change after approval | | | | | |
| Single point of failure | | | | | |

## Sandbox test plan

| Test | User | Steps | Expected result |
| --- | --- | --- | --- |

Include approval, rejection, cancellation, delegation, and an overdue request.
Use a separate user for each role.

## Rollout

- Open requests and released documents at go-live:
- Who enables the workflow, and how it is turned off again:
- Notification channel and job queue owner:

## Open questions and decisions

| Question or decision | Why it matters | Owner |
| --- | --- | --- |
