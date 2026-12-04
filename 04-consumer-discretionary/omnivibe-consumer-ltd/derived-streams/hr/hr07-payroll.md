# OVC-HR07 — Autonomous payroll

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OVC-HR07

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR07) and adapted to Consumer Discretionary; people, records and amounts are fictional. **Enterprise sponsors:** OVC-P04, OVC-P05, OVC-P08, OVC-P09, OVC-P10, OVC-P16. **Master anchors:** OVC-M03, OVC-M09, OVC-M10, OVC-M15, OVC-M18. **Lead:** Priya Raman.

**Teaching profile:** OmniVibe Consumer Ltd · 72,000 employees (fictional) · 48 countries.

### A — Understand (master 01–04)
**Mission:** **Pay every worker correctly, on time and explainably, and prove each stage.**
OmniVibe Consumer operates 3,200 owned and franchise stores, 14 e-commerce sites and 26 distribution centres in 48 countries with 72,000 employees. Pay mixes hourly time, commissions, tips, seasonal premiums and local calendars.

**Incident:** After a promotion weekend, a returns adjustment reduced commissions for associates in several stores one day before payroll release. Store managers could not explain the change and an earlier correction batch showed no confirmed bank status.

**Personas and proposed decision rights:**
- **OVC-HR07-P01 — Priya Raman, Global Payroll Transformation Executive:** Accuracy, controls, migration and employee trust. Name taken from the sprint or added for this synthetic case. Proposed domain design owner; sponsor approves funding.
- **OVC-HR07-P02 — Claire Dubois, Country Payroll Lead:** Local retail calendars and statutory rules hold. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OVC-HR07-P03 — Mateo Garcia, Store Associate:** Commission and hours that are correct and explained. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OVC-HR07-P04 — Jonas Berg, Group Financial Controller or Sponsor:** Reconciled postings, liabilities and evidence. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OVC-HR07-P05 — Aiko Sato, Commission and Time Rules Lead:** Sales, returns and hours valued as agreed. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Releasing on time may pay wrong commissions. Holding the run delays everyone. Franchise populations may not be the company’s to pay at all.

**Discovery questions:** Who is paid by us and who by a franchise employer? Hold the whole run or only affected records? Which returns rule applies to which commission? What do store managers say today? How is an unconfirmed batch resolved?

**Today:** Commissions arrive from sales systems by file; Tips are recorded store by store; Seasonal staff are set up in a rush; Franchise data mixes with company data; Store queries go through managers; Bank status is checked per country by hand.

**Options:** retain and control local engines; move to one global template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OVC-HR07-CAP01 capability group:** input replication; time valuation; gross-to-net calculation; release control; posting and reconciliation; employee explanation.

**OVC-HR07-VS01 value stream:** Approved input → replicate → cutoff → calculate → check → approve → release → post and reconcile → explain.

**Information objects:** pay component; wage type; payroll period; time record; payroll result; payment instruction and acknowledgment; posting document. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment inputs; SAP SuccessFactors Employee Central Payroll calculates gross-to-net and statutory results; treasury authorizes disbursement; finance accepts postings. Country coverage must be verified. This is a proposed design, not a configured tenant.

**OVC-HR07-ADR01 (proposed):** Isolate the affected commission records, release verified pay, explain the adjustment from recorded sales and returns, and settle the employer and payroll scope for franchise staff explicitly.

### D — Transformation (master 13–16)
**OVC-HR07-DC-REQ01:** every payment instruction has one identity and a status backed by evidence. **OVC-HR07-DC-REQ02:** a rejected, missing or unknown item stays visible to an accountable owner.

**OVC-HR07-DC-EXP01 — delivery experiment:** with synthetic data, run one parallel cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; payroll, treasury, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Returns After the Weekend:** A returns adjustment lowers commissions one day before release. Associates have already seen the earlier sales figures.
- **The Franchise File:** A franchise partner’s staff appear in a commission file addressed to company payroll.
- **Unconfirmed Batch:** A correction batch has no bank acknowledgment and a regional manager asks to send it again.

**OVC-HR07-DC-T01 test portfolio:** Returns After the Weekend; The Franchise File; mid-period transfer; retroactive change; rejected replication; payment-to-posting mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Amount at stake | Expected handling |
|---|---|---|---|
| OVC-HR07-R01 | Returns After the Weekend | 240 | Validate the source and hold the claim until traced |
| OVC-HR07-R02 | The Franchise File | 1,850 | Keep status explicit; no action without an owner |
| OVC-HR07-R03 | Mid-period transfer | 310 | Two dated segments that do not overlap |
| OVC-HR07-R04 | Rejected replication record | 95 | Block the affected record and notify the data owner |
| OVC-HR07-R05 | Clean record, comparison case | 2,400 | Proceed through normal approval and release |

**Design areas to test:** accuracy, commission explanation, approval, recovery; country, employer, store ownership, wave; person, contract, store, pay components; legal entity, pay group, cost centre, store; component, commission, tip, premium, account; period, cutoff, trading calendar, pay date; hours, shift, holiday premium, approval; commission, adjustment, return, approver; schema, country rules, premiums, constants; period, people, amount, reason; reason, person, amount, original; check, threshold, alert, owner; person, net change, commission change; account, holder, source, verification; amount, count, file, acknowledgment; wage type, store, account, document; report, period, submission, acknowledgment; payslip, commission detail, language, mobile; case, store, severity, owner, message; role, action, population, conflict; purpose, consent, partner boundary, retention; interface, certificate, support, release; person, balances, year-to-date, leave; scenario, route, authority, test date; correct pay, commission queries, holds, breaks.

**Simulation:** act as Priya Raman; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OVC-HR07-DC-KPI01:** First-time-right pay = employees paid correctly and on time without correction / employees paid; pair with age of unknown payment status and unresolved inquiries. Baseline and target are not set.

**Trace:** OVC-HR07-CAP01 → OVC-HR07-VS01 → OVC-HR07-DC-REQ01/02 → OVC-HR07-ADR01 → OVC-HR07-DC-EXP01 → OVC-HR07-DC-T01 → OVC-HR07-DC-KPI01. **OVC-HR07-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/04-HR07-CD-consumer-discretionary/0-The-Origin-Story/sprint/consumer-discretionary-hr07-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR07 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/payroll-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr07-payroll.md) · [matching Notion HR07 page](https://app.notion.com/p/3d0ce6de6089819caf9bc61a48443d21).
