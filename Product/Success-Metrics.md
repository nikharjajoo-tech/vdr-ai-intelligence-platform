# Success metrics framework

This is the KPI framework defined before launch. For the actual results achieved against it, see [Case-Study/Metrics.md](../Case-Study/Metrics.md).

## Business metrics
- Engagement throughput (concurrent deals supported without added headcount)
- Time from engagement kickoff to first substantive analysis
- Consultant hours saved per engagement on manual triage

## Product metrics
- Documents processed per engagement
- Risk flags reviewed and validated per engagement
- Dashboard adoption
- Multi-language document volume processed

## AI metrics
- AI categorization accuracy
- Risk indicator detection precision and recall
- Findings synthesis quality against the historical grounding library
- False positive / false negative rate on risk flags

## Operational metrics
- Document ingestion success rate via the SharePoint VDR connector
- Ingestion throughput at target scale
- CBAC isolation integrity (zero cross-engagement access events)
- Processing time per document batch

## Why four categories, not one dashboard
Business metrics justify the platform to firm leadership. Product metrics show whether consultants are actually relying on the triage output. AI metrics are what determine whether the categorization and risk scanning can be trusted as a foundation for analysis, and operational metrics, especially CBAC isolation integrity, are the ones that protect the firm from the single worst outcome in this domain: a cross-engagement data exposure in a live deal.
