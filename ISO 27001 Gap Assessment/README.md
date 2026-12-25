# ISO 27001 Gap Assessment
 
A small gap assessment in Excel. It compares a made-up online store, Maple Cart, with ISO/IEC 27001:2022, the international standard for managing information security.
 
The company and all findings are fictional. This is a practice project, not a real audit.
 
## What's a gap assessment?
 
It compares how a company handles security now with what the standard expects. The difference is the gap. Companies often do one before a certification audit so they can fix problems first.
 
## What's in the file
 
[ISO27001_Gap_Assessment.xlsx](ISO27001_Gap_Assessment.xlsx) has four tabs:
 
- **Company** - a short profile of Maple Cart: what it does, its staff, systems and the information it holds
- **Gap Assessment** - 16 controls with the current state, the gap and a status
- **Action Plan** - a fix, owner, priority and target date for each gap
- **Summary** - counts by control group. These are formulas, so they update when a status changes.
 
## Scope
 
ISO 27001 lists 93 security controls in Annex A, in four groups. This project covers a sample:
 
| Group | In the standard | Covered here |
| --- | --- | --- |
| Organizational | 37 | 6 |
| People | 8 | 3 |
| Physical | 14 | 2 |
| Technological | 34 | 5 |
 
A full assessment would cover every control plus the management requirements in clauses 4 to 10, such as leadership, risk assessment and internal audits. Those are not covered here.
 
## Statuses
 
- **Implemented** - in place and working
- **Partial** - in place, but with gaps
- **Not implemented** - missing
- **Not applicable** - doesn't fit the company, with a reason given
 
Outsourced development (8.30) is Not applicable because Maple Cart builds its website in-house. In a real company, this would be recorded in the Statement of Applicability, which lists every control and explains why it is or isn't used.
 
## Results
 
| Status | Controls |
| --- | --- |
| Implemented | 4 |
| Partial | 8 |
| Not implemented | 3 |
| Not applicable | 1 |
 
Main things to fix first:
 
- All 20 staff can open the customer database, but only 6 need to
- Someone who left the company still had a login
- The store admin page has no multi-factor login
- Backups run every night, but a restore has never been tested
- There is no patching schedule and no incident process
 
A status and a priority are different things. Backups are only Partial, but they're High priority because the company could lose everything if a restore fails.
