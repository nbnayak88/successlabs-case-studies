# OHS-HR08 — Workforce time and operations

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OHS-HR08

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR08) and adapted to Health Care; people, records and amounts are fictional. **Enterprise sponsors:** OHS-P03, OHS-P06, OHS-P07. **Master anchors:** OHS-M03, OHS-M11, OHS-M18, OHS-M19. **Lead:** Dr. Arjun Mehta.

**Teaching profile:** OmniHealth Systems Ltd · 126,000 employees (fictional) · 19 countries.

### A — Understand (master 01–04)
**Mission:** **Keep people rested, record time as it was worked and make every result explainable.**
OmniHealth Systems runs 86 hospitals, 440 clinics and 670 diagnostic centres in 19 countries with 126,000 staff, alongside pharmacy, digital health, research and corporate teams.

**Incident:** The roster shows cover from 22:00 to 06:00 but only an entry event exists. The time feed was unavailable overnight and a proposed replacement appears free without current readiness or rest evidence.

**Personas and proposed decision rights:**
- **OHS-HR08-P01 — Dr. Arjun Mehta, Global Workforce Time Product Director:** Policy, architecture, integration, adoption and value. Same name as enterprise persona OHS-P04. Proposed domain design owner; sponsor approves funding.
- **OHS-HR08-P02 — Dr. Amina Okafor, Nursing and Care Coordination Director:** Accountable cover without unsafe shortcuts. Same name as enterprise persona OHS-P07. Domain counterpart; validate authority during discovery.
- **OHS-HR08-P03 — Samira Khan, Night-Shift Nurse:** Rest protected, on-call paid and a correction route outside office hours. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OHS-HR08-P04 — Hannelore Fuchs, Labour Relations and Privacy Counsel:** No excessive tracking and no unlawful override. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OHS-HR08-P05 — Rebecca Stein, Payroll Integration Lead:** Approved, complete and reconciled time inputs. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Inventing the exit or releasing the replacement looks helpful and can harm pay, safety and trust. Waiting leaves a coverage gap.

**Discovery questions:** Who confirms what was actually worked? Who may release a replacement? Which local rules apply to rest and on-call? How is a correction sent after payroll received it? What may an agent propose, and what only a person decides?

**Today:** Several clinical rostering tools; On-call agreed by phone in some units; Time feeds fail without warning; Bank and agency staff sit apart; Rest rules differ by country and profession; Corrections wait for desk hours staff do not have.

**Options:** keep local time systems under control; move to one global rule model; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OHS-HR08-CAP01 capability group:** scheduling; capture and pairing; absence and balances; rest exception control; valuation; payroll handoff; worker explanation.

**OHS-HR08-VS01 value stream:** Plan → capture → validate → assess rest → approve → value → hand over → reconcile → explain.

**Information objects:** work schedule; shift; time event; absence request; time account; rest exception; valuation result; payroll batch and acknowledgment. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment data; scheduling plans work; SAP SuccessFactors Time Tracking and Time Off record, approve and value time; operations and safety decide rest exceptions; payroll consumes approved results. Subscription and country coverage must be verified. This is a proposed design, not a configured tenant.

**OHS-HR08-ADR01 (proposed):** Correct time with worker input and preserved events, and send the coverage gap to the designated operational authority under its contingency.

### D — Transformation (master 13–16)
**OHS-HR08-DC-REQ01:** every time record has one identity, keeps its original and has a status backed by evidence. **OHS-HR08-DC-REQ02:** a missing, unpaired, rejected or unknown item stays visible to an accountable owner and is never inferred from the roster.

**OHS-HR08-DC-EXP01 — delivery experiment:** with synthetic data, run one full shift cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; safety, payroll, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Cross-Midnight Gap:** An entry exists on one date and the exit is missing after midnight.
- **Available but Not Ready:** The replacement’s calendar is clear while readiness and rest evidence are missing.
- **Correction After Submission:** Approved time changes after payroll received the earlier input.

**OHS-HR08-DC-T01 test portfolio:** Cross-Midnight Gap; Available but Not Ready; cross-midnight shift; duplicate event; backdated correction; payroll rejection. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Hours at stake | Expected handling |
|---|---|---|---|
| OHS-HR08-R01 | Cross-Midnight Gap | 8 | Keep the original, hold the unknown part and trace it |
| OHS-HR08-R02 | Available but Not Ready | 12 | Named decision before any assignment or valuation |
| OHS-HR08-R03 | Duplicate event after reconnection | 8 | Count once by event key |
| OHS-HR08-R04 | Rejected record at payroll handoff | 4 | Owner assigned before cutoff |
| OHS-HR08-R05 | Clean shift, comparison case | 8 | Proceed through normal approval and valuation |

**Design areas to test:** working time, rest, on-call, correction, purpose; facility type, profession, country, agreement, wave; person, profession, unit, time profile, validity; time type, account, on-call code, eligibility; calendar, rotation, long shift, time zone; shift, competence, licence status, availability; old shift, new shift, reason, approver; type, dates, duration, approver, status; accrual, balance, compensatory rest, adjustment; leave type, dates, status, return plan; event, device, unit, time zone, source; clock in, clock out, pair state, duplicate key; hours, on-call record, approver, status; rule, effective date, premium, quantity; rest interval, consecutive nights, limit source, decision; requested hours, quota, used, approver; standby, call time, travel, work, rest effect; original, correction, reason, impact, status; person, unit cost, category, acknowledgment; purpose, minimisation, retention, access; role, action, unit population, delegation; interface, clinical roster, device, release; person, balances, owed rest, history; outage, paper sheet, authority, re-entry test; accepted time, short rest, missed on-call, disputes.

**Simulation:** act as Dr. Arjun Mehta; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OHS-HR08-DC-KPI01:** Approved-time reconciliation = time records approved and accepted by payroll by cutoff / records due; pair with open rest exceptions and unresolved disputes. Baseline and target are not set.

**Trace:** OHS-HR08-CAP01 → OHS-HR08-VS01 → OHS-HR08-DC-REQ01/02 → OHS-HR08-ADR01 → OHS-HR08-DC-EXP01 → OHS-HR08-DC-T01 → OHS-HR08-DC-KPI01. **OHS-HR08-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/06-HR08-HC-health-care/0-The-Origin-Story/sprint/health-care-workforce-time-operations-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR08 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/time-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr08-time-absence.md) · [matching Notion HR08 page](https://app.notion.com/p/3d0ce6de6089810f9fe4c81aa957060a).
