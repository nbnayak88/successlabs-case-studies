# OMF-HR08 — Workforce time and operations

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OMF-HR08

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR08) and adapted to Materials; people, records and amounts are fictional. **Enterprise sponsors:** OMF-P05, OMF-P16. **Master anchors:** OMF-M03, OMF-M11, OMF-M18, OMF-M19. **Lead:** Arjun Mehta.

**Teaching profile:** OmniForge Materials Ltd · 46,000 employees plus contractors (fictional) · 31 countries.

### A — Understand (master 01–04)
**Mission:** **Keep people rested, record time as it was worked and make every result explainable.**
OmniForge Materials runs cement plants, quarries and production sites with 46,000 employees plus contractors. Time arrives from dusty site terminals, paper handovers, supervisors and local systems.

**Incident:** After a terminal outage one night-shift clock-out is missing, another operator has reported an absence, and the proposed replacement for the next kiln-control shift has no complete rest evidence.

**Personas and proposed decision rights:**
- **OMF-HR08-P01 — Arjun Mehta, Global Workforce Time Product Director:** Policy, architecture, integration, adoption and value. Same name as enterprise persona OMF-P05. Proposed domain design owner; sponsor approves funding.
- **OMF-HR08-P02 — Nikhil Sen, Kiln Shift Supervisor:** Cover for continuous process posts without unsafe shortcuts. Same name as enterprise persona OMF-P16. Domain counterpart; validate authority during discovery.
- **OMF-HR08-P03 — Ramesh Pillai, Kiln-Control Operator:** Hours recorded correctly, rest protected and a way to correct without a phone. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OMF-HR08-P04 — Ingrid Larsen, Labour Relations and Privacy Counsel:** No excessive tracking and no unlawful override. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OMF-HR08-P05 — Luis Ortega, Payroll Integration Lead:** Approved, complete and reconciled time inputs. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Filling the gap from the roster keeps the plant moving and can invent hours or assign an unrested person. Holding everything protects evidence and strains continuity.

**Discovery questions:** Who may correct an uncertain time record? Is the replacement rested and authorised for the kiln post? How do contractors differ from employees? What works when a terminal is down? What may an agent prepare, and what must a person decide?

**Today:** Dusty terminals lose events; Paper handovers sit outside the system; Rosters show names without rest evidence; Contractor time arrives separately; Corrections depend on a personal phone; Premiums are keyed after the period closes.

**Options:** keep local time systems under control; move to one global rule model; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OMF-HR08-CAP01 capability group:** scheduling; capture and pairing; absence and balances; rest exception control; valuation; payroll handoff; worker explanation.

**OMF-HR08-VS01 value stream:** Plan → capture → validate → assess rest → approve → value → hand over → reconcile → explain.

**Information objects:** work schedule; shift; time event; absence request; time account; rest exception; valuation result; payroll batch and acknowledgment. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment data; scheduling plans work; SAP SuccessFactors Time Tracking and Time Off record, approve and value time; operations and safety decide rest exceptions; payroll consumes approved results. Subscription and country coverage must be verified. This is a proposed design, not a configured tenant.

**OMF-HR08-ADR01 (proposed):** Treat the time correction and the staffing release as two decisions with separate evidence, approvers and fallback.

### D — Transformation (master 13–16)
**OMF-HR08-DC-REQ01:** every time record has one identity, keeps its original and has a status backed by evidence. **OMF-HR08-DC-REQ02:** a missing, unpaired, rejected or unknown item stays visible to an accountable owner and is never inferred from the roster.

**OMF-HR08-DC-EXP01 — delivery experiment:** with synthetic data, run one full shift cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; safety, payroll, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Lost Clock-Out:** A terminal outage loses a clock-out. The roster shows 06:00 and the supervisor wants to copy it into worked time.
- **Coverage Is Not Readiness:** A replacement for the kiln post is free on the roster but the rest evidence is unknown and the shift starts soon.
- **Correction After Acceptance:** Payroll has accepted revision one, new evidence changes the hours and the second submission times out.

**OMF-HR08-DC-T01 test portfolio:** The Lost Clock-Out; Coverage Is Not Readiness; cross-midnight shift; duplicate event; backdated correction; payroll rejection. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Hours at stake | Expected handling |
|---|---|---|---|
| OMF-HR08-R01 | The Lost Clock-Out | 8 | Keep the original, hold the unknown part and trace it |
| OMF-HR08-R02 | Coverage Is Not Readiness | 12 | Named decision before any assignment or valuation |
| OMF-HR08-R03 | Duplicate event after reconnection | 8 | Count once by event key |
| OMF-HR08-R04 | Rejected record at payroll handoff | 4 | Owner assigned before cutoff |
| OMF-HR08-R05 | Clean shift, comparison case | 8 | Proceed through normal approval and valuation |

**Design areas to test:** working time, rest, correction, continuity, purpose; site, pattern, country, agreement, wave; person, worker type, assignment, location, validity; time type, account, unit, eligibility; calendar, rotation, shift allocation date, validity; post, crew, task authorisation, certificate, availability; old shift, new shift, reason, approver, notice; type, dates, duration, approver, status; accrual, balance, carry-over, adjustment; leave type, dates, status, return checks; event ID, terminal, occurrence time, receipt time; clock in, clock out, pair state, retry key; hours, category, approver, status; rule version, category, unit, quantity; rest evidence, hours, limit source, decision; requested hours, quota, used, approver; call time, travel, work, rest effect; original, correction, evidence, reason, impact; batch ID, record ID, category, quantity, acknowledgment; purpose, location, access, retention, alternative; role, action, site population, delegation; terminal, interface, certificate, release; balance, schedules, open corrections, history; outage, controlled record, author, re-entry test; accepted records, unresolved exceptions, disputes.

**Simulation:** act as Arjun Mehta; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OMF-HR08-DC-KPI01:** Approved-time reconciliation = time records approved and accepted by payroll by cutoff / records due; pair with open rest exceptions and unresolved disputes. Baseline and target are not set.

**Trace:** OMF-HR08-CAP01 → OMF-HR08-VS01 → OMF-HR08-DC-REQ01/02 → OMF-HR08-ADR01 → OMF-HR08-DC-EXP01 → OMF-HR08-DC-T01 → OMF-HR08-DC-KPI01. **OMF-HR08-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/02-HR08-MAT-materials/0-The-Origin-Story/sprint/materials-workforce-time-operations-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR08 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/time-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr08-time-absence.md) · [matching Notion HR08 page](https://app.notion.com/p/c4b5f6a385254866b260348419f296a8).
