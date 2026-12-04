# OGU-HR08 — Workforce time and operations

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OGU-HR08

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR08) and adapted to Utilities; people, records and amounts are fictional. **Enterprise sponsors:** OGU-P04, OGU-P07, OGU-P08. **Master anchors:** OGU-M03, OGU-M09, OGU-M11, OGU-M18. **Lead:** Arjun Mehta.

**Teaching profile:** OmniGrid Utilities Ltd · 38,000 employees (fictional) · 17 countries.

### A — Understand (master 01–04)
**Mission:** **Keep people rested, record time as it was worked and make every result explainable.**
OmniGrid Utilities employs 38,000 people in 17 countries across generation, networks, retail energy and water services.

**Incident:** A technician’s record starts before midnight and has no end. Another call-out arrives, and the schedule looks available only because the first job is incomplete.

**Personas and proposed decision rights:**
- **OGU-HR08-P01 — Arjun Mehta, Global Workforce Time Product Director:** Policy, architecture, integration, adoption and value. Same name as enterprise persona OGU-P04. Proposed domain design owner; sponsor approves funding.
- **OGU-HR08-P02 — Marcus Okoro, Outage and Field Services Director:** Crews available for restoration without unsafe release. Same name as enterprise persona OGU-P08. Domain counterpart; validate authority during discovery.
- **OGU-HR08-P03 — Deepa Krishnan, Field Technician:** Call-out and travel paid, rest protected and corrections heard. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OGU-HR08-P04 — Annika Sjoberg, Labour Relations and Privacy Counsel:** No excessive tracking and no unlawful override. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OGU-HR08-P05 — Rafael Santos, Payroll Integration Lead:** Approved, complete and reconciled time inputs. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Inferring a standard end time frees the technician on screen and may hide fatigue. A manager-approved record can still fail the operational fatigue rule.

**Discovery questions:** Is a blank end time rest? Who may release the technician for the next call-out? What supports the corrected hours? How is an amendment reconciled with payroll? What may an agent flag, and what only a person decides?

**Today:** Dispatch and time systems disagree; Call-outs are logged on paper in the field; Rest is checked after the event; Storm work overwhelms approvals; Standby rules differ by region; Late amendments are assumed to update themselves.

**Options:** keep local time systems under control; move to one global rule model; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OGU-HR08-CAP01 capability group:** scheduling; capture and pairing; absence and balances; rest exception control; valuation; payroll handoff; worker explanation.

**OGU-HR08-VS01 value stream:** Plan → capture → validate → assess rest → approve → value → hand over → reconcile → explain.

**Information objects:** work schedule; shift; time event; absence request; time account; rest exception; valuation result; payroll batch and acknowledgment. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment data; scheduling plans work; SAP SuccessFactors Time Tracking and Time Off record, approve and value time; operations and safety decide rest exceptions; payroll consumes approved results. Subscription and country coverage must be verified. This is a proposed design, not a configured tenant.

**OGU-HR08-ADR01 (proposed):** Hold the uncertain assignment, obtain an attributable correction and keep time approval separate from operational fitness.

### D — Transformation (master 13–16)
**OGU-HR08-DC-REQ01:** every time record has one identity, keeps its original and has a status backed by evidence. **OGU-HR08-DC-REQ02:** a missing, unpaired, rejected or unknown item stays visible to an accountable owner and is never inferred from the roster.

**OGU-HR08-DC-EXP01 — delivery experiment:** with synthetic data, run one full shift cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; safety, payroll, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Missing End Across Midnight:** A field record has no end event and the date has changed.
- **Next Call-Out, Rest Uncertain:** A new call-out arrives and no fatigue evidence exists for the technician.
- **Correction After Payroll Receipt:** An amendment follows a time input that payroll already received.

**OGU-HR08-DC-T01 test portfolio:** Missing End Across Midnight; Next Call-Out, Rest Uncertain; cross-midnight shift; duplicate event; backdated correction; payroll rejection. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Hours at stake | Expected handling |
|---|---|---|---|
| OGU-HR08-R01 | Missing End Across Midnight | 8 | Keep the original, hold the unknown part and trace it |
| OGU-HR08-R02 | Next Call-Out, Rest Uncertain | 12 | Named decision before any assignment or valuation |
| OGU-HR08-R03 | Duplicate event after reconnection | 8 | Count once by event key |
| OGU-HR08-R04 | Rejected record at payroll handoff | 4 | Owner assigned before cutoff |
| OGU-HR08-R05 | Clean shift, comparison case | 8 | Proceed through normal approval and valuation |

**Design areas to test:** working time, rest, storm exceptions, correction, purpose; service line, region, agreement, wave; person, job, depot, time profile, validity; time type, standby, storm code, eligibility; calendar, rotation, control-room pattern, time zone; shift, switching authorisation, certificate, availability; old shift, new shift, reason, approver; type, dates, duration, approver, status; accrual, balance, compensatory rest, adjustment; leave type, dates, status, return plan; event, mobile, vehicle, offline buffer, time zone; start, end, pair state, duplicate key; hours, work order, approver, status; rule, effective date, premium, quantity; rest interval, continuous hours, limit source, decision; requested hours, quota, used, approver; standby, call time, travel, work, rest effect; original, correction, support, version; person, work order, category, acknowledgment; purpose, location, retention, access, alternative; role, action, region population, delegation; interface, dispatch, operational boundary, release; balance, standby rotas, history; outage, paper log, authority, re-entry test; accepted time, short rest, open records, disputes.

**Simulation:** act as Arjun Mehta; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OGU-HR08-DC-KPI01:** Approved-time reconciliation = time records approved and accepted by payroll by cutoff / records due; pair with open rest exceptions and unresolved disputes. Baseline and target are not set.

**Trace:** OGU-HR08-CAP01 → OGU-HR08-VS01 → OGU-HR08-DC-REQ01/02 → OGU-HR08-ADR01 → OGU-HR08-DC-EXP01 → OGU-HR08-DC-T01 → OGU-HR08-DC-KPI01. **OGU-HR08-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/10-HR08-UT-utilities/0-The-Origin-Story/sprint/utilities-hr08-origin-story.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR08 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/time-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr08-time-absence.md) · [matching Notion HR08 page](https://app.notion.com/p/3d0ce6de60898102b04cc5f90cf6208c).
