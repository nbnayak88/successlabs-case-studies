# OGU-HR07 — Autonomous payroll

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OGU-HR07

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR07) and adapted to Utilities; people, records and amounts are fictional. **Enterprise sponsors:** OGU-P04, OGU-P07, OGU-P08. **Master anchors:** OGU-M03, OGU-M09, OGU-M11, OGU-M18. **Lead:** Meera Iyer.

**Teaching profile:** OmniGrid Utilities Ltd · 38,000 employees (fictional) · 17 countries.

### A — Understand (master 01–04)
**Mission:** **Pay every worker correctly, on time and explainably, and prove each stage.**
OmniGrid Utilities runs generation, networks, retail energy and water services in 17 countries with 38,000 employees. Pay carries standby, emergency call-outs, storm work, rest-period rules, allowances and collective agreements.

**Incident:** After an emergency call-out, a field crew member reported a missing allowance. The time correction was approved after cutoff, and the team could not confirm the outcome of the earlier bank file.

**Personas and proposed decision rights:**
- **OGU-HR07-P01 — Meera Iyer, Global Payroll Transformation Executive:** Accuracy, controls, migration and employee trust. Name taken from the sprint or added for this synthetic case. Proposed domain design owner; sponsor approves funding.
- **OGU-HR07-P02 — Marta Nowak, Country Payroll Lead:** Collective agreements and statutory rules are protected. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OGU-HR07-P03 — Olav Kristiansen, Field Crew Member:** Call-out pay that is complete and honestly tracked. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OGU-HR07-P04 — David Chen, Group Financial Controller or Sponsor:** Reconciled postings, liabilities and evidence. Same name as enterprise persona OGU-P02. Domain counterpart; validate authority during discovery.
- **OGU-HR07-P05 — Stefan Berger, Standby and Agreement Rules Lead:** Standby, call-out and rest rules valued as agreed. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Paying now may duplicate. Waiting without an owner leaves the worker unsupported. Emergency work stretches normal approval routes.

**Discovery questions:** What is the state of the earlier file? Which agreement values the call-out? Who approves emergency time after the event? Retroactive or off-cycle? How is pay protected during a storm?

**Today:** Call-outs are logged in control-room systems; Timesheets follow days after storms; Standby rotas are held in spreadsheets; Agreement rules differ by network area; Mutual-aid hours are reconciled manually; Bank outcomes are confirmed by phone.

**Options:** retain and control local engines; move to one global template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OGU-HR07-CAP01 capability group:** input replication; time valuation; gross-to-net calculation; release control; posting and reconciliation; employee explanation.

**OGU-HR07-VS01 value stream:** Approved input → replicate → cutoff → calculate → check → approve → release → post and reconcile → explain.

**Information objects:** pay component; wage type; payroll period; time record; payroll result; payment instruction and acknowledgment; posting document. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment inputs; SAP SuccessFactors Employee Central Payroll calculates gross-to-net and statutory results; treasury authorizes disbursement; finance accepts postings. Country coverage must be verified. This is a proposed design, not a configured tenant.

**OGU-HR07-ADR01 (proposed):** Reconcile calculation and settlement separately, determine the applicable country rule, authorize a correction route and keep the worker informed without claiming settlement.

### D — Transformation (master 13–16)
**OGU-HR07-DC-REQ01:** every payment instruction has one identity and a status backed by evidence. **OGU-HR07-DC-REQ02:** a rejected, missing or unknown item stays visible to an accountable owner.

**OGU-HR07-DC-EXP01 — delivery experiment:** with synthetic data, run one parallel cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; payroll, treasury, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Missing Call-Out:** A crew member’s emergency allowance is missing. The correction is approved and the earlier bank file outcome is unknown.
- **Storm Backlog:** Hundreds of storm timesheets arrive on cutoff day with several unapproved.
- **Rest-Period Premium:** Two systems disagree on whether a rest-period premium applies after consecutive call-outs.

**OGU-HR07-DC-T01 test portfolio:** Missing Call-Out; Storm Backlog; mid-period transfer; retroactive change; rejected replication; payment-to-posting mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Amount at stake | Expected handling |
|---|---|---|---|
| OGU-HR07-R01 | Missing Call-Out | 240 | Validate the source and hold the claim until traced |
| OGU-HR07-R02 | Storm Backlog | 1,850 | Keep status explicit; no action without an owner |
| OGU-HR07-R03 | Mid-period transfer | 310 | Two dated segments that do not overlap |
| OGU-HR07-R04 | Rejected replication record | 95 | Block the affected record and notify the data owner |
| OGU-HR07-R05 | Clean record, comparison case | 2,400 | Proceed through normal approval and release |

**Design areas to test:** accuracy, emergency pay, evidence, recovery; country, company, network area, agreement, wave; person, area, grade, pay components; legal entity, pay group, regulated cost centre; component, standby, call-out, storm, rest; period, cutoff, storm contingency, pay date; hours, call-out ID, rest period, approval; allowance, subsistence, mutual-aid, approver; schema, agreement rules, constants; period, people, amount, reason; reason, person, amount, original; check, threshold, alert, owner; person, net change, premium change; account, holder, source, verification; file, amount, count, outcome; wage type, regulated account, document; report, period, submission, acknowledgment; payslip, call-out detail, language, offline access; case, severity, depot, owner, message; role, action, population, conflict; purpose, retention, critical infrastructure data; interface, certificate, support, release; person, balances, year-to-date, standby; scenario, route, authority, test date; correct pay, missing call-outs, unknown aged.

**Simulation:** act as Meera Iyer; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OGU-HR07-DC-KPI01:** First-time-right pay = employees paid correctly and on time without correction / employees paid; pair with age of unknown payment status and unresolved inquiries. Baseline and target are not set.

**Trace:** OGU-HR07-CAP01 → OGU-HR07-VS01 → OGU-HR07-DC-REQ01/02 → OGU-HR07-ADR01 → OGU-HR07-DC-EXP01 → OGU-HR07-DC-T01 → OGU-HR07-DC-KPI01. **OGU-HR07-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/10-HR07-UT-utilities/0-The-Origin-Story/sprint/utilities-hr07-origin-story.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR07 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/payroll-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr07-payroll.md) · [matching Notion HR07 page](https://app.notion.com/p/3d0ce6de608981ed920fd1b768638b98).
