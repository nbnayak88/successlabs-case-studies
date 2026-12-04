# ODG-HR07 — Autonomous payroll

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — ODG-HR07

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR07) and adapted to Consumer Staples; people, records and amounts are fictional. **Enterprise sponsors:** ODG-P06, ODG-P09, ODG-P10. **Master anchors:** ODG-M03, ODG-M11, ODG-M18, ODG-M19. **Lead:** Nandita Sen.

**Teaching profile:** OmniDaily Consumer Goods Ltd · 84,000 employees (fictional) · 57 countries.

### A — Understand (master 01–04)
**Mission:** **Pay every worker correctly, on time and explainably, and prove each stage.**
OmniDaily Consumer Goods runs 78 factories and co-packing sites and 112 distribution centres in 57 countries with 84,000 employees. Pay combines rotating shifts, line allowances, overtime, field incentives and many country calendars.

**Incident:** A factory assignment and time correction arrived late. Its replication to payroll was not reconciled, and the payment service timed out after submission, so nobody could prove whether the operator had been paid.

**Personas and proposed decision rights:**
- **ODG-HR07-P01 — Nandita Sen, Global Payroll Transformation Executive:** Accuracy, controls, migration and employee trust. Same name as enterprise persona ODG-P06. Proposed domain design owner; sponsor approves funding.
- **ODG-HR07-P02 — Henrik Dahl, Country Payroll Lead:** Local calendars, agreements and filings are protected. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **ODG-HR07-P03 — Joseph Mwangi, Factory Operator:** A clear answer and correct pay after a late correction. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **ODG-HR07-P04 — James Whitfield, Group Financial Controller or Sponsor:** Reconciled postings, liabilities and evidence. Same name as enterprise persona ODG-P02. Domain counterpart; validate authority during discovery.
- **ODG-HR07-P05 — Sofia Marquez, Shift and Line Allowance Rules Lead:** Rotations and line premiums valued as agreed. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** An immediate rerun feels helpful and may duplicate. Waiting leaves a family short. A dashboard shows green for steps that were never checked.

**Discovery questions:** Did the correction reach payroll? Is the payment rejected, accepted or unknown? What confirmed fact would justify resubmission? Who tells the operator what? Which local exceptions justify a country variant?

**Today:** Line time comes from different clocks; Assignment changes are keyed twice; Country payrolls use local files; Treasury checks bank portals by hand; Field incentives arrive late; Statuses are reported as one green light.

**Options:** retain and control local engines; move to one global template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**ODG-HR07-CAP01 capability group:** input replication; time valuation; gross-to-net calculation; release control; posting and reconciliation; employee explanation.

**ODG-HR07-VS01 value stream:** Approved input → replicate → cutoff → calculate → check → approve → release → post and reconcile → explain.

**Information objects:** pay component; wage type; payroll period; time record; payroll result; payment instruction and acknowledgment; posting document. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment inputs; SAP SuccessFactors Employee Central Payroll calculates gross-to-net and statutory results; treasury authorizes disbursement; finance accepts postings. Country coverage must be verified. This is a proposed design, not a configured tenant.

**ODG-HR07-ADR01 (proposed):** Reconcile replication, calculation, accounting and payment as four separate statuses, keep the employee informed, and resubmit only after a confirmed rejection.

### D — Transformation (master 13–16)
**ODG-HR07-DC-REQ01:** every payment instruction has one identity and a status backed by evidence. **ODG-HR07-DC-REQ02:** a rejected, missing or unknown item stays visible to an accountable owner.

**ODG-HR07-DC-EXP01 — delivery experiment:** with synthetic data, run one parallel cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; payroll, treasury, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Assignment Not Replicated:** An operator moved lines and a premium changed. The move is approved but payroll still holds the old assignment.
- **Timeout After Submission:** The payment service times out and a supervisor asks to run the payment again.
- **Co-Packer Boundary:** Hours for co-packing workers arrive in the company’s time file two days before cutoff.

**ODG-HR07-DC-T01 test portfolio:** Assignment Not Replicated; Timeout After Submission; mid-period transfer; retroactive change; rejected replication; payment-to-posting mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Amount at stake | Expected handling |
|---|---|---|---|
| ODG-HR07-R01 | Assignment Not Replicated | 240 | Validate the source and hold the claim until traced |
| ODG-HR07-R02 | Timeout After Submission | 1,850 | Keep status explicit; no action without an owner |
| ODG-HR07-R03 | Mid-period transfer | 310 | Two dated segments that do not overlap |
| ODG-HR07-R04 | Rejected replication record | 95 | Block the affected record and notify the data owner |
| ODG-HR07-R05 | Clean record, comparison case | 2,400 | Proceed through normal approval and release |

**Design areas to test:** accuracy, stage status, approval, recovery; country, entity, employer, engine, wave; person, assignment, line, pay components; legal entity, pay group, plant, cost centre; component, line premium, incentive, account; period, cutoff, production calendar, pay date; hours, rotation, line, approval; incentive, deduction, third party, approver; schema, rules, constants, statutory values; period, people, amount, reason; reason, person, amount, original; check, threshold, alert, owner; person, net change, premium change; account, holder, source, verification; amount, count, file, acknowledgment; wage type, plant, account, document; report, period, submission, acknowledgment; payslip, change reason, language, kiosk; case, severity, site, owner, message; role, action, population, conflict; purpose, retention, access log, residency; interface, certificate, retry, release; person, balances, year-to-date; scenario, route, authority, last-good data; first-time-right, unknown payments aged, off-cycle.

**Simulation:** act as Nandita Sen; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**ODG-HR07-DC-KPI01:** First-time-right pay = employees paid correctly and on time without correction / employees paid; pair with age of unknown payment status and unresolved inquiries. Baseline and target are not set.

**Trace:** ODG-HR07-CAP01 → ODG-HR07-VS01 → ODG-HR07-DC-REQ01/02 → ODG-HR07-ADR01 → ODG-HR07-DC-EXP01 → ODG-HR07-DC-T01 → ODG-HR07-DC-KPI01. **ODG-HR07-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/05-HR07-CS-consumer-staples/0-The-Origin-Story/sprint/consumer-staples-hr07-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR07 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/payroll-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr07-payroll.md) · [matching Notion HR07 page](https://app.notion.com/p/3d0ce6de60898195b942c81b7f9fee0c).
