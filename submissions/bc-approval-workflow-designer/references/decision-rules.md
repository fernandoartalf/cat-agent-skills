# Approval workflow decision rules

**Docs** means Microsoft Learn (linked below). **Code 29.1** means read from the
published W1 base application source for version 29.1. Treat every Code 29.1
statement as **verify in sandbox**, and never make it the only basis for a High
finding. Confirm Docs statements too for other versions, localizations, or
extensions.

## Approver Type

| Type | Who approves | Needs | Good for |
| --- | --- | --- | --- |
| Approver | The requester's Approver ID, and that person's approver, and so on | Approver ID on each user | Reporting lines |
| Salesperson/Purchaser | The user linked to the code on the document, then possibly that user's approvers | A code on the record, and exactly one user with that code | Account or category owners |
| Workflow User Group | The group members, by sequence number | Every member must also be in Approval User Setup | Committees, or "any one of finance" |

Workflow User Group routing **does not check amount limits** (Code 29.1). Use
workflow conditions to separate amount bands instead.

## Approver Limit Type

| Type | Behavior | Watch for |
| --- | --- | --- |
| Approver Chain | Creates a request for each approver up the chain until one has a sufficient limit. | Every person on the way must approve. |
| First Qualified Approver | Skips approvers without a sufficient limit, and asks the first who has one. | The skipped managers are not asked. |
| Direct Approver | Asks only the requester's own approver. | **Ignores limits.** |
| Specific Approver | Asks the one named user. | **Ignores limits.** Single point of failure. |

Microsoft Learn describes First Qualified Approver as the requester's "first
approver". The 29.1 code searches up the chain for the first approver with a
sufficient limit. Test this in your version.

With Approver Chain and First Qualified Approver, BC also creates an entry for
the requester, already approved, before any approver entry (Code 29.1). Include
it in traces. It does not mean that anyone else has approved.

## Amount exactly at a limit: two readings

