# Product decisions

## 1. SME-defined taxonomy over a statistical classifier
**The call:** translate the firm's own keyword-based due diligence categorization logic directly into Claude system prompts, rather than training a general-purpose document classifier.

**Why:** categorization needed to reflect ERM's own methodology, the categories its consultants already think in, not a generic scheme that happened to sort documents into arbitrary buckets.

**Trade-off accepted:** requires ongoing SME input to maintain the taxonomy as new document types appear. Worth it, because consultants trust output they recognize as their own methodology.

## 2. Enforcing CBAC at the data access layer, not the UI
**The call:** context-based access control blocks cross-engagement access at the point of data retrieval, not just by hiding options in the interface.

**Why:** in an active M&A deal, a UI-only restriction is not a real isolation guarantee. Anyone who could reach the API directly could otherwise cross an engagement boundary.

**Trade-off accepted:** adds engineering complexity to every data access path. Worth it, because the cost of a cross-engagement data exposure incident in a live deal is severe.

## 3. Mandatory human validation before any finding export
**The call:** no AI-generated finding can be exported into a due diligence deliverable without an explicit, logged consultant validation, with no bypass option.

**Why:** due diligence findings carry legal and financial weight. Making validation optional would have meant it got skipped exactly when deal-timeline pressure was highest, which is also when a mistake would matter most.

**Trade-off accepted:** adds a required step that cannot be bypassed even when a team is confident in the AI output. Worth it, because it guarantees professional judgment stays in every conclusion, not just the ones a consultant chose to double-check.

## What I'd reconsider
I would define the historical grounding library's update process from day one rather than as an open question discovered after UAT. See [Lessons Learned](./Lessons-Learned.md).
