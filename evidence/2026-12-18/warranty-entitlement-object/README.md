# Warranty Entitlement object (Week 2.1)

Org: Meridian Appliance Care (alias meridian-care). Built by hand in Setup on 2026-12-18.

## Object
- Warranty_Entitlement__c, auto-number name WE-{00000}
- Reports, Activities and Track Field History on; Deployed

## Fields (sf sobject describe, custom fields only)
| Field | Type | Required | Restricted picklist |
|---|---|---|---|
| Asset__c | Lookup(Asset), don't allow deletion | yes | n/a |
| Account__c | Lookup(Account), don't allow deletion | yes | n/a |
| Plan_Tier__c | Picklist: Standard, Priority, Retailer VIP | no | yes |
| Retailer__c | Picklist: Harvey & Co, Domaine Living, Southgate Electrical, Direct | no | yes |
| Coverage_Start__c | Date | yes | n/a |
| Coverage_End__c | Date | yes | n/a |
| Claim_Limit__c | Currency(14,2), blank = no cap | no | n/a |
| Claims_Paid_To_Date__c | Currency(14,2), default 0 | no | n/a |
| Policy_Status__c | Picklist: Active (default), Expired, Cancelled, Claim Limit Reached | no | yes |
| Is_Currently_Covered__c | Formula (Checkbox), blanks as blanks | n/a | n/a |

Formula: Active status AND today within coverage dates AND (no claim limit OR paid to date below limit).

## History tracking
Policy Status, Coverage End, Claims Paid To Date.

## Shared org
No WBC configuration or records changed. No records created.
