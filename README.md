# HMS Medico QA review

This package records a read-only retest of the HMS Medico Student lab on 6 December 2026. Open the [interactive QA report](index.html) for searchable findings, a tab-by-tab coverage table, and videos that play in the browser. Use the Dark mode switch at the top to change the appearance.

## Start here

| Review item | Open |
| --- | --- |
| Concise outcome and priority | [Report.md](Report.md) |
| Full narrated review · 14 findings · 1920 × 1080 | [Full QA video](videos/00-full-qa-review.webm) |
| Frontend display · raw identifiers and UTC timestamps | [Display video](videos/01-frontend-display.webm) |
| Input validation · dates, contact formats, and duplicate catalog labels | [Validation video](videos/02-validation-and-uniqueness.webm) |
| Workflows · terminal-state controls and upcoming visits | [Workflow video](videos/03-workflows.webm) |
| Calculations · invoice quantities, totals, balances, and discounts | [Calculation video](videos/04-calculations.webm) |
| Technical handoff · findings, reproduction, and regression checks | [Word report](Detailed_Bug_Report.docx) |
| Retest evidence | [Tab and form audit](evidence/recategorized/TAB-AUDIT.json) · [Billing calculation retest](evidence/recategorized/BILLING-RETEST.json) |

The full review has a timestamped segment for each of the 14 findings. The display chapter groups identifiers and UTC timestamps into one video. The Word report includes five embedded video attachments and links back to browser playback. Opening embedded attachments depends on the Word client’s support. Extract the package before using relative links.

## Scope

The review covered Overview and 11 related views, including Test catalog, Dispensing, and Service status. It checked browser field validity and read-only responses. Live saves, duplicate creation, notification delivery, and financial side effects require disposable test records and explicit business rules. A repeated catalog key in returned data establishes the current data condition and leaves current write enforcement open.

## Cloudflare publishing

The package is ready for Cloudflare Pages Direct Upload with `index.html` at the ZIP root. A public URL has not been issued because no authenticated Cloudflare project or account connection was available. Use only the packaged redacted assets for publication. [Cloudflare Pages Direct Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/)
