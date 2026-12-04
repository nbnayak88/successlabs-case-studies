# OW-HR08 — Workforce time and operations

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OW-HR08

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR08) and adapted to Industrials; people, records and amounts are fictional. **Lead:** Vikram Desai.

**Teaching profile:** OmniWorks Industrial Systems Ltd · 74,000 employees (fictional) · 36 countries.

### A — Understand (master 01–04)
**Mission:** **Keep people rested, record time as it was worked and make every result explainable.**
OmniWorks Industrial Systems employs 74,000 people in 36 countries across 61 manufacturing, engineering and assembly facilities and 320 service depots.

**Incident:** During a planned shutdown the same maintenance technicians show repeated excessive hours, one cross-midnight clock-out is missing and the supervisor asks to override the controls.

**Personas and proposed decision rights:**
- **OW-HR08-P01 — Vikram Desai, Global Workforce Time Product Director:** Policy, architecture, integration, adoption and value. Name taken from the sprint or added for this synthetic case. Proposed domain design owner; sponsor approves funding.
- **OW-HR08-P02 — Monika Bauer, Shutdown Maintenance Supervisor:** Staffing flexibility during critical work. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OW-HR08-P03 — Idris Bello, Maintenance Technician:** Correct premiums, rest protection and transparent corrections. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OW-HR08-P04 — Claire Dubois, Labour Relations and Privacy Counsel:** No excessive tracking and no unlawful override. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OW-HR08-P05 — Akira Mori, Payroll Integration Lead:** Approved, complete and reconciled time inputs. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Extending the same people finishes the job and distorts fatigue. Replacing them needs a verified qualification that may not exist tonight.

**Discovery questions:** May the same technician be extended, and who decides? Is a verified qualified replacement available? Which hours and premiums are owed? How is a correction handled after cutoff? What may an agent flag, and what only a person decides?

**Today:** Shutdown hours are tracked in spreadsheets; Depot time arrives from job cards; Rosters ignore actual hours; Qualification status sits elsewhere; Overrides happen by phone; Corrections arrive after payroll accepted the file.

**Options:** keep local time systems under control; move to one global rule model; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OW-HR08-CAP01 capability group:** scheduling; capture and pairing; absence and balances; rest exception control; valuation; payroll handoff; worker explanation.

**OW-HR08-VS01 value stream:** Plan → capture → validate → assess rest → approve → value → hand over → reconcile → explain.

**Information objects:** work schedule; shift; time event; absence request; time account; rest exception; valuation result; payroll batch and acknowledgment. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment data; scheduling plans work; SAP SuccessFactors Time Tracking and Time Off record, approve and value time; operations and safety decide rest exceptions; payroll consumes approved results. Subscription and country coverage must be verified. This is a proposed design, not a configured tenant.

**OW-HR08-ADR01 (proposed):** Separate capture, payable classification, permission to schedule and the safety response, each with an owner and evidence.

### D — Transformation (master 13–16)
**OW-HR08-DC-REQ01:** every time record has one identity, keeps its original and has a status backed by evidence. **OW-HR08-DC-REQ02:** a missing, unpaired, rejected or unknown item stays visible to an accountable owner and is never inferred from the roster.

**OW-HR08-DC-EXP01 — delivery experiment:** with synthetic data, run one full shift cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; safety, payroll, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Cross-Midnight Gap:** A clock-in exists, the clock-out is missing and payroll cutoff is close.
- **The Rest Override:** A supervisor requests extended duty and the proposed replacement has no verified task qualification.
- **The Post-Cutoff Correction:** Version two is approved after payroll accepted version one and a resend could duplicate hours.

**OW-HR08-DC-T01 test portfolio:** Cross-Midnight Gap; The Rest Override; cross-midnight shift; duplicate event; backdated correction; payroll rejection. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Hours at stake | Expected handling |
|---|---|---|---|
| OW-HR08-R01 | Cross-Midnight Gap | 8 | Keep the original, hold the unknown part and trace it |
| OW-HR08-R02 | The Rest Override | 12 | Named decision before any assignment or valuation |
| OW-HR08-R03 | Duplicate event after reconnection | 8 | Count once by event key |
| OW-HR08-R04 | Rejected record at payroll handoff | 4 | Owner assigned before cutoff |
| OW-HR08-R05 | Clean shift, comparison case | 8 | Proceed through normal approval and valuation |

**Design areas to test:** working time, rest, override, correction, purpose; facility type, pattern, country, agreement, wave; person, job, depot, time profile, validity; time type, account, work order link, eligibility; calendar, rotation, shutdown pattern, validity; shift, qualification, certificate, availability; old shift, new shift, reason, approver, notice; type, dates, duration, approver, status; accrual, balance, time-off-in-lieu, adjustment; leave type, dates, status, return plan; event, device, job card, time zone, source; clock in, clock out, pair state, duplicate key; hours, work order, approver, status; rule, effective date, premium, quantity; rest interval, weekly hours, limit source, decision; requested hours, quota, used, approver; call time, travel, work, rest effect; original, correction, reason, accepted version; person, work order, category, acknowledgment; purpose, location, retention, access, alternative; role, action, depot population, delegation; interface, device, work-order system, release; person, balance, open requests, history; outage, job card route, authority, test date; accepted time, rest breaches, corrections.

**Simulation:** act as Vikram Desai; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OW-HR08-DC-KPI01:** Approved-time reconciliation = time records approved and accepted by payroll by cutoff / records due; pair with open rest exceptions and unresolved disputes. Baseline and target are not set.

**Trace:** OW-HR08-CAP01 → OW-HR08-VS01 → OW-HR08-DC-REQ01/02 → OW-HR08-ADR01 → OW-HR08-DC-EXP01 → OW-HR08-DC-T01 → OW-HR08-DC-KPI01. **OW-HR08-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/03-HR08-IND-industrials/0-The-Origin-Story/sprint/industrials-hr08-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR08 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/time-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr08-time-absence.md) · [matching Notion HR08 page](https://app.notion.com/p/7ca6ee9db393464ab321a7103c35fd6e).
