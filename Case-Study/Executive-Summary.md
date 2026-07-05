# Executive summary

## The problem
ERM consulting teams manually reviewed and sorted over 1,000 documents per M&A due diligence engagement, taking 1 to 2 weeks before substantive analysis could even begin, with real risk of missing a critical compliance finding buried in an unstructured file.

## My role
I owned this end to end as Project Manager, working in close partnership with the Product Manager, leading a 6-person direct-report cross-functional team from requirements discovery through UAT in 3 months. I managed communications across 8 internal stakeholders and presented milestones directly to C-level leadership.

## What we built
A greenfield platform on AWS using Claude, connected to client virtual data rooms through a one-click SharePoint connector. It automatically categorizes incoming documents against the firm's own due diligence taxonomy, scans for risk indicators like expired permits and compliance vulnerabilities, and synthesizes findings grounded in a 30-plus report historical library, all isolated per engagement through context-based access control.

## Why it mattered
Due diligence findings carry real legal and financial weight in an active deal. The platform had to accelerate triage without ever letting an unvalidated AI conclusion reach a client deliverable, and had to guarantee that one engagement's confidential documents could never surface in another.

## Impact at a glance
| Metric | Result |
|---|---|
| Document sorting cycle time | 1 to 2 weeks down to 3 to 4 hours (~95% reduction) |
| AI categorization accuracy | 80 to 85% |
| Documents processed per engagement | 500 to 600 in UAT, 1,000+ targeted in production |
| Languages supported | English, German, French, Spanish, Dutch |
| Live UAT engagements | 5 |

See the [full PRD](../PRD/Product-Requirements-Document.md) for complete requirements and architecture, or [Product Decisions](./Product-Decisions.md) for the reasoning behind the platform's hardest calls.
