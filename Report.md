# HMS Medico QA retest

The Student lab review covered Overview and 11 related views. It examined ten Record details dialogs, booking and catalog forms, terminal-state controls, and 20 invoice records. See the [interactive report](index.html) or [full narrated review](videos/00-full-qa-review.webm), with a segment for each of the 14 findings.

| Category | Priority | Main finding | Evidence |
| --- | --- | --- | --- |
| [Frontend display](index.html#display) | P2 | Ten sampled dialogs showed technical IDs and raw UTC timestamps. | [Video](videos/01-frontend-display.webm) |
| [Validation and uniqueness](index.html#validation) | P1–P2 | Booking accepted yesterday in the browser. Two medication label groups and three test-code groups repeated. | [Video](videos/02-validation-and-uniqueness.webm) |
| [Workflows](index.html#workflow) | P1–P2 | Completed or cancelled records offered state-changing actions. Upcoming appointments included historical visits. | [Video](videos/03-workflows.webm) |
| [Calculations](index.html#calculation) | P1–P2 | Seven subtotals disagreed with quantity × unit price. Three balances were negative. Total and Balance use the same field. | [Video](videos/04-calculations.webm) |

<details>
<summary>Release checks in priority order</summary>

1. **Billing.** Recompute subtotals, enforce discount policy, and show total and balance separately. [Calculation evidence](evidence/recategorized/BILLING-RETEST.json)
2. **Scheduling and states.** Reject invalid dates and intervals, then enforce permitted transitions in the UI and API. [Tab audit](evidence/recategorized/TAB-AUDIT.json)
3. **Display and catalogs.** Resolve human-readable labels, format dates for the clinic, and define unique catalog keys.

</details>

**Review order.** Address billing and scheduling first, then verify the catalog keys and display changes.

**Verification boundary.** Shared records were observed without saves. Server rejection, duplicate-write enforcement, and repeat-cancellation effects remain open.

[Detailed Word report](Detailed_Bug_Report.docx) · [README](README.md). **Public Cloudflare URL** · Pending authenticated deployment.
