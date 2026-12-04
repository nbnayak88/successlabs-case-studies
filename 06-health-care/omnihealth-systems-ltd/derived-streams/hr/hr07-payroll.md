# OHS-HR07 — Autonomous payroll

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OHS-HR07

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR07) and adapted to Health Care; people, records and amounts are fictional. **Enterprise sponsors:** OHS-P03, OHS-P06, OHS-P07. **Master anchors:** OHS-M03, OHS-M11, OHS-M18, OHS-M19. **Lead:** Meera Iyer.

**Teaching profile:** OmniHealth Systems Ltd · 126,000 employees (fictional) · 19 countries.

### A — Understand (master 01–04)
**Mission:** **Pay every worker correctly, on time and explainably, and prove each stage.**
OmniHealth Systems runs 86 hospitals, 440 clinics and 670 diagnostic centres in 19 countries with 126,000 employees. Pay carries nights, weekends, on-call, call-back, transfers between units and several employment forms.

**Incident:** After a care-team transfer, an approved on-call time correction arrived after cutoff. The allowance was missing, and a later payment attempt returned a timeout with an unknown settlement outcome.

**Personas and proposed decision rights:**
- **OHS-HR07-P01 — Meera Iyer, Global Payroll Transformation Executive:** Accuracy, controls, migration and employee trust. Name taken from the sprint or added for this synthetic case. Proposed domain design owner; sponsor approves funding.
- **OHS-HR07-P02 — Hannelore Fuchs, Country Payroll Lead:** Agreements and statutory pay rules are protected. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OHS-HR07-P03 — Samira Khan, Care-Team Member:** On-call and transfer pay that is complete and explained. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OHS-HR07-P04 — Michael Chen, Group Financial Controller or Sponsor:** Reconciled postings, liabilities and evidence. Same name as enterprise persona OHS-P02. Domain counterpart; validate authority during discovery.
- **OHS-HR07-P05 — Ola Adebayo, Roster and Premium Rules Lead:** Nights, weekends and on-call valued as agreed. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Retrying helps if the first failed and harms if it succeeded. Assuming success abandons the worker. Rules for on-call and transfer differ by country and agreement.

**Discovery questions:** Which unit’s rules applied on the date worked? Did the first instruction settle? Who authorizes the correction route? What may rosters feed without approval? How are night staff answered?

**Today:** Rosters live in several clinical systems; On-call is approved on paper in some units; Transfers update late; Agency and bank staff sit outside payroll; Premium rules differ by site; Night staff cannot reach the payroll desk.

**Options:** retain and control local engines; move to one global template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OHS-HR07-CAP01 capability group:** input replication; time valuation; gross-to-net calculation; release control; posting and reconciliation; employee explanation.

**OHS-HR07-VS01 value stream:** Approved input → replicate → cutoff → calculate → check → approve → release → post and reconcile → explain.

**Information objects:** pay component; wage type; payroll period; time record; payroll result; payment instruction and acknowledgment; posting document. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment inputs; SAP SuccessFactors Employee Central Payroll calculates gross-to-net and statutory results; treasury authorizes disbursement; finance accepts postings. Country coverage must be verified. This is a proposed design, not a configured tenant.

**OHS-HR07-ADR01 (proposed):** Keep a stable instruction reference, hold the outcome as unknown, reconcile with the payment owner, and treat the input correction through a separate approved route.

### D — Transformation (master 13–16)
**OHS-HR07-DC-REQ01:** every payment instruction has one identity and a status backed by evidence. **OHS-HR07-DC-REQ02:** a rejected, missing or unknown item stays visible to an accountable owner.

**OHS-HR07-DC-EXP01 — delivery experiment:** with synthetic data, run one parallel cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; payroll, treasury, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Transfer and On-Call:** A care-team member moved units mid-period. The on-call allowance approved by the old unit is missing.
- **Timeout at the Bank:** A payment attempt times out and the operations desk wants to send it again now.
- **Roster Versus Approval:** The roster shows a night worked, the approval is missing and cutoff is in two hours.

**OHS-HR07-DC-T01 test portfolio:** Transfer and On-Call; Timeout at the Bank; mid-period transfer; retroactive change; rejected replication; payment-to-posting mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Amount at stake | Expected handling |
|---|---|---|---|
| OHS-HR07-R01 | Transfer and On-Call | 240 | Validate the source and hold the claim until traced |
| OHS-HR07-R02 | Timeout at the Bank | 1,850 | Keep status explicit; no action without an owner |
| OHS-HR07-R03 | Mid-period transfer | 310 | Two dated segments that do not overlap |
| OHS-HR07-R04 | Rejected replication record | 95 | Block the affected record and notify the data owner |
| OHS-HR07-R05 | Clean record, comparison case | 2,400 | Proceed through normal approval and release |

**Design areas to test:** accuracy, timeliness, unknown status, recovery; country, hospital group, agreement, wave; person, unit, grade, pay components, date; legal entity, pay group, unit, cost centre; component, on-call, call-back, night, account; period, cutoff, roster lock, pay date; hours, premium code, unit approval; allowance, deduction, reason, approver; schema, rules, agreements, constants; period, people, amount, reason; reason, person, amount, original; check, threshold, alert, owner; person, net change, premium change; account, holder, source, verification; amount, reference, acknowledgment; wage type, unit, account, document; report, period, submission, acknowledgment; payslip, change reason, language, offline access; case, severity, unit, owner, message; role, action, population, conflict; purpose, minimisation, retention, residency; interface, certificate, support, release; person, balances, year-to-date, premiums; scenario, route, authority, last-good data; correct pay, missing premiums, unknown aged.

**Simulation:** act as Meera Iyer; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OHS-HR07-DC-KPI01:** First-time-right pay = employees paid correctly and on time without correction / employees paid; pair with age of unknown payment status and unresolved inquiries. Baseline and target are not set.

**Trace:** OHS-HR07-CAP01 → OHS-HR07-VS01 → OHS-HR07-DC-REQ01/02 → OHS-HR07-ADR01 → OHS-HR07-DC-EXP01 → OHS-HR07-DC-T01 → OHS-HR07-DC-KPI01. **OHS-HR07-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/06-HR07-HC-health-care/0-The-Origin-Story/sprint/health-care-payroll-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR07 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/payroll-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr07-payroll.md) · [matching Notion HR07 page](https://app.notion.com/p/3d0ce6de6089817a9f86d0c1f5196750).
