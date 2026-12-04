# OCF-HR07 — Autonomous payroll

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OCF-HR07

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR07) and adapted to Financials; people, records and amounts are fictional. **Enterprise sponsors:** OCF-P05, OCF-P07. **Master anchors:** OCF-M03, OCF-M10, OCF-M11, OCF-M18. **Lead:** Meera Iyer.

**Teaching profile:** OmniCapital Financial Group Ltd · 32 countries · Banking, insurance, wealth and payments.

### A — Understand (master 01–04)
**Mission:** **Pay every worker correctly, on time and explainably, and prove each stage.**
OmniCapital Financial Group spans banking, insurance, wealth, payments and markets across 32 countries. Payroll covers salaries, incentives, deferrals, recoveries and many legal entities under strict control expectations.

**Incident:** A synthetic payroll batch timed out after transmission near cutoff. No bank outcome was confirmed, and an approved late allowance correction for a branch employee belonged to a separately reviewed period.

**Personas and proposed decision rights:**
- **OCF-HR07-P01 — Meera Iyer, Global Payroll Transformation Executive:** Accuracy, controls, migration and employee trust. Name taken from the sprint or added for this synthetic case. Proposed domain design owner; sponsor approves funding.
- **OCF-HR07-P02 — Chiara Conti, Country Payroll Lead:** Entity-level statutory rules are protected. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCF-HR07-P03 — Farah Qureshi, Branch Employee:** Pay on time and an honest answer on a correction. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCF-HR07-P04 — David Morgan, Group Financial Controller or Sponsor:** Reconciled postings, liabilities and evidence. Same name as enterprise persona OCF-P02. Domain counterpart; validate authority during discovery.
- **OCF-HR07-P05 — Ritu Bansal, Incentive and Allowance Rules Lead:** Variable elements valued with approvals and recovery terms. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Resending protects the date and risks mass duplication. Stopping everything harms thousands. Controls must be provable to auditors.

**Discovery questions:** Was the batch received, accepted or rejected? Who may authorize any resubmission? How is the late allowance separated? What do employees hear and when? Which controls must auditors be able to replay?

**Today:** Entities run separate payroll engines; Incentive files arrive outside the cycle; Release controls differ by country; Bank statuses are collected manually; Recoveries and deferrals sit in spreadsheets; Evidence is assembled only for audits.

**Options:** retain and control local engines; move to one global template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OCF-HR07-CAP01 capability group:** input replication; time valuation; gross-to-net calculation; release control; posting and reconciliation; employee explanation.

**OCF-HR07-VS01 value stream:** Approved input → replicate → cutoff → calculate → check → approve → release → post and reconcile → explain.

**Information objects:** pay component; wage type; payroll period; time record; payroll result; payment instruction and acknowledgment; posting document. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment inputs; SAP SuccessFactors Employee Central Payroll calculates gross-to-net and statutory results; treasury authorizes disbursement; finance accepts postings. Country coverage must be verified. This is a proposed design, not a configured tenant.

**OCF-HR07-ADR01 (proposed):** Keep the batch identity, reconcile its status with the authorized payment owner, isolate the correction under approved procedures and keep maker-checker control at every release.

### D — Transformation (master 13–16)
**OCF-HR07-DC-REQ01:** every payment instruction has one identity and a status backed by evidence. **OCF-HR07-DC-REQ02:** a rejected, missing or unknown item stays visible to an accountable owner.

**OCF-HR07-DC-EXP01 — delivery experiment:** with synthetic data, run one parallel cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; payroll, treasury, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Silent Batch:** A payroll batch times out after transmission. Cutoff is near and a manager proposes sending it again.
- **Late Allowance:** An approved allowance correction for a prior period arrives while the batch status is open.
- **Incentive Upload:** A deferred incentive file is uploaded by the same person who will approve the run.

**OCF-HR07-DC-T01 test portfolio:** Silent Batch; Late Allowance; mid-period transfer; retroactive change; rejected replication; payment-to-posting mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Amount at stake | Expected handling |
|---|---|---|---|
| OCF-HR07-R01 | Silent Batch | 240 | Validate the source and hold the claim until traced |
| OCF-HR07-R02 | Late Allowance | 1,850 | Keep status explicit; no action without an owner |
| OCF-HR07-R03 | Mid-period transfer | 310 | Two dated segments that do not overlap |
| OCF-HR07-R04 | Rejected replication record | 95 | Block the affected record and notify the data owner |
| OCF-HR07-R05 | Clean record, comparison case | 2,400 | Proceed through normal approval and release |

**Design areas to test:** accuracy, control evidence, status, recovery; country, entity, licence boundary, wave; person, entity, role, pay components; legal entity, pay group, cost centre; component, incentive, deferral, recovery; period, cutoff, bank holidays, approver; hours, overtime, shift, approval; incentive, amount, authority, batch; schema, rules, tax treatment, constants; period, people, amount, recovery; reason, person, amount, second approver; check, threshold, alert, owner; person, net change, high-value review; account, holder, source, verification; batch identity, amount, count, acknowledgment; wage type, ledger, entity, document; report, period, regulator, acknowledgment; payslip, change reason, language, access; case, severity, entity, owner, message; role, action, entity, conflict; purpose, retention, restricted persons, residency; interface, certificate, resilience, release; person, balances, deferrals, year-to-date; scenario, route, authority, test date; control failures, unknown aged, correct pay.

**Simulation:** act as Meera Iyer; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OCF-HR07-DC-KPI01:** First-time-right pay = employees paid correctly and on time without correction / employees paid; pair with age of unknown payment status and unresolved inquiries. Baseline and target are not set.

**Trace:** OCF-HR07-CAP01 → OCF-HR07-VS01 → OCF-HR07-DC-REQ01/02 → OCF-HR07-ADR01 → OCF-HR07-DC-EXP01 → OCF-HR07-DC-T01 → OCF-HR07-DC-KPI01. **OCF-HR07-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/07-HR07-FIN-financials/0-The-Origin-Story/sprint/financials-payroll-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR07 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/payroll-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr07-payroll.md) · [matching Notion HR07 page](https://app.notion.com/p/d617cfaddf154d7786e850f3719d3b84).
