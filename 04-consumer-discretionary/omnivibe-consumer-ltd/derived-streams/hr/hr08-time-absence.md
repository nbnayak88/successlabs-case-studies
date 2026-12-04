# OVC-HR08 — Workforce time and operations

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OVC-HR08

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR08) and adapted to Consumer Discretionary; people, records and amounts are fictional. **Enterprise sponsors:** OVC-P04, OVC-P05, OVC-P08, OVC-P09, OVC-P10, OVC-P16. **Master anchors:** OVC-M03, OVC-M09, OVC-M10, OVC-M15, OVC-M18. **Lead:** Aditya Rao.

**Teaching profile:** OmniVibe Consumer Ltd · 72,000 employees (fictional) · 48 countries.

### A — Understand (master 01–04)
**Mission:** **Keep people rested, record time as it was worked and make every result explainable.**
OmniVibe Consumer has 72,000 employees across 48 countries, with owned and franchise stores, e-commerce sites, distribution centres and micro-fulfilment locations. Franchise employer authority is still unresolved.

**Incident:** During an evening promotion an associate’s exit event is missing after midnight, the device and store time zones differ and the replacement plan ignored a colleague’s approved absence.

**Personas and proposed decision rights:**
- **OVC-HR08-P01 — Aditya Rao, Global Workforce Time Product Director:** Policy, architecture, integration, adoption and value. Name taken from the sprint or added for this synthetic case. Proposed domain design owner; sponsor approves funding.
- **OVC-HR08-P02 — Oliver Brooks, Store Operations Director:** Cover for trading peaks without unfair shortcuts. Same name as enterprise persona OVC-P06. Domain counterpart; validate authority during discovery.
- **OVC-HR08-P03 — Nikhil Das, Store Associate and Workforce Representative:** Hours recorded correctly, predictable shifts and a way to challenge. Same name as enterprise persona OVC-P16. Domain counterpart; validate authority during discovery.
- **OVC-HR08-P04 — Camille Laurent, Labour Relations and Privacy Counsel:** No excessive tracking and no unlawful override. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OVC-HR08-P05 — Nadia Rahman, Payroll Integration Lead:** Approved, complete and reconciled time inputs. Same name as enterprise persona OVC-P05. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Copying the roster is quick and can pay the wrong hours. Holding the whole team delays everyone for one record.

**Discovery questions:** What did the associate actually work? Which time zone governs the shift? Who is the employer for franchise staff? Is the replacement qualified and free? What may an agent suggest, and what only a person approves?

**Today:** Store tills and clocks disagree; Rosters ignore approved absence; Franchise stores use other tools; Seasonal staff are onboarded late; Managers edit hours by message; Corrections arrive after the payroll file.

**Options:** keep local time systems under control; move to one global rule model; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OVC-HR08-CAP01 capability group:** scheduling; capture and pairing; absence and balances; rest exception control; valuation; payroll handoff; worker explanation.

**OVC-HR08-VS01 value stream:** Plan → capture → validate → assess rest → approve → value → hand over → reconcile → explain.

**Information objects:** work schedule; shift; time event; absence request; time account; rest exception; valuation result; payroll batch and acknowledgment. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment data; scheduling plans work; SAP SuccessFactors Time Tracking and Time Off record, approve and value time; operations and safety decide rest exceptions; payroll consumes approved results. Subscription and country coverage must be verified. This is a proposed design, not a configured tenant.

**OVC-HR08-ADR01 (proposed):** Investigate the affected record with the worker, and handle coverage and any later payroll change as separate decisions.

### D — Transformation (master 13–16)
**OVC-HR08-DC-REQ01:** every time record has one identity, keeps its original and has a status backed by evidence. **OVC-HR08-DC-REQ02:** a missing, unpaired, rejected or unknown item stays visible to an accountable owner and is never inferred from the roster.

**OVC-HR08-DC-EXP01 — delivery experiment:** with synthetic data, run one full shift cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; safety, payroll, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Cross-Midnight Missing Event:** The exit is absent and the device and store time zones differ.
- **Absence and Service Cover:** The roster assigns an absent associate and suggests a replacement with unverified role readiness.
- **Correction After Submission:** Corrected time arrives after payroll input has been accepted.

**OVC-HR08-DC-T01 test portfolio:** Cross-Midnight Missing Event; Absence and Service Cover; cross-midnight shift; duplicate event; backdated correction; payroll rejection. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Hours at stake | Expected handling |
|---|---|---|---|
| OVC-HR08-R01 | Cross-Midnight Missing Event | 8 | Keep the original, hold the unknown part and trace it |
| OVC-HR08-R02 | Absence and Service Cover | 12 | Named decision before any assignment or valuation |
| OVC-HR08-R03 | Duplicate event after reconnection | 8 | Count once by event key |
| OVC-HR08-R04 | Rejected record at payroll handoff | 4 | Owner assigned before cutoff |
| OVC-HR08-R05 | Clean shift, comparison case | 8 | Proceed through normal approval and valuation |

**Design areas to test:** working time, rest, predictability, correction, purpose; brand, store type, country, franchise status, wave; person, job, store, time profile, validity; time type, account, premium code, eligibility; calendar, trading hours, public holiday, time zone; shift, role, key-holder status, availability; old shift, new shift, requester, approver, notice; type, dates, duration, approver, status; accrual, balance, carry-over, pro-rata; leave type, dates, status, return plan; event, device, till time, time zone, source; clock in, clock out, pair state, duplicate key; hours, attestation, approver, status; rule, effective date, premium, quantity; rest interval, close-open gap, limit source, decision; requested hours, quota, used, approver; on-call, call time, travel, work; original, correction, reason, impact, status; person, store, category, acknowledgment; purpose, location, retention, access, alternative; role, action, store population, delegation; interface, point-of-sale, device, release; balance, schedules, open swaps, history; outage, paper sign-in, authority, re-entry; accepted time, edits, short-rest flags, disputes.

**Simulation:** act as Aditya Rao; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OVC-HR08-DC-KPI01:** Approved-time reconciliation = time records approved and accepted by payroll by cutoff / records due; pair with open rest exceptions and unresolved disputes. Baseline and target are not set.

**Trace:** OVC-HR08-CAP01 → OVC-HR08-VS01 → OVC-HR08-DC-REQ01/02 → OVC-HR08-ADR01 → OVC-HR08-DC-EXP01 → OVC-HR08-DC-T01 → OVC-HR08-DC-KPI01. **OVC-HR08-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/04-HR08-CD-consumer-discretionary/0-The-Origin-Story/sprint/consumer-discretionary-hr08-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR08 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/time-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr08-time-absence.md) · [matching Notion HR08 page](https://app.notion.com/p/3d0ce6de60898194888ad5a90ac9736c).
