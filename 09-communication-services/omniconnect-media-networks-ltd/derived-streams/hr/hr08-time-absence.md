# OCN-HR08 — Workforce time and operations

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OCN-HR08

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR08) and adapted to Communication Services; people, records and amounts are fictional. **Enterprise sponsors:** OCN-P04, OCN-P07, OCN-P08. **Master anchors:** OCN-M03, OCN-M09, OCN-M11, OCN-M18. **Lead:** Nadia Fernandes.

**Teaching profile:** OmniConnect Media Networks Ltd · 62,000 employees (fictional) · 28 countries.

### A — Understand (master 01–04)
**Mission:** **Keep people rested, record time as it was worked and make every result explainable.**
OmniConnect Media Networks employs 62,000 people across 28 countries in mobile and 5G, fibre, media and streaming, enterprise networks and advertising.

**Incident:** A network operations night shift has a missing end event after a device outage, and a colleague’s absence prompts a replacement request.

**Personas and proposed decision rights:**
- **OCN-HR08-P01 — Nadia Fernandes, Global Workforce Time Product Director:** Policy, architecture, integration, adoption and value. Same name as enterprise persona OCN-P07. Proposed domain design owner; sponsor approves funding.
- **OCN-HR08-P02 — Marcus Okoro, Service Assurance and NOC Shift Lead:** Service cover without guessing hours. Same name as enterprise persona OCN-P08. Domain counterpart; validate authority during discovery.
- **OCN-HR08-P03 — Kiran Shah, Network Operations Engineer:** Correct hours, protected rest and no needless tracking. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCN-HR08-P04 — Valerie Dubois, Labour Relations and Privacy Counsel:** No excessive tracking and no unlawful override. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCN-HR08-P05 — Ravi Patel, Payroll Integration Lead:** Approved, complete and reconciled time inputs. Same name as enterprise persona OCN-P14. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Inferring hours from roster, login or phone location is easy and none of them alone proves the time worked.

**Discovery questions:** Did the outage cause the gap, and what supports the hours? Who approves actual time? Is the replacement ready and rested? How is a sent result corrected? What may an agent gather, and what only a person decides?

**Today:** NOC, field and studio rotas are separate; Login traces stand in for time; Field crews report by message; Live events stretch shifts; Replacement lists ignore access rights; Corrections overwrite what payroll received.

**Options:** keep local time systems under control; move to one global rule model; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OCN-HR08-CAP01 capability group:** scheduling; capture and pairing; absence and balances; rest exception control; valuation; payroll handoff; worker explanation.

**OCN-HR08-VS01 value stream:** Plan → capture → validate → assess rest → approve → value → hand over → reconcile → explain.

**Information objects:** work schedule; shift; time event; absence request; time account; rest exception; valuation result; payroll batch and acknowledgment. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment data; scheduling plans work; SAP SuccessFactors Time Tracking and Time Off record, approve and value time; operations and safety decide rest exceptions; payroll consumes approved results. Subscription and country coverage must be verified. This is a proposed design, not a configured tenant.

**OCN-HR08-ADR01 (proposed):** Route a traceable, manager-reviewed correction to the authorised approver while coverage is arranged separately.

### D — Transformation (master 13–16)
**OCN-HR08-DC-REQ01:** every time record has one identity, keeps its original and has a status backed by evidence. **OCN-HR08-DC-REQ02:** a missing, unpaired, rejected or unknown item stays visible to an accountable owner and is never inferred from the roster.

**OCN-HR08-DC-EXP01 — delivery experiment:** with synthetic data, run one full shift cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; safety, payroll, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Cross-Midnight Gap:** The end event is missing after a device outage.
- **Coverage Replacement:** An absent colleague prompts a replacement request without readiness or rest checks.
- **After Payroll Transfer:** A correction changes a time result that was already sent.

**OCN-HR08-DC-T01 test portfolio:** Cross-Midnight Gap; Coverage Replacement; cross-midnight shift; duplicate event; backdated correction; payroll rejection. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Hours at stake | Expected handling |
|---|---|---|---|
| OCN-HR08-R01 | Cross-Midnight Gap | 8 | Keep the original, hold the unknown part and trace it |
| OCN-HR08-R02 | Coverage Replacement | 12 | Named decision before any assignment or valuation |
| OCN-HR08-R03 | Duplicate event after reconnection | 8 | Count once by event key |
| OCN-HR08-R04 | Rejected record at payroll handoff | 4 | Owner assigned before cutoff |
| OCN-HR08-R05 | Clean shift, comparison case | 8 | Proceed through normal approval and valuation |

**Design areas to test:** working time, rest, location use, correction, purpose; business unit, work pattern, country, wave; person, job, region, time profile, validity; time type, account, event code, eligibility; calendar, rotation, broadcast schedule, time zone; shift, skill, site access, certificate, availability; old shift, new shift, reason, approver; type, dates, duration, approver, status; accrual, balance, carry-over, adjustment; leave type, dates, status, return plan; event, device, mobile, offline buffer, time zone; clock in, clock out, pair state, duplicate key; hours, job ticket, approver, status; rule, effective date, premium, quantity; rest interval, call-out, limit source, decision; requested hours, quota, used, approver; standby, call time, travel, work, rest effect; original, correction, reason, version; person, category, cost object, acknowledgment; purpose, location, retention, access, alternative; role, action, region population, delegation; interface, dispatch, device, release; balance, rotations, certificates link, history; outage, paper log, authority, re-entry test; accepted time, short rest, corrections, disputes.

**Simulation:** act as Nadia Fernandes; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OCN-HR08-DC-KPI01:** Approved-time reconciliation = time records approved and accepted by payroll by cutoff / records due; pair with open rest exceptions and unresolved disputes. Baseline and target are not set.

**Trace:** OCN-HR08-CAP01 → OCN-HR08-VS01 → OCN-HR08-DC-REQ01/02 → OCN-HR08-ADR01 → OCN-HR08-DC-EXP01 → OCN-HR08-DC-T01 → OCN-HR08-DC-KPI01. **OCN-HR08-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/09-HR08-COM-communication-services/0-The-Origin-Story/sprint/communication-services-hr08-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR08 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR08-AWT8-Architecting-Workforce-Time-Operations/time-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr08-time-absence.md) · [matching Notion HR08 page](https://app.notion.com/p/3d0ce6de608981ccb1e1dc91d9fa5df6).
