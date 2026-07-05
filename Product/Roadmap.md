# Roadmap

## Phase 1: MVP
SharePoint VDR connector, core ingestion, and AI categorization, validated against a single engagement.

## Phase 2
Risk indicator scanning, CBAC project-based isolation, and the dashboard/visibility layer.

## Phase 3
Multi-language processing and findings synthesis grounded in the historical library.

## Future vision
Cross-engagement benchmarking analytics, automated due diligence report formatting, and expanded language support.

## Sequencing logic
Ingestion and categorization had to be trustworthy before risk scanning could be built on top of them, so Phase 1 focused entirely on getting a single engagement's documents sorted correctly. CBAC isolation landed in Phase 2 alongside risk scanning rather than Phase 1, since the MVP validated against a single engagement did not yet need multi-tenant isolation, but no engagement past the MVP could go live without it.

For the reasoning behind the platform's three hardest calls, see [Product Decisions](../Case-Study/Product-Decisions.md).
