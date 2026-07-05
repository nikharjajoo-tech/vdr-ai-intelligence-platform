![ERM VDR AI Intelligence Platform](Assets/hero.svg)

# ERM VDR AI Intelligence Platform

A greenfield AI platform that automates document triage for M&A due diligence, connecting directly to a client's virtual data room, categorizing and risk-scanning over 1,000 documents automatically, and requiring a mandatory human validation gate before any finding reaches a client deliverable.

**[Read the full PRD](PRD/Product-Requirements-Document.md)** · **[Read the case study](Case-Study/Executive-Summary.md)**

---

## Product overview

ERM consulting teams manually reviewed and sorted over 1,000 documents per M&A engagement, taking 1 to 2 weeks before substantive analysis could begin, with real risk of missing a critical compliance finding buried in an unstructured file. This platform connects to the engagement's virtual data room, categorizes documents against the firm's own due diligence taxonomy, scans for risk indicators, and synthesizes findings grounded in a historical report library, all isolated per engagement.

## Problem statement

| | |
|---|---|
| **Business problem** | Engagement throughput was capped by manual triage speed, limiting how many M&A deals the firm could support concurrently. |
| **User problem** | Consultants could not begin substantive analysis until 1 to 2 weeks of manual document sorting was complete. |
| **Opportunity** | Automate triage using the firm's own methodology, encoded as AI categorization and risk-scanning logic, while keeping a mandatory human validation step. |

## My role

Project Manager, working in partnership with the Product Manager, owning delivery from requirements discovery through UAT across a 6-person direct-report team in 3 months, with 8 internal stakeholders and regular C-level presentations.

## Product impact

| Metric | Result |
|---|---|
| Document sorting cycle time | 1 to 2 weeks → 3 to 4 hours (**~95% reduction**) |
| AI categorization accuracy | 80 to 85% |
| Documents processed per engagement | 500 to 600 in UAT, 1,000+ targeted in production |
| Languages supported | English, German, French, Spanish, Dutch |
| Live UAT engagements | 5 |

Full breakdown, including how each number was measured, in [Case-Study/Metrics.md](Case-Study/Metrics.md).

## Architecture

Four layers: a client layer (dashboard and review interface), an application and governance layer (API gateway, CBAC policy engine, SharePoint VDR connector), an AI layer (categorization, risk scanning, multi-language processing, findings synthesis, human validation), and a data layer (engagement document store, metadata, audit log).

![System architecture](Architecture/system-architecture.svg)

The step-by-step triage flow, from connecting a data room through the validation gate that produces an exportable finding, is in [Architecture/triage-pipeline.svg](Architecture/triage-pipeline.svg). The end-to-end user flow is in [Architecture/user-flow.svg](Architecture/user-flow.svg), and the data model is in [Architecture/er-diagram.md](Architecture/er-diagram.md).

## Key features

- **One-click SharePoint VDR connector** — no custom integration needed to onboard a new engagement.
- **AI categorization engine** — SME-defined due diligence taxonomy encoded directly into the classification logic.
- **Risk indicator scanning** — surfaces expired permits, compliance vulnerabilities, and incident language automatically.
- **Multi-language processing** — native support for German, French, Spanish, and Dutch documents.
- **Findings synthesis** — grounded in a 30+ report historical engagement library, not general knowledge.
- **CBAC isolation** — context-based access control enforced at the data layer, guaranteeing engagement confidentiality.
- **Mandatory human validation** — no finding can be exported without a logged consultant sign-off.

## Tech stack

| Layer | Technology |
|---|---|
| Cloud | Amazon Web Services (AWS) |
| LLM | Claude |
| Access control | CBAC (context-based, project-isolated) |
| Document sync | SharePoint VDR connector |
| Delivery | Agile/Scrum, Jira, Confluence |

## Product decisions

Three decisions defined this platform: encoding SME taxonomy into prompts instead of training a generic classifier, enforcing CBAC at the data access layer rather than just the UI, and making human validation mandatory with no bypass. The reasoning and trade-offs behind each are in [Case-Study/Product-Decisions.md](Case-Study/Product-Decisions.md).

## User journey

Connect the VDR folder → documents ingest and categorize automatically → risk scan flags issues → AI synthesizes findings against the historical library → the consultant reviews and validates → validated findings export to the due diligence report.

Full walkthrough with the flow diagram in [Research/User-Journey.md](Research/User-Journey.md).

## Repository structure

```
vdr-ai-intelligence-platform/
│
├── README.md                          Portfolio landing page (this file)
│
├── PRD/
│   └── Product-Requirements-Document.md   Full 22-section PRD
│
├── Case-Study/
│   ├── Executive-Summary.md
│   ├── Product-Decisions.md
│   ├── Metrics.md
│   └── Lessons-Learned.md
│
├── Architecture/
│   ├── system-architecture.svg
│   ├── triage-pipeline.svg
│   ├── er-diagram.md                  Mermaid ERD (renders natively on GitHub)
│   └── user-flow.svg
│
├── Research/
│   ├── User-Personas.md
│   ├── User-Journey.md
│   └── Pain-Points.md
│
├── Product/
│   ├── Feature-Prioritization.md
│   ├── Roadmap.md
│   ├── API-Design.md
│   └── Success-Metrics.md
│
├── Assets/
│   ├── hero.svg
│   ├── dashboard-mockup.svg
│   ├── document-review-mockup.svg
│   ├── workflow.svg
│   └── README.md                      Note on mockups vs. real screenshots
│
└── LICENSE
```

**A note on diagram formats:** diagrams are hand-authored `.svg` rather than `.png`, since GitHub renders them crisply at any size without a rasterization step. The entity relationship diagram is Mermaid inside a `.md` file, since GitHub renders Mermaid natively. The `Assets/` mockups are illustrative concept images rather than real product screenshots, since the underlying platform was built for confidential M&A engagements. See [Assets/README.md](Assets/README.md).

## License

[MIT](LICENSE)
