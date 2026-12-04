# OCF-HR08 — Workforce time and operations

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OCF-HR08

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR08) and adapted to Financials; people, records and amounts are fictional. **Enterprise sponsors:** OCF-P05, OCF-P07. **Master anchors:** OCF-M03, OCF-M10, OCF-M11, OCF-M18. **Lead:** Nadia Fernandes.

**Teaching profile:** OmniCapital Financial Group Ltd · 32 countries (fictional) · Banking, insurance, wealth, payments and markets.

### A — Understand (master 01–04)
**Mission:** **Keep people rested, record time as it was worked and make every result explainable.**
OmniCapital Financial Group spans banking, insurance, wealth, payments and markets across 32 countries. Its source records disagree on headcount, so none is stated here.

**Incident:** During a synthetic overnight cyber incident, work continued past midnight, the exit event is missing and the proposed replacement for sensitive duties has no confirmed role readiness.

**Personas and proposed decision rights:**
- **OCF-HR08-P01 — Nadia Fernandes, Global Workforce Time Product Director:** Policy, architecture, integration, adoption and value. Same name as enterprise persona OCF-P07. Proposed domain design owner; sponsor approves funding.
- **OCF-HR08-P02 — Omar Haddad, Security Incident Shift Lead:** Continuity of incident cover without bypassing controls. Same name as enterprise persona OCF-P10. Domain counterpart; validate authority during discovery.
- **OCF-HR08-P03 — Priya Nair, Incident Response Analyst:** Hours and on-call recorded fairly with proportionate evidence. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCF-HR08-P04 — Elisa Romano, Labour Relations and Privacy Counsel:** No excessive tracking and no unlawful override. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCF-HR08-P05 — Ravi Patel, Payroll Integration Lead:** Approved, complete and reconciled time inputs. Same name as enterprise persona OCF-P14. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Assuming scheduled hours is quick and unproven. More tracking promises certainty and may collect more than the purpose needs.

**Discovery questions:** What was actually worked during the incident? Which evidence is proportionate? Who may assign sensitive duties? How is a correction handled after payroll accepted it? What may an agent assemble, and what only a person decides?

**Today:** Incident hours live in ticket notes; Schedules differ by trading and service calendars; Access logs are tempting as time proof; Approvals depend on one manager; Local leave rules vary widely; Payroll inputs are amended by email.

**Options:** keep local time systems under control; move to one global rule model; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OCF-HR08-CAP01 capability group:** scheduling; capture and pairing; absence and balances; rest exception control; valuation; payroll handoff; worker explanation.

**OCF-HR08-VS01 value stream:** Plan → capture → validate → assess rest → approve → value → hand over → reconcile → explain.

**Information objects:** work schedule; shift; time event; absence request; time account; rest exception; valuation result; payroll batch and acknowledgment. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment data; scheduling plans work; SAP SuccessFactors Time Tracking and Time Off record, approve and value time; operations and safety decide rest exceptions; payroll consumes approved results. Subscription and country coverage must be verified. This is a proposed design, not a configured tenant.

**OCF-HR08-ADR01 (proposed):** Separate schedule, actual time, approved correction, payable input and operational assignment, using the least intrusive evidence.

### D — Transformation (master 13–16)
**OCF-HR08-DC-REQ01:** every time record has one identity, keeps its original and has a status backed by evidence. **OCF-HR08-DC-REQ02:** a missing, unpaired, rejected or unknown item stays visible to an accountable owner and is never inferred from the roster.

**OCF-HR08-DC-EXP01 — delivery experiment:** with synthetic data, run one full shift cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; safety, payroll, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Cross-Midnight Ambiguity:** The exit event is missing and the date changes during the shift.
- **Unavailable Replacement:** A replacement is free but lacks confirmed role readiness for sensitive duties.
- **Correction After Submission:** Approved time changes after payroll accepted the prior input.

**OCF-HR08-DC-T01 test portfolio:** Cross-Midnight Ambiguity; Unavailable Replacement; cross-midnight shift; duplicate event; backdated correction; payroll rejection. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Hours at stake | Expected handling |
|---|---|---|---|
| OCF-HR08-R01 | Cross-Midnight Ambiguity | 8 | Keep the original, hold the unknown part and trace it |
| OCF-HR08-R02 | Unavailable Replacement | 12 | Named decision before any assignment or valuation |
| OCF-HR08-R03 | Duplicate event after reconnection | 8 | Count once by event key |
| OCF-HR08-R04 | Rejected record at payroll handoff | 4 | Owner assigned before cutoff |
| OCF-HR08-R05 | Clean shift, comparison case | 8 | Proceed through normal approval and valuation |

**Design areas to test:** working time, rest, monitoring, correction, purpose; business line, country, regulation touchpoint, wave; person, job, sensitive role, time profile, validity; time type, account, on-call code, eligibility; calendar, market holiday, public holiday, time zone; shift, role, authorisation, availability; old shift, new shift, reason, approver; type, dates, duration, approver, status; accrual, balance, carry-over, expiry; leave type, dates, status, return plan; event, device, remote source, time zone; clock in, clock out, pair state, duplicate key; hours, on-call record, approver, status; rule, effective date, premium, quantity; rest interval, hours worked, limit source, decision; requested hours, quota, used, approver; standby, call time, work, rest effect; original, correction, reason, version; person, cost centre, category, acknowledgment; purpose, minimisation, retention, access, alternative; role, action, population, segregation rule; interface, access system, release, resilience; balance, open requests, history, retention; outage, controlled record, authority, test date; accepted time, short rest, late corrections.

**Simulation:** act as Nadia Fernandes; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OCF-HR08-DC-KPI01:** Approved-time reconciliation = time records approved and accepted by payroll by cutoff / records due; pair with open rest exceptions and unresolved disputes. Baseline and target are not set.

**Trace:** OCF-HR08-CAP01 → OCF-HR08-VS01 → OCF-HR08-DC-REQ01/02 → OCF-HR08-ADR01 → OCF-HR08-DC-EXP01 → OCF-HR08-DC-T01 → OCF-HR08-DC-KPI01. **OCF-HR08-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/07-HR08-FIN-financials/0-The-Origin-Story/sprint/financials-workforce-time-operations-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR08 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/time-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr08-time-absence.md) · [matching Notion HR08 page](https://app.notion.com/p/e4d2c0c0920b4faa9781434caab1a559).
