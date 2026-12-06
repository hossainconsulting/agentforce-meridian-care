# Meridian Appliance Care baseline inspection

Date: 7 December 2026, Australia/Sydney.
Target: fictional Meridian Appliance Care Salesforce Developer Edition, CLI alias `meridian-care`.
Repository baseline: `d4245d973a091bf40d3361fafbddffcf962356ea`.
Requirement: Hemayet requested the baseline findings be saved, committed, pushed and presented in a draft PR.

## Evidence method and target

Codex visually reviewed screenshots supplied by Hemayet during the guided session. Hemayet operated Salesforce and the CLI on salesforce-dev. This is a sanitised transcription of those observations, not a direct API check, metadata retrieval, fresh capture by Codex or functional acceptance test. UI actions have no recorded exit status.

The terminal screenshot shows one returned row, Meridian Appliance Care and Developer Edition, followed by Querying Data... done, for:

```sh
sf data query --target-org meridian-care --query "SELECT Name, OrganizationType FROM Organization"
```

The subsequent browser screenshots show the Meridian Appliance Care domain and Company Information name. The initial app was Hossain Enquiry Tracker. App presence and its displayed USD performance total are not proof of project scope, revenue or the corporate currency. This is separate from the Meridian Field Services pilot.

The repository historically documents `devorg`. This session verifies only the supplied `meridian-care` identity output; equivalence with every machine's historical alias mapping is not independently established. Use the explicit verified target for future operations. Shared-org demo records and existing configuration remain protected under CLAUDE.md.

## Organisation and currency baseline

Company Information shows English (Australia) default locale, English default language, Australia/Sydney default time zone, July fiscal-year start and Australian Dollar corporate currency. Multiple currencies is enabled. The street address is deliberately omitted.

Manage Currencies shows Advanced Currency Management enabled and Parenthetical Currency Conversion enabled. Active currencies are AED, AUD, EUR, GBP and USD. AUD is marked corporate. Each displayed conversion rate is 1.000000 with two decimal places.

Dated Exchange Rates shows Exchange Rates for: All dates, the same five active currencies with displayed exchange rates 1.000000, AUD marked corporate, and no inactive currencies. No currency-specific rate history was opened. These are observed configured values, not verified market exchange rates, approved test assumptions or proof of correct reporting. No rate, currency or feature setting was changed.

## Case schema and record types

Visible fields include Account Name (`AccountId`, Lookup(Account)), Asset (`AssetId`, Lookup(Asset)), Business Hours (`BusinessHoursId`, Lookup(Business Hours)), Case Currency (`CurrencyIsoCode`, Picklist), Case Number (Auto Number), Case Origin (`Origin`, Picklist), Case Owner (`OwnerId`, Lookup(User,Group)), Case Reason (`Reason`, Picklist), Case Record Type (`RecordTypeId`) and Contact Name (`ContactId`, Lookup(Contact)). This is a partial visible inventory, not proof of a Meridian-specific build.

Seven active Case record types are listed: Catering, General Case, Hardware, Refund Case, Software, Technical and Tier 1 Support. General Case detail shows API name `General_Case`, active, description Use this record type to create general cases, and support process WBC General Support. Its editable picklist list includes Case Origin, Case Reason, Potential Liability, Priority, Product, SLA Violation and Type; their values were not inspected.

WBC General Support shows the description Extended process for cases involving refunds, billing disputes, and approval workflows. Selected statuses are New, In Progress, Waiting on Billing Team, Waiting on Approval, Pending Parts, Waiting on Customer and Closed (Closed). Default is In Progress. Available Values shows None. The page was editable; Hemayet was instructed to Cancel. The next screenshot returns to General Case detail. No save or change was observed, and no metadata-diff confirmation was performed.

These WBC labels are consistent with the repository's historical shared-org warning. Their presence does not establish suitability for Meridian or authorise cleanup, renaming or removal.

## Case page layouts and assignment

Eight layouts are listed, preserving their distinct spellings:

- Case (Marketing) Layout
- Case (Sales) Layout
- Case (Support) Layout
- Case Layout
- Case Layout - Refund
- Case Layout-General
- Case Layout-Refund
- Refund Page Layout

The assignment table shows System Administrator / General Case assigned to Case Layout. Other visible General Case rows also show Case Layout; a complete assignment audit was not performed. The current user's profile was not separately verified.

Case Layout includes a highlights panel, Classic publisher actions and predefined Mobile and Lightning actions. Visible sections include Case Information, Web Information, Additional Information, System Information, Description Information, Custom Links, Entitlement, SLA & Entitlement and Milestone. Fields visible in the layout include Status, Priority, Case Origin, Case Currency, Contact, Account, Product, Potential Liability, Engineering Req Number, SLA Violation, Subject, Description, Internal Comments, Asset, Service Contract, Entitlement Name, Milestone Status, SLA Policy Start Time and Milestone Status Icon.

Visible related lists include Solutions, Open Activities, Activity History, Case Comments, Attachments and Case History. Palette field names such as freshDeskId and FreshDesk URL do not prove an integration is connected or functioning. Likewise, entitlement and milestone fields on the layout do not establish configured or tested SLA processes. Layout sample names, phone/email values, dates and case numbers are placeholders, not saved records.

At the last supplied screenshot the Case Layout editor remained open. Hemayet was guided to Cancel without saving, but no subsequent confirmation screenshot was supplied before this documentation task. No layout save or change was observed; exit from the editor remains unconfirmed.

## Scope, privacy and validation

This session inspected baseline configuration only. No records, settings, currencies, support processes, record types, assignments, layouts, integrations or automation were created, changed, deployed or activated. No purge or seed script was run. No Agentforce, coverage, routing, access, currency-conversion, email, entitlement, milestone, Apex or functional acceptance test was run. Org-to-repository metadata parity remains unverified. Existing demo records were not touched. Implementation and measured deflection outcomes are not established.

Raw screenshots are excluded because they include a street address, user/account identifiers and unrelated desktop content. This transcription omits addresses, usernames, emails, record/org IDs and auth information. No credentials or customer records are added. Supporting files are this note, the dated build-log entry and README status update.

Hemayet authorised this documentation task in chat. The session's earlier Claude-idle confirmation remains the coordination source; no live monitoring or changes to Claude work are claimed.

Documentation checks: reviewed against supplied screenshots and repository context, checked relative evidence links locally, and passed git diff --cached --check before commit. No tests were added for this documentation-only change.

Next guided step: confirm the Case Layout editor was exited with Cancel, then review the repository's shared-org constraints before selecting further read-only inspection or an approved implementation exercise.
