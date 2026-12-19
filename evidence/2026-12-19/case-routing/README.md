# Queues and Case routing (Week 2.3)

Org: Meridian Appliance Care (alias meridian-care). Built by hand in Setup on 2026-12-19.

## Baseline before
12 queues (8 for Case), none named Claims, Enquiries or Escalations. 7 Case assignment rules; only WBC Holiday Routing active.

## Queues (Case only, no queue email, member: Hemayet Hossain)
Claims, Enquiries, Escalations.

## Assignment rule Meridian Case Routing (active, Id 01QdM000009RZan)
| Order | Formula | Queue |
|---|---|---|
| 1 | AND(RecordType.DeveloperName = "Warranty_Claim", ISPICKVAL(Warranty_Entitlement__r.Plan_Tier__c, "Retailer VIP")) | Escalations |
| 2 | RecordType.DeveloperName = "Warranty_Claim" | Claims |
| 3 | TRUE | Enquiries |

Plan Tier lives on Warranty_Entitlement__c, so entry 1 reads it through the Case lookup.

## WBC impact
Activating Meridian Case Routing deactivated WBC Holiday Routing (01QdM000007PJ1uUAG), as the brief expects. New WBC cases created with assignment rules on now fall to entry 3 (Enquiries). WBC queues and rules are otherwise unchanged. No records created.
