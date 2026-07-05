# Data model and entity relationship diagram

GitHub renders Mermaid natively inside markdown files, so the entity relationship diagram lives here as Mermaid rather than as a static image.

## Key entities

| Entity | Purpose |
|---|---|
| User | A consultant or system architect, scoped to one or more engagements |
| Engagement | A single M&A deal, the unit of CBAC isolation |
| Document | An ingested file from the connected VDR, scoped to one engagement |
| Category tag | The due diligence theme a document is classified under |
| Risk flag | A compliance vulnerability, expired permit, or incident indicator raised against a document |
| Finding | A synthesized conclusion grounded in the historical report library |
| Historical report | A prior ERM engagement report used to ground findings synthesis |
| Language | The detected language of a document, one of English, German, French, Spanish, or Dutch |
| Validation | A logged consultant sign-off or correction required before a finding can be exported |

## Diagram

```mermaid
erDiagram
    USER ||--o{ ENGAGEMENT : works_on
    ENGAGEMENT ||--o{ DOCUMENT : contains
    DOCUMENT }o--|| CATEGORY_TAG : classified_as
    DOCUMENT ||--o{ RISK_FLAG : raises
    DOCUMENT }o--|| LANGUAGE : written_in
    ENGAGEMENT ||--o{ FINDING : produces
    FINDING }o--|| HISTORICAL_REPORT : grounded_in
    FINDING ||--o{ VALIDATION : requires
    USER ||--o{ VALIDATION : performs
    USER ||--o{ AUDIT_LOG : generates

    ENGAGEMENT {
        uuid id PK
        string deal_name
        string cbac_scope
        timestamp started_at
    }
    DOCUMENT {
        uuid id PK
        uuid engagement_id FK
        string category
        string language
        string status
    }
    RISK_FLAG {
        uuid id PK
        uuid document_id FK
        string risk_type
        string status
    }
    FINDING {
        uuid id PK
        uuid engagement_id FK
        string status
        timestamp validated_at
    }
```
