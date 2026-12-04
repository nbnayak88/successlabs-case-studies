# ODG-HR08 — Workforce time and operations

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — ODG-HR08

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR08) and adapted to Consumer Staples; people, records and amounts are fictional. **Enterprise sponsors:** ODG-P06, ODG-P09, ODG-P10. **Master anchors:** ODG-M03, ODG-M11, ODG-M18, ODG-M19. **Lead:** Nandita Sen.

**Teaching profile:** OmniDaily Consumer Goods Ltd · 84,000 employees (fictional) · 57 countries.

### A — Understand (master 01–04)
**Mission:** **Keep people rested, record time as it was worked and make every result explainable.**
OmniDaily Consumer Goods employs 84,000 people across 57 countries, with 78 factories and co-packing facilities and 112 distribution centres making food, beverage, home-care and personal-care products.

**Incident:** A synthetic overnight factory shift shows a start but no end. A replacement is suggested without task evidence, and a corrected event arrives after payroll input was submitted.

**Personas and proposed decision rights:**
- **ODG-HR08-P01 — Nandita Sen, Global Workforce Time Product Director:** Policy, architecture, integration, adoption and value. Same name as enterprise persona ODG-P06. Proposed domain design owner; sponsor approves funding.
- **ODG-HR08-P02 — Marta Kowalski, Shift Production Supervisor:** Line cover without unverified shortcuts. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **ODG-HR08-P03 — Joseph Mwangi, Production Line Operator:** Hours and premiums recorded correctly and fairly. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **ODG-HR08-P04 — Isabelle Martin, Labour Relations and Privacy Counsel:** No excessive tracking and no unlawful override. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **ODG-HR08-P05 — Rahul Iyer, Payroll Integration Lead:** Approved, complete and reconciled time inputs. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Using scheduled hours closes the record fast and states something nobody verified. Automatic substitution fills the post and may assign someone not ready.

**Discovery questions:** What was actually worked on the night shift? Is the replacement ready for the task? How do co-packing and agency workers differ? What happens to a late correction? What may an agent suggest, and what only a person decides?

**Today:** Line terminals and paper logs disagree; Three-shift rotations are kept locally; Replacement lists ignore training status; Seasonal peaks stretch approvals; Distribution centres code time differently; Late changes overwrite earlier files.

**Options:** keep local time systems under control; move to one global rule model; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**ODG-HR08-CAP01 capability group:** scheduling; capture and pairing; absence and balances; rest exception control; valuation; payroll handoff; worker explanation.

**ODG-HR08-VS01 value stream:** Plan → capture → validate → assess rest → approve → value → hand over → reconcile → explain.

**Information objects:** work schedule; shift; time event; absence request; time account; rest exception; valuation result; payroll batch and acknowledgment. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment data; scheduling plans work; SAP SuccessFactors Time Tracking and Time Off record, approve and value time; operations and safety decide rest exceptions; payroll consumes approved results. Subscription and country coverage must be verified. This is a proposed design, not a configured tenant.

**ODG-HR08-ADR01 (proposed):** Keep the raw event, seek worker and supervisor evidence, and approve time, staffing readiness and the payroll change separately.

### D — Transformation (master 13–16)
**ODG-HR08-DC-REQ01:** every time record has one identity, keeps its original and has a status backed by evidence. **ODG-HR08-DC-REQ02:** a missing, unpaired, rejected or unknown item stays visible to an accountable owner and is never inferred from the roster.

**ODG-HR08-DC-EXP01 — delivery experiment:** with synthetic data, run one full shift cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; safety, payroll, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Missing Cross-Midnight Event:** Only the start event is present for a night shift.
- **Replacement Readiness:** A roster algorithm picks someone with no current task evidence.
- **Late Correction:** Corrected time arrives after payroll accepted the previous version.

**ODG-HR08-DC-T01 test portfolio:** Missing Cross-Midnight Event; Replacement Readiness; cross-midnight shift; duplicate event; backdated correction; payroll rejection. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Hours at stake | Expected handling |
|---|---|---|---|
| ODG-HR08-R01 | Missing Cross-Midnight Event | 8 | Keep the original, hold the unknown part and trace it |
| ODG-HR08-R02 | Replacement Readiness | 12 | Named decision before any assignment or valuation |
| ODG-HR08-R03 | Duplicate event after reconnection | 8 | Count once by event key |
| ODG-HR08-R04 | Rejected record at payroll handoff | 4 | Owner assigned before cutoff |
| ODG-HR08-R05 | Clean shift, comparison case | 8 | Proceed through normal approval and valuation |

**Design areas to test:** working time, rest, readiness, correction, purpose; site type, shift system, country, agreement, wave; person, job, line, time profile, validity; time type, account, allowance, eligibility; calendar, three-shift rotation, validity; shift, line, training, hygiene status, availability; old shift, new shift, reason, approver, notice; type, dates, duration, approver, status; accrual, balance, carry-over, adjustment; leave type, dates, status, return checks; event, line terminal, handheld, time zone; clock in, clock out, pair state, duplicate key; hours, allowance, approver, status; rule, effective date, premium, quantity; rest interval, hours worked, limit source, decision; requested hours, quota, used, approver; standby, call time, work, rest effect; original, correction, evidence, accepted version; person, line cost, category, acknowledgment; purpose, location, retention, access, alternative; role, action, plant population, delegation; interface, terminal, production system, release; balance, rotations, open corrections, history; outage, paper log, authority, re-entry test; accepted time, exceptions, late corrections.

**Simulation:** act as Nandita Sen; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**ODG-HR08-DC-KPI01:** Approved-time reconciliation = time records approved and accepted by payroll by cutoff / records due; pair with open rest exceptions and unresolved disputes. Baseline and target are not set.

**Trace:** ODG-HR08-CAP01 → ODG-HR08-VS01 → ODG-HR08-DC-REQ01/02 → ODG-HR08-ADR01 → ODG-HR08-DC-EXP01 → ODG-HR08-DC-T01 → ODG-HR08-DC-KPI01. **ODG-HR08-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/05-HR08-CS-consumer-staples/0-The-Origin-Story/sprint/consumer-staples-hr08-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR08 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/time-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr08-time-absence.md) · [matching Notion HR08 page](https://app.notion.com/p/3d0ce6de608981719dd9d9a3c5bdaf58).
