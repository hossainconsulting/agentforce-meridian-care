# Case record types and lifecycle (Week 2.2)

Org: Meridian Appliance Care (alias meridian-care). Built by hand in Setup on 2026-12-19.

## Case statuses
Before: 7 values (New, In Progress (default), Waiting on Billing Team, Waiting on Approval, Pending Parts, Waiting on Customer, Closed).
Added 5, not added to WBC record types: Entitlement Check, Technician Dispatched, Awaiting Parts, Resolved, Working. 12 active. Default stays In Progress (WBC).

## Support processes
| Process | Id | Values (default New) |
|---|---|---|
| Warranty Claim Process | 019dM0000089ba1QAA | New, Entitlement Check, Technician Dispatched, Awaiting Parts, Resolved, Closed |
| General Enquiry Process | 019dM0000089bbdQAA | New, Working, Resolved, Closed |

## Record types (active, System Administrator only, not default for any profile, Case Layout)
| Record type | Developer name | Process |
|---|---|---|
| Warranty Claim | Warranty_Claim | 019dM0000089ba1QAA |
| General Enquiry | General_Enquiry | 019dM0000089bbdQAA |

## Case fields
- Warranty_Entitlement__c: Lookup(Warranty_Entitlement__c), clear value on delete, child relationship Cases. Case Layout only.
- Resolution_Category__c: restricted picklist Repaired, Replaced, Not Covered, Customer Cancelled, Duplicate. Meridian record types only. Case Layout only.

## Validation rule Closure_Requires_Resolution_Category (active, error on Resolution Category)
Deviation from brief: added a record type condition so WBC cases are not blocked from closing.
    AND(
      ISPICKVAL(Status, "Closed"),
      ISBLANK(TEXT(Resolution_Category__c)),
      OR(
        RecordType.DeveloperName = "Warranty_Claim",
        RecordType.DeveloperName = "General_Enquiry"
      )
    )

## Open item
Existing WBC rules Type_Has_To_Be_filled_When_Closed and Type_Required_When_Closed (both active, error on Type) also apply to Meridian cases, so Type must be set before closing. Decide before Week 3 agent closure.

## Shared org
No WBC values, processes, record types, layouts or rules changed. No records created.
