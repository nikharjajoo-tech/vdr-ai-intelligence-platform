# API design

## Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/auth/login` | Authenticate user |
| GET | `/api/v1/engagements` | List engagements the user has access to |
| POST | `/api/v1/engagements/{id}/connect-vdr` | Connect a SharePoint VDR folder to an engagement |
| GET | `/api/v1/engagements/{id}/documents` | List ingested documents, category, and status |
| POST | `/api/v1/engagements/{id}/documents/{docId}/categorize` | Re-run categorization on a document |
| GET | `/api/v1/engagements/{id}/risk-flags` | List risk flags raised for an engagement |
| POST | `/api/v1/engagements/{id}/findings/generate` | Generate findings synthesis grounded in the historical library |
| POST | `/api/v1/findings/{id}/validate` | Record consultant validation or correction of a finding |
| GET | `/api/v1/engagements/{id}/dashboard` | Retrieve processing state, alerts, and review velocity |
| GET | `/api/v1/admin/cbac` | Retrieve CBAC isolation rules and access logs (admin only) |

## Design principles
- **CBAC is checked on every document and finding request, server-side.** Isolation between engagements cannot be bypassed by calling the API directly, since the check happens at the data access layer rather than only in the dashboard UI.
- **Validation is a first-class, separately logged action.** `/findings/{id}/validate` exists as its own endpoint specifically so an export request can verify a validation record exists before allowing a finding out of the system.
- **Categorization can be re-run per document**, so a low-confidence or disputed classification doesn't require re-processing the entire engagement.

See the [data model and entity relationship diagram](../Architecture/er-diagram.md) for how these endpoints map to underlying entities.
