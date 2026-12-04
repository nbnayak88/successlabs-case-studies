# OSP-HR08 — Workforce time and operations

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OSP-HR08

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR08) and adapted to Real Estate; people, records and amounts are fictional. **Enterprise sponsors:** OSP-P06, OSP-P07, OSP-P14. **Master anchors:** OSP-M03, OSP-M10, OSP-M11, OSP-M18. **Lead:** Nadia Fernandes.

**Teaching profile:** OmniSpace Real Estate Ltd · 19,000 employees (fictional) · 24 countries.

### A — Understand (master 01–04)
**Mission:** **Keep people rested, record time as it was worked and make every result explainable.**
OmniSpace is a fictional real estate group with 19,000 employees in 24 countries, running properties, facilities, development and investment services.

**Incident:** Connectivity fails at the end of a cross-midnight facilities shift at an occupied property. The end punch is missing and an absence creates a cover gap.

**Personas and proposed decision rights:**
- **OSP-HR08-P01 — Nadia Fernandes, Global Workforce Time Product Director:** Policy, architecture, integration, adoption and value. Same name as enterprise persona OSP-P06. Proposed domain design owner; sponsor approves funding.
- **OSP-HR08-P02 — Maya Patel, Property Operations Director:** Safe cover at occupied properties without copied records. Same name as enterprise persona OSP-P03. Domain counterpart; validate authority during discovery.
- **OSP-HR08-P03 — Carlos Vega, Facilities Technician:** Worked time paid correctly and a dispute route without a personal device. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OSP-HR08-P04 — Heidi Brandt, Labour Relations and Privacy Counsel:** No excessive tracking and no unlawful override. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OSP-HR08-P05 — Imran Siddiqui, Payroll Integration Lead:** Approved, complete and reconciled time inputs. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Copying the planned shift or paying zero is quick, and either may be wrong. A manual workflow is slower and more honest.

**Discovery questions:** What evidence supports the worked time? Is the suggested cover qualified for the task? Which regional leave and hours rules apply? How is a correction sent after transmission? What may an agent suggest, and what only a person approves?

**Today:** Paper timesheets at many sites; Field visits recorded after the fact; Regional leave rules kept locally; Poor visibility of who is scheduled where; Biometrics assumed to prevent all errors; Late corrections overwrite earlier files.

**Options:** keep local time systems under control; move to one global rule model; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OSP-HR08-CAP01 capability group:** scheduling; capture and pairing; absence and balances; rest exception control; valuation; payroll handoff; worker explanation.

**OSP-HR08-VS01 value stream:** Plan → capture → validate → assess rest → approve → value → hand over → reconcile → explain.

**Information objects:** work schedule; shift; time event; absence request; time account; rest exception; valuation result; payroll batch and acknowledgment. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment data; scheduling plans work; SAP SuccessFactors Time Tracking and Time Off record, approve and value time; operations and safety decide rest exceptions; payroll consumes approved results. Subscription and country coverage must be verified. This is a proposed design, not a configured tenant.

**OSP-HR08-ADR01 (proposed):** Investigate the exception, and approve time correction, payroll transmission and safe cover separately, with a way for the worker to dispute.

### D — Transformation (master 13–16)
**OSP-HR08-DC-REQ01:** every time record has one identity, keeps its original and has a status backed by evidence. **OSP-HR08-DC-REQ02:** a missing, unpaired, rejected or unknown item stays visible to an accountable owner and is never inferred from the roster.

**OSP-HR08-DC-EXP01 — delivery experiment:** with synthetic data, run one full shift cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; safety, payroll, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Missing End Punch:** A cross-midnight shift has no end event.
- **Unready Replacement:** An absence creates a gap and the suggested cover lacks authorisation.
- **Correction After Transmission:** A time correction follows payroll submission.

**OSP-HR08-DC-T01 test portfolio:** Missing End Punch; Unready Replacement; cross-midnight shift; duplicate event; backdated correction; payroll rejection. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Hours at stake | Expected handling |
|---|---|---|---|
| OSP-HR08-R01 | Missing End Punch | 8 | Keep the original, hold the unknown part and trace it |
| OSP-HR08-R02 | Unready Replacement | 12 | Named decision before any assignment or valuation |
| OSP-HR08-R03 | Duplicate event after reconnection | 8 | Count once by event key |
| OSP-HR08-R04 | Rejected record at payroll handoff | 4 | Owner assigned before cutoff |
| OSP-HR08-R05 | Clean shift, comparison case | 8 | Proceed through normal approval and valuation |

**Design areas to test:** working time, rest, lone working, correction, purpose; site type, region, country, agreement, wave; person, job, property, time profile, validity; time type, account, allowance, eligibility; calendar, regional holiday, shift, time zone; shift, trade qualification, site induction, availability; old shift, new shift, reason, approver; type, dates, duration, approver, status; accrual, balance, regional rule, adjustment; leave type, dates, status, return plan; event, reader, mobile, time zone, source; clock in, clock out, pair state, duplicate key; hours, property, approver, status; rule, effective date, premium, quantity; rest interval, hours worked, limit source, decision; requested hours, quota, used, approver; standby, call time, travel, work, rest effect; original, correction, reason, impact; person, property cost, category, acknowledgment; purpose, location, retention, access, alternative; role, action, property population, delegation; interface, reader, facility system, release; balance, paper history, open requests; outage, signed sheet, authority, re-entry; accepted time, copied values, corrections, disputes.

**Simulation:** act as Nadia Fernandes; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OSP-HR08-DC-KPI01:** Approved-time reconciliation = time records approved and accepted by payroll by cutoff / records due; pair with open rest exceptions and unresolved disputes. Baseline and target are not set.

**Trace:** OSP-HR08-CAP01 → OSP-HR08-VS01 → OSP-HR08-DC-REQ01/02 → OSP-HR08-ADR01 → OSP-HR08-DC-EXP01 → OSP-HR08-DC-T01 → OSP-HR08-DC-KPI01. **OSP-HR08-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/11-HR08-RE-real-estate/0-The-Origin-Story/sprint/real-estate-workforce-time-operations-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR08 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/time-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr08-time-absence.md) · [matching Notion HR08 page](https://app.notion.com/p/3cdce6de608981039121dd8bb966ecf3).
