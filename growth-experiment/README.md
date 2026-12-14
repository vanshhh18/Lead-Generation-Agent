# Lead List Health Check — Growth Experiment

A no-signup, browser-side CSV audit prototype for a B2B contact-data product.

## Growth hypothesis
If a prospect can see the quality gaps in their own lead list before creating an account, more of them will try the product's enrichment workflow. This is a product-led acquisition experiment, not a claim of verified enrichment.

## What I built
- A single-page CSV upload tool.
- Checks basic email formatting, missing company/name/email/phone/website fields, and duplicate email addresses.
- Produces a simple completeness score, field coverage report, recommended fixes, and downloadable audit CSV.
- Processes the CSV in the browser; no file upload or backend is involved.

## Try it
Open `index.html` locally in a browser, click **Try sample data**, then **Analyse CSV**. You can also upload your own CSV with headers such as `company,name,email,phone,website`.

## Important limitations
This prototype does not verify mailbox deliverability, phone ownership, company status, contact freshness, or permission to contact. The score measures field completeness only. A production version should connect a reputable enrichment/verification API, show source and freshness metadata, apply rate limits, and provide consent/compliance controls.

## How I would measure the experiment
1. Landing-page visitor → tool-start rate.
2. Tool-start → completed-audit rate.
3. Completed-audit → signup / work-email capture rate.
4. Signup → first paid enrichment conversion.
5. Enrichment usage and 30-day retention by acquisition source.

Run an A/B test against a standard demo-request CTA. Do not optimize only for email captures; track activated accounts and paid conversion.

## AI prompts used

### Prompt 1 — growth strategy
"Act as a growth lead for a B2B contact-data SaaS. Rank five low-cost acquisition experiments by time-to-launch, product-led conversion potential, and fit for a small team. Prioritize experiments that demonstrate data quality before asking for a sales call. Give a hypothesis, execution steps, and measurable funnel metrics."

### Prompt 2 — prototype specification
"Design a single-file HTML/CSS/JavaScript prototype for a free B2B lead-list health checker. It should accept a CSV locally in the browser, detect common company/name/email/phone/website columns, report missing-field coverage, basic email-format validity and duplicate emails, show a transparent completeness score, recommend fixes, and export an audit CSV. Do not send data to a server. Clearly state that syntax checks are not deliverability verification and do not claim the tool enriches or verifies contacts."

### Prompt 3 — review and guardrails
"Review the prototype as a skeptical product engineer. Look for misleading claims, privacy risks, CSV edge cases, and metrics that could incentivize low-quality signups. Make limitations explicit: no deliverability, phone ownership, freshness, or consent verification. Recommend a small experiment with activation and paid-conversion metrics."
