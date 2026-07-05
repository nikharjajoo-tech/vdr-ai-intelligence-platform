# User journey

## The end-to-end flow

1. **Connect.** The consultant or system architect connects the engagement's SharePoint VDR folder to the platform with one click.
2. **Ingest and categorize.** Documents are automatically pulled, unpacked, and categorized against the firm's due diligence taxonomy.
3. **Risk scan.** The platform scans categorized documents for compliance vulnerabilities, expired permits, and incident indicators.
4. **Review on the dashboard.** The consultant reviews categorized documents and flagged risks through the visibility layer.
5. **Validate findings.** The consultant validates or corrects AI-generated findings before they can be treated as final.
6. **Export to due diligence report.** Validated findings feed into the engagement's due diligence deliverable.

![End to end user flow diagram](../Architecture/user-flow.svg)

## Why validation has no bypass
Step 5 cannot be skipped, even under deal-timeline pressure. That was a deliberate design choice: an optional validation step gets skipped exactly when time pressure is highest, which is also when a missed compliance finding would matter most.

## Where the journey diverges by persona
- **Consultants** live primarily in steps 4 and 5, reviewing flagged risks and validating findings.
- **System architects** engage almost entirely at step 1, and rarely touch the platform again once an engagement is connected.
- **Practice leads** interact with the categorization taxonomy itself, maintaining the logic consultants rely on in step 2, rather than reviewing individual engagements.

See the [Product Flow](../PRD/Product-Requirements-Document.md#11-product-flow) in the PRD for the underlying decision logic behind each step.
