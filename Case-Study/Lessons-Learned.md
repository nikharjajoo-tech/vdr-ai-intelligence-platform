# Lessons learned and future improvements

## What worked
**Encoding SME judgment instead of trying to replace it.** Translating the firm's own keyword-based taxonomy into prompts, rather than training a generic classifier, was what made consultants trust the platform's categorization enough to build analysis on top of it.

**CBAC enforced at the data layer.** Isolating engagements at the point of data access, not just in the interface, meant the isolation guarantee held regardless of how a request reached the system, which mattered enormously in a confidential deal environment.

**A strict story-point overflow policy for demo-driven scope creep.** High stakeholder interest during bi-weekly demos routinely generated new feature requests. Formally estimating and deferring every one of them to the next sprint protected the 3-month delivery timeline.

## What I'd do differently
**Define the grounding library update process up front.** How and when new completed engagement reports get added to the 30-plus report historical library was worked out during UAT rather than designed before launch.

**Track risk-flag precision and recall as a standing metric.** Validation leaned heavily on consultant spot-checks during UAT rather than a persistent measurement against known findings from completed engagements.

## Future improvements
- **Cross-engagement benchmarking analytics** for practice leads, to compare due diligence findings patterns across deals without exposing confidential specifics.
- **Automated due diligence report formatting**, so validated findings flow directly into the client deliverable template.
- **Expanded language support** beyond the initial four, as the firm takes on engagements in new regions.

## The broader takeaway
Automating due diligence triage safely meant being precise about which part of the job the AI should own. The platform owns sorting and flagging; the consultant owns every conclusion. Making that boundary structurally unskippable, not just a described best practice, is what let the firm trust the speed gain.
