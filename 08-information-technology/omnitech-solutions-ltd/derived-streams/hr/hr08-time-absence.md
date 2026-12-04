# OTS-HR08 — Workforce time and operations

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OTS-HR08

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR08) and adapted to Information Technology; people, records and amounts are fictional. **Enterprise sponsors:** OTS-P06, OTS-P07, OTS-P13. **Master anchors:** OTS-M03, OTS-M09, OTS-M11, OTS-M18. **Lead:** Nadia Fernandes.

**Teaching profile:** OmniTech Solutions Ltd · 98,000 employees (fictional) · 41 countries.

### A — Understand (master 01–04)
**Mission:** **Keep people rested, record time as it was worked and make every result explainable.**
OmniTech Solutions employs 98,000 people in 41 countries across cloud, enterprise software, cybersecurity, AI and data and managed services.

**Incident:** An incident shift from 23:00 to 02:00 has no time zone, the project code changes at midnight and the payroll export is already queued.

**Personas and proposed decision rights:**
- **OTS-HR08-P01 — Nadia Fernandes, Global Workforce Time Product Director:** Policy, architecture, integration, adoption and value. Same name as enterprise persona OTS-P07. Proposed domain design owner; sponsor approves funding.
- **OTS-HR08-P02 — Marcus Okoro, SRE and Managed Services Duty Manager:** Incident cover without exhausting the same people. Same name as enterprise persona OTS-P08. Domain counterpart; validate authority during discovery.
- **OTS-HR08-P03 — Ananya Gupta, Site Reliability Engineer:** On-call, call-back and allowances recorded fairly. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OTS-HR08-P04 — Katrin Schulz, Labour Relations and Privacy Counsel:** No excessive tracking and no unlawful override. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OTS-HR08-P05 — Ravi Patel, Payroll Integration Lead:** Approved, complete and reconciled time inputs. Same name as enterprise persona OTS-P14. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Copying one entry to payroll and billing is efficient and mixes attendance, pay and contract rules. Discarding it loses real work.

**Discovery questions:** Which time zone governs the incident? What is working time, on-call and billable? Who approves coverage and who approves pay inputs? How is a correction handled after export? What may an agent draft, and what only a person approves?

**Today:** Ticket timestamps stand in for timesheets; On-call rotas live in paging tools; Billable and paid hours are mixed; Global teams hand over across zones; Comp time is agreed informally; Exports are rerun without version control.

**Options:** keep local time systems under control; move to one global rule model; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OTS-HR08-CAP01 capability group:** scheduling; capture and pairing; absence and balances; rest exception control; valuation; payroll handoff; worker explanation.

**OTS-HR08-VS01 value stream:** Plan → capture → validate → assess rest → approve → value → hand over → reconcile → explain.

**Information objects:** work schedule; shift; time event; absence request; time account; rest exception; valuation result; payroll batch and acknowledgment. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment data; scheduling plans work; SAP SuccessFactors Time Tracking and Time Off record, approve and value time; operations and safety decide rest exceptions; payroll consumes approved results. Subscription and country coverage must be verified. This is a proposed design, not a configured tenant.

**OTS-HR08-ADR01 (proposed):** Keep the raw event, confirm time zone and worker correction, then send separate approved inputs to payroll and project costing.

### D — Transformation (master 13–16)
**OTS-HR08-DC-REQ01:** every time record has one identity, keeps its original and has a status backed by evidence. **OTS-HR08-DC-REQ02:** a missing, unpaired, rejected or unknown item stays visible to an accountable owner and is never inferred from the roster.

**OTS-HR08-DC-EXP01 — delivery experiment:** with synthetic data, run one full shift cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; safety, payroll, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Cross-Midnight, Time Zone Absent:** The entry cannot be valued because the time zone and date boundary are unknown.
- **Approved Time, Billing Disputed:** Payroll inputs are approved but the client disputes the billable hours.
- **Correction After Export:** A correction arrives after export and a rerun could duplicate time.

**OTS-HR08-DC-T01 test portfolio:** Cross-Midnight, Time Zone Absent; Approved Time, Billing Disputed; cross-midnight shift; duplicate event; backdated correction; payroll rejection. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Hours at stake | Expected handling |
|---|---|---|---|
| OTS-HR08-R01 | Cross-Midnight, Time Zone Absent | 8 | Keep the original, hold the unknown part and trace it |
| OTS-HR08-R02 | Approved Time, Billing Disputed | 12 | Named decision before any assignment or valuation |
| OTS-HR08-R03 | Duplicate event after reconnection | 8 | Count once by event key |
| OTS-HR08-R04 | Rejected record at payroll handoff | 4 | Owner assigned before cutoff |
| OTS-HR08-R05 | Clean shift, comparison case | 8 | Proceed through normal approval and valuation |

**Design areas to test:** working time, on-call, rest, billing separation, purpose; country, service line, on-call model, wave; person, job, location, time profile, validity; time type, on-call, call-back, project reference; calendar, rotation, handover, time zone; rota, skill, access level, availability; old rota, new rota, reason, approver; type, dates, duration, approver, status; accrual, comp time, balance, expiry; leave type, dates, status, return plan; event, web, mobile, ticket source, time zone; start, end, pair state, duplicate key; hours, project, approver, status; rule, effective date, allowance, quantity; rest interval, night pages, limit source, decision; requested hours, quota, used, approver; standby, page time, work, rest effect; original, correction, reason, export version; person, category, project, acknowledgment; purpose, activity data, retention, access; role, action, population, delegation; interface, paging, ticketing, release; balance, rotas, comp time, history; outage, manual log, authority, re-entry; accepted time, pages per person, short rest.

**Simulation:** act as Nadia Fernandes; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OTS-HR08-DC-KPI01:** Approved-time reconciliation = time records approved and accepted by payroll by cutoff / records due; pair with open rest exceptions and unresolved disputes. Baseline and target are not set.

**Trace:** OTS-HR08-CAP01 → OTS-HR08-VS01 → OTS-HR08-DC-REQ01/02 → OTS-HR08-ADR01 → OTS-HR08-DC-EXP01 → OTS-HR08-DC-T01 → OTS-HR08-DC-KPI01. **OTS-HR08-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/08-HR08-IT-information-technology/0-The-Origin-Story/sprint/information-technology-hr08-origin-story.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR08 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/time-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr08-time-absence.md) · [matching Notion HR08 page](https://app.notion.com/p/3d0ce6de608981ffb61de1464da04f86).
