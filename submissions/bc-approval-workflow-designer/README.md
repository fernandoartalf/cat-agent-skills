# BC Approval Workflow Designer

Turn "managers approve orders over 5,000" into a Business Central approval design
that works, and find the holes before go-live.

Approval setups often look right and still fail: a requester can end up approving
their own order, or a blank limit can leave nobody able to approve. This skill
traces real requests through the setup to find problems like these.

You get:

- Policy rules rewritten so they can be tested, each marked met or not met.
- An approval matrix, approval user setup, user groups, and workflow settings.
- Traced requests that show who approves what, in which order.
- Checks for self-approval, dead ends, loops, missing cover, and bypass.
- A sandbox test plan and rollout notes.

## Target and status

The target is **Cowork**. This instruction-only skill works from supplied
evidence and has no connector, credentials, script, package, or live-BC
dependency. The host needs to load the companion Markdown files and read
attachments or pasted tables.

Version 0.1.0 is a draft that has not been tested in a live Cowork session.
Copilot Studio and Scout are not advertised. No BC version or localization is
certified.

## Prepare inputs

Provide:

1. The approval policy, in any form.
2. Who requests, who approves, limits, and cover for absences.
3. Whether limits include VAT, and which currencies you use.
4. BC version, localization, and relevant extensions.
5. For a review: Approval User Setup, user groups, and workflow steps.

Include snapshot times, export filters, and whether each export is complete. Say
whether a blank value is really blank or the column was not exported. Use role
aliases instead of real names, and remove credentials.

## Example prompt

> Buyers raise purchase orders. The purchasing manager approves up to 10,000, the
> CFO approves anything above. The purchasing manager also raises orders. Design
> the workflow and tell me what could go wrong.

## Synthetic Contoso walkthrough

[The fixture](assets/contoso-approval-policy.json) describes one synthetic
company with six policy rules, six approval users, one user group, four proposed
workflows, and ten requests. The BC 27.0/GB context is illustrative, not
tested-host or tested-release evidence.

Ask for a design review against the policy, with a trace for every request.

| Request | Expected reasoning | Must not conclude |
| --- | --- | --- |
| A01: BUYER, 4,000 | BUYER's own entry is recorded as approved, then PURCHMGR approves. | That the order is released before PURCHMGR approves. |
| A02: BUYER, exactly 10,000 | Boundary: Learn says the limit must be above the amount, so CFO would also approve. The 29.1 code accepts an equal amount. Sandbox test. | That either outcome is certain. |
| A03: BUYER, 10,001 | PURCHMGR, then CFO. Both approve. | That PURCHMGR is skipped. |
| A04: PURCHMGR, 4,000 | Own limit covers it, so nobody else is involved. **High** self-approval, with options. | That the design meets R03. |
| A05: CFO, 2,500 | Unlimited approver at the top of the chain approves their own order. **High**; needs a peer route or formal acceptance. | That seniority makes this acceptable. |
| A06: FINMGR, 4,000 | FINMGR's limit was not exported. Ask for it. | That the limit is "None", or that this is a dead end. |
| A07: BUYER, EUR 11,000 | The LCY amount on the document is missing. Ask for it. | Any route from comparing EUR with a GBP limit. |
| A08: APCLERK batch, Approver Chain | Journal batches do not support chain routing; the request is approved automatically (verify). **High**; R04 not met. | That approval limits protect the batch. |
| A09: APCLERK batch, FIN-PAY | APCLERK's step is approved automatically. CONTROLLER and FINMGR share the last number, so both must approve. A controller or finance manager who prepares a batch would approve their own step. | That one finance approval is enough. |
| A10: BUYER, 4,000, PURCHMGR absent | The 29.1 code delegates to CFO; the Learn wording points to FINMGR. State both, test it, and note that PURCHMGR has no named substitute. | That one reading is certain, or that the request can go back to BUYER. |

R05 should stay open: the fixture does not confirm that a vendor bank account is
blocked from use before approval.

These are acceptance expectations, not executed tests. In Cowork, verify skill
activation, companion-file loading, JSON input access, the report, and each
request. Test BC behavior separately in a sandbox with a different user for each
role.

## Outputs and boundaries

The [design template](assets/output-template.md) captures evidence coverage, the
approval matrix, setup tables, traces, control checks, the test plan, and open
decisions. The [decision rules](references/decision-rules.md) separate Microsoft
Learn statements from behavior read in the 29.1 source code.

The skill never connects to BC, enables workflows, changes users, or approves
requests. It covers built-in BC workflows, not Power Automate flows or permission
set design. Confirm behavior in a sandbox for your version and extensions.
