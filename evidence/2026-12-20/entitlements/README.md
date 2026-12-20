# Business hours and entitlement processes (Week 2.4)

Org: Meridian Appliance Care (alias meridian-care). Built by hand in Setup on 2026-12-19 and 2026-12-20.

## Baseline before
Entitlement Management already on. One set of business hours (Default, Sydney, default). 5 WBC entitlement processes (Standard Case, Case Standard Entitlement Process, Standard Support Warranty, WBC Standard SLA Process, Top Response), left unchanged.

## Meridian Support Hours (01mdM00000PPhplQAD)
Active, not default, Australia/Sydney. Monday to Saturday 8:00 to 18:00. Sunday no hours (first saved as 24 hours, fixed to null).

## Entitlement processes (Case, Meridian Support Hours, exit when Closed = True, all inactive)
Each uses the existing First Response milestone type (557dM00000cF3R7QAK), order 1, criteria Case: Closed = False, with a warning Task to the case owner (priority High, due on the trigger date).

| Process | Id | First Response | Warning before deadline | Task subject |
|---|---|---|---|---|
| Meridian Standard | 552dM0000134809QAI | 2880 min (48 business hours) | 480 min | First response due within 8 business hours |
| Meridian Priority | 552dM0000139MOrQAM | 1440 min (24 business hours) | 240 min | First response due within 4 business hours |
| Meridian Retailer VIP | 552dM0000139vXwQAI | 480 min (8 business hours) | 120 min | First response due within 2 business hours |

## WBC impact
None. WBC business hours, entitlement processes and milestone types unchanged. No records created. Processes stay inactive until entitlements are linked in a later step.
