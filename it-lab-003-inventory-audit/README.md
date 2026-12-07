# IT Lab 003 – Inventory Audit and Asset Reconciliation

**Completed:** December 6, 2026  
**Knowledge assessment:** 9/10 (90%)

## Objective

I conducted a simulated fulfillment center equipment inventory audit, comparing recorded asset assignments and statuses with physical inspection results. I documented discrepancies, recommended corrective actions, and built an automated Excel dashboard.

## Audit findings

| Metric | Result |
|---|---:|
| Total assets audited | 10 |
| Verified assets | 5 |
| Location mismatches | 2 |
| Status mismatches | 1 |
| Missing assets | 1 |
| Damaged assets | 1 |
| Open corrective actions | 5 |
| Initial audit accuracy | 50% |

## Corrective action plan

| Asset | Finding | Recommended action |
|---|---|---|
| IT-102 | Laptop returned to IT storage but assigned to SHIP-02 | Verify return and transfer history, then reconcile the asset record. |
| IT-103 | Scanner not found at PICK-03 | Review movement records, check nearby stations and coordinate with the department lead. Escalate if unresolved. |
| IT-104 | Printer in use at PACK-01 but listed as available | Confirm assignment and update its status to Deployed. |
| IT-107 | Damaged laptop listed as available | Remove from deployable stock and initiate a repair ticket. |
| IT-108 | Printer found at SHIP-03 rather than SHIP-01 | Verify the transfer and reconcile its recorded assignment. |

The five discrepancies remain open until the appropriate actions are completed and verified. The five correctly accounted-for assets require no corrective action.

## Deliverable

[IT_Lab003_Inventory_Audit.xlsx](IT_Lab003_Inventory_Audit.xlsx) — my completed inventory audit, asset reconciliation, corrective action tracking and Excel dashboard.

The workbook contains three worksheets:

- **Asset Inventory:** Original asset records.
- **Physical Audit:** Inspection results, discrepancy classifications, corrective actions and resolution statuses.
- **Dashboard:** Automated counts, audit accuracy and a pie chart summarizing the audit findings.

The dashboard uses `COUNTA` to count audited asset IDs, `COUNTIF` to summarize findings and open actions, and a verified-assets-to-total-assets ratio formatted as a percentage.

## Lessons learned

- Physical presence alone does not establish inventory accuracy; location, status and condition must also agree.
- Verify movement history before changing asset records.
- Separate audit findings, corrective actions and resolution statuses.
- Keep missing and damaged equipment accounted for through appropriate investigation or repair procedures.
- Use consistent source-data labels so dashboard formulas calculate accurately.

## Skills demonstrated

IT asset management, physical inventory auditing, discrepancy reconciliation, corrective action tracking, Excel formulas, percentage calculations, data visualization and management reporting.

All equipment records and findings are simulated. No internal company data or production infrastructure was used.