| Source | Says | Result for an amount equal to the limit |
| --- | --- | --- |
| Docs ([Create workflows](https://learn.microsoft.com/en-us/dynamics365/business-central/across-how-to-create-workflows)) | The approver's limit "must be **above** the value on the request". | The approver is **not** sufficient; routing continues up. |
| Code 29.1 | The amount is compared with `<=`. | The approver **is** sufficient. |

Report both, mark the trace **boundary, verify in sandbox**, and make the
at-limit case a mandatory sandbox test. Do not state one outcome as certain.

## How limits are evaluated

- A limit of **zero or blank means no authority**, not unlimited (Code 29.1).
  Unlimited needs its own checkbox (Docs).
- A limit column that was not exported is **unknown**, not zero. Ask for it.
- Limits are in **local currency** (Docs).
- The amount for purchase and sales documents is the document total **excluding
  VAT** (Code 29.1). A policy written including VAT needs adjusted limits.
- The rate and date used to convert a foreign currency document are unverified.
  Ask for the LCY amount the document shows.
- Purchase **quotes** use the Request limit and need Approver Chain (Docs). Other
  purchase documents use the Purchase limit. Sales documents use the Sales limit.
- General journal **lines** use the Purchase, Sales, or Request limit, depending
  on whether the line is for a vendor, a customer, or a G/L account. Other line
  types are not limited (Code 29.1).
- General journal **batches** do not support chain or qualified routing. BC warns
  that only Direct Approver is supported and that the request will be approved
  automatically (Code 29.1). Use Direct Approver, Specific Approver, or a user
  group.
- A user who is their **own Approver ID** counts as sufficient for any amount
  (Code 29.1).

## Self-approval (check every time)

When a request would go to the person who sent it, BC records it as **already
approved** (Code 29.1; Docs for user groups). So:

| Situation | Result |
| --- | --- |
| Chain or First Qualified, and the requester's own limit covers the amount | Approved with **nobody else involved**. |
| Requester is their own Approver ID | Approved for any amount with chain, qualified, or direct routing. |
| Direct Approver, requester has no approver but is the approval administrator | Approved by the requester. |
| Specific Approver is also the requester | Approved by the requester. |
| Requester is in the approving user group | Their own step is approved automatically. |

Options to propose, for the owner to choose:

- Give people who raise requests no limit of their own. This also removes their
  authority to approve for others.
- Use separate users for requesting and approving.
- Use a user group that excludes the requester, with conditions by department.
- Route the top approver's own requests to a peer with a separate workflow, if a
  usable condition exists.
- Accept the risk formally, with a periodic review of self-approved entries.

## Dead ends (Code 29.1)

| Setup | What the requester sees |
| --- | --- |
| Chain ends at someone without a sufficient limit and with no approver | "No qualified approver was found." |
| Chain loops without reaching a sufficient approver | "No sufficient approver was found in the approver chain." |
| Requester or approver missing from Approval User Setup | An error naming the user. |
| Salesperson/Purchaser routing with no code on the document | An error, because the code is required. |
| User group with no members | An error asking for at least one member. |

## Group sequence numbers (Docs)

- Different numbers: members approve in order.
- Same number in the middle of the order: one of them is enough.
- Same number at the **end** of the order: **all** of them must approve.
- Everyone in the group has the same number: one approval is enough.

The last two rules are easy to confuse. Always include a sandbox test when
members share a number.

## Delegation

The order is Substitute, then direct approver, then approval administrator
(Docs). The sources differ on **whose setup line** supplies them:

| Source | Line used |
| --- | --- |
| Docs ([Set up approval users](https://learn.microsoft.com/en-us/dynamics365/business-central/across-how-to-set-up-approval-users)) | The Substitute is described on the **requester's** (User ID) line. |
| Code 29.1 | The **current approver's** line: their Substitute, then their Approver ID, then the administrator. |

State both readings and include a delegation sandbox test where they would give
different people.

- Automatic delegation is available after 1, 2, or 5 days, or never (Docs).
- The substitute's limit is **not checked** when a request is delegated
  (Code 29.1).
- Check, under both readings, that delegation does not land on the requester or
  on the same absent person.
- Only one user can be the approval administrator (Docs).

## Blocking use before approval

- Purchase and sales document approval: the document stays locked while pending
  and is released after the last approval (Docs).
- The **Add record restriction** and **Remove record restriction** responses
  cover posting, payment export, and check printing. Anything else needs an
  extension (Docs).
- These restrictions are separate from the Blocked field on items, customers,
  and vendors (Docs).
- Field changes: a workflow can revert the new value and apply it only after
  approval (Docs). Consider this for vendor bank details and credit limits.
- A vendor bank account has its own "approval is requested" event (Code 29.1).
  It depends on someone sending the request, so do not assume that a change is
  blocked before approval. Confirm that in a sandbox.

## Workflow basics

- The Category field groups workflows. It does not control routing, except that
  e-document workflows must keep category EDOC (Docs).
- Notifications are sent by a job queue. If it stops, approvals continue but
  nobody is told (Docs for the queue).
- Power Automate approvals are a separate system. Do not run both for the same
  record without a clear owner decision.

## Severity

| Level | Use when |
| --- | --- |
| High | Someone can approve their own spend, payment, or bank detail change; or the control can be bypassed; or the process stops. |
| Medium | The wrong person may approve, or a single absence causes delay. |
| Low | Notification, naming, or convenience issue. |

## Official references

- [Set up approval users](https://learn.microsoft.com/en-us/dynamics365/business-central/across-how-to-set-up-approval-users)
- [Set up workflow users and sequence](https://learn.microsoft.com/en-us/dynamics365/business-central/across-how-to-set-up-workflow-users)
- [Create workflows](https://learn.microsoft.com/en-us/dynamics365/business-central/across-how-to-create-workflows)
- [Use approval workflows](https://learn.microsoft.com/en-us/dynamics365/business-central/across-how-use-approval-workflows)
- [Restrict and allow usage of a record](https://learn.microsoft.com/en-us/dynamics365/business-central/across-how-to-restrict-and-allow-usage-of-a-record)
- [Purchase approval walkthrough](https://learn.microsoft.com/en-us/dynamics365/business-central/walkthrough-setting-up-and-using-a-purchase-approval-workflow)
- [Approvals source, version 29.1](https://github.com/microsoft/BCApps/blob/releases/29.1/src/Layers/W1/BaseApp/OtherCapabilities/Approvals/ApprovalsMgmt.Codeunit.al)
