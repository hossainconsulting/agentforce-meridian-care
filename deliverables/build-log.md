# Build log — The Meridian Engagement

Every change, with the reason and the requirement it traces to. This is the
artefact that survives the project and the one an auditor or a successor reads.

| Date | Component | Type | Change | Why / requirement |
|---|---|---|---|---|
| 2026-09-04 | `deliverables/ai-guardrails-framework.md` | Deliverable | Five-layer AI guardrails framework applied to Meridian: control inventory per layer, traceability table, deflection counting definition, five-item gap register | Week 3 design precondition. The agent design rules are all System/Process layer; Governance, Operating Model and Culture are unowned. Decision 1 (override authority) blocks four of five layers |
| 2026-12-07 | Org currency and Case baseline | Inspection | Recorded supplied CLI identity, Australian settings, multicurrency/rates, Case fields, seven record types, WBC General Support and layouts/assignment; no configuration changes or functional tests | Establish shared-org baseline without conflating existing demo configuration with Meridian delivery. See [evidence](../evidence/2026-12-07/setup-baseline/README.md); final layout-editor cancellation unconfirmed |
| 2026-12-18 | `Warranty_Entitlement__c` | Custom object | New object (WE-{00000}) with 10 fields: Asset and Account lookups, Plan Tier, Retailer and Policy Status restricted picklists, coverage dates, claim limit and paid-to-date currency, Is_Currently_Covered__c checkbox formula; history on status, end date and paid to date | Week 2.1 of week2-build-brief.md: warranty coverage per asset so the agent can check cover before a claim. See [evidence](../evidence/2026-12-18/warranty-entitlement-object/README.md) |
