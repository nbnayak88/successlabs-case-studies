# OCN-HR07 — Autonomous payroll

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OCN-HR07

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR07) and adapted to Communication Services; people, records and amounts are fictional. **Enterprise sponsors:** OCN-P04, OCN-P07, OCN-P08. **Master anchors:** OCN-M03, OCN-M09, OCN-M11, OCN-M18. **Lead:** Meera Iyer.

**Teaching profile:** OmniConnect Media Networks Ltd · 62,000 employees (fictional) · 28 countries.

### A — Understand (master 01–04)
**Mission:** **Pay every worker correctly, on time and explainably, and prove each stage.**
OmniConnect Media Networks runs mobile and 5G, fiber, media and streaming, enterprise networks and advertising in 28 countries with 62,000 employees. Pay carries on-call, outage call-outs, field premiums, production hours and sales commissions.

**Incident:** A network operations centre on-call correction was approved after cutoff. The shift was confirmed, but the bank acknowledgment for the earlier payment instruction was unknown.

**Personas and proposed decision rights:**
- **OCN-HR07-P01 — Meera Iyer, Global Payroll Transformation Executive:** Accuracy, controls, migration and employee trust. Name taken from the sprint or added for this synthetic case. Proposed domain design owner; sponsor approves funding.
- **OCN-HR07-P02 — Francesca Villa, Country Payroll Lead:** Pay-period and premium rules are applied locally. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCN-HR07-P03 — Keiko Mori, Network Operations Engineer:** On-call pay that is complete and clearly explained. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCN-HR07-P04 — David Chen, Group Financial Controller or Sponsor:** Reconciled postings, liabilities and evidence. Same name as enterprise persona OCN-P02. Domain counterpart; validate authority during discovery.
- **OCN-HR07-P05 — Tomasz Zielinski, On-Call and Production Time Rules Lead:** Outage, field and production hours valued as agreed. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Resending immediately may duplicate, ignoring the correction is unfair and unlawful in places, and country pay-period rules differ.

**Discovery questions:** Has the earlier instruction reached the bank? Which period carries the correction? Who confirms a shift for pay? How are production and project hours approved? What is the engineer told today?

**Today:** Outage logs and time systems disagree; Production crews submit sheets after shoots; Commissions arrive from billing late; Field premiums are keyed locally; Bank acknowledgments are filed by email; Acquired companies keep their own payroll.

**Options:** retain and control local engines; move to one global template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OCN-HR07-CAP01 capability group:** input replication; time valuation; gross-to-net calculation; release control; posting and reconciliation; employee explanation.

**OCN-HR07-VS01 value stream:** Approved input → replicate → cutoff → calculate → check → approve → release → post and reconcile → explain.

**Information objects:** pay component; wage type; payroll period; time record; payroll result; payment instruction and acknowledgment; posting document. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment inputs; SAP SuccessFactors Employee Central Payroll calculates gross-to-net and statutory results; treasury authorizes disbursement; finance accepts postings. Country coverage must be verified. This is a proposed design, not a configured tenant.

**OCN-HR07-ADR01 (proposed):** Reconcile payment state before any additional instruction, apply the documented country and period process, and tell the engineer what is known and when the next update comes.

### D — Transformation (master 13–16)
**OCN-HR07-DC-REQ01:** every payment instruction has one identity and a status backed by evidence. **OCN-HR07-DC-REQ02:** a rejected, missing or unknown item stays visible to an accountable owner.

**OCN-HR07-DC-EXP01 — delivery experiment:** with synthetic data, run one parallel cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; payroll, treasury, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **After Cutoff:** A confirmed on-call correction arrives after cutoff and the engineer asks where it is.
- **No Acknowledgment:** The bank has not acknowledged the earlier instruction and a leader asks to pay again.
- **Shoot Overran:** A production crew’s overtime sheets arrive the morning of the run, partly unsigned.

**OCN-HR07-DC-T01 test portfolio:** After Cutoff; No Acknowledgment; mid-period transfer; retroactive change; rejected replication; payment-to-posting mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Amount at stake | Expected handling |
|---|---|---|---|
| OCN-HR07-R01 | After Cutoff | 240 | Validate the source and hold the claim until traced |
| OCN-HR07-R02 | No Acknowledgment | 1,850 | Keep status explicit; no action without an owner |
| OCN-HR07-R03 | Mid-period transfer | 310 | Two dated segments that do not overlap |
| OCN-HR07-R04 | Rejected replication record | 95 | Block the affected record and notify the data owner |
| OCN-HR07-R05 | Clean record, comparison case | 2,400 | Proceed through normal approval and release |

**Design areas to test:** accuracy, correction, status, communication; country, entity, acquisition, engine, wave; person, role, region, pay components; legal entity, pay group, network region, cost centre; component, on-call, field premium, commission; period, cutoff, production wrap, pay date; hours, outage ticket, crew, approval; commission, residual, deduction, approver; schema, rules, agreements, constants; period, people, amount, reason; reason, person, amount, original; check, threshold, alert, owner; person, net change, premium change; account, holder, source, verification; amount, file, acknowledgment; wage type, project, account, document; report, period, submission, acknowledgment; payslip, change reason, language, mobile; case, crew, severity, owner, message; role, action, population, conflict; purpose, retention, talent and location data; interface, certificate, support, release; person, balances, year-to-date, contracts; scenario, route, authority, test date; correct pay, late confirmations, duplicates prevented.

**Simulation:** act as Meera Iyer; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OCN-HR07-DC-KPI01:** First-time-right pay = employees paid correctly and on time without correction / employees paid; pair with age of unknown payment status and unresolved inquiries. Baseline and target are not set.

**Trace:** OCN-HR07-CAP01 → OCN-HR07-VS01 → OCN-HR07-DC-REQ01/02 → OCN-HR07-ADR01 → OCN-HR07-DC-EXP01 → OCN-HR07-DC-T01 → OCN-HR07-DC-KPI01. **OCN-HR07-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/09-HR07-COM-communication-services/0-The-Origin-Story/sprint/communication-services-hr07-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR07 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/payroll-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr07-payroll.md) · [matching Notion HR07 page](https://app.notion.com/p/3d0ce6de608981419fa1f27a3316512b).
