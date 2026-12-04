# OW-HR07 — Autonomous payroll

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OW-HR07

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR07) and adapted to Industrials; people, records and amounts are fictional. **Lead:** Meera Iyer.

**Teaching profile:** OmniWorks Industrial Systems Ltd · 74,000 employees (fictional) · 36 countries.

### A — Understand (master 01–04)
**Mission:** **Pay every worker correctly, on time and explainably, and prove each stage.**
OmniWorks Industrial Systems runs 61 manufacturing, engineering and assembly facilities and 320 service depots in 36 countries with 74,000 employees. Pay combines plant shifts, depot call-outs, travel time, overtime and project allowances.

**Incident:** A field service technician worked a night call-out across a border. Travel time was approved after cutoff, the payroll run had completed and the bank acknowledgment for the original instruction was uncertain.

**Personas and proposed decision rights:**
- **OW-HR07-P01 — Meera Iyer, Global Payroll Transformation Executive:** Accuracy, controls, migration and employee trust. Name taken from the sprint or added for this synthetic case. Proposed domain design owner; sponsor approves funding.
- **OW-HR07-P02 — Julia Brandt, Country Payroll Lead:** Local travel and overtime rules are applied. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OW-HR07-P03 — Hannah Schneider, Field Service Technician:** Call-out and travel pay that arrives once and complete. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OW-HR07-P04 — Peter Lindqvist, Group Financial Controller or Sponsor:** Reconciled postings, liabilities and evidence. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OW-HR07-P05 — Marek Kowalski, Time, Travel and Allowance Rules Lead:** Depot and project inputs valued consistently. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Paying at once keeps goodwill and risks a duplicate. Holding until month end protects control and costs trust. Cross-border travel rules are not the same in each country.

**Discovery questions:** What did the first instruction actually do? Which country rule governs the travel time? Off-cycle or next run? Who releases a correction? How do depot inputs reach payroll before cutoff?

**Today:** Depot time arrives from several field tools; Travel claims are paid through local files; Project allowances are keyed by hand; Cost allocation is corrected after posting; Bank status is confirmed by email; Call-out rules differ by country.

**Options:** retain and control local engines; move to one global template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OW-HR07-CAP01 capability group:** input replication; time valuation; gross-to-net calculation; release control; posting and reconciliation; employee explanation.

**OW-HR07-VS01 value stream:** Approved input → replicate → cutoff → calculate → check → approve → release → post and reconcile → explain.

**Information objects:** pay component; wage type; payroll period; time record; payroll result; payment instruction and acknowledgment; posting document. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment inputs; SAP SuccessFactors Employee Central Payroll calculates gross-to-net and statutory results; treasury authorizes disbursement; finance accepts postings. Country coverage must be verified. This is a proposed design, not a configured tenant.

**OW-HR07-ADR01 (proposed):** Reconcile the original instruction first, calculate the travel and call-out correction under the recorded country rule, and release it independently with a clear message to the technician.

### D — Transformation (master 13–16)
**OW-HR07-DC-REQ01:** every payment instruction has one identity and a status backed by evidence. **OW-HR07-DC-REQ02:** a rejected, missing or unknown item stays visible to an accountable owner.

**OW-HR07-DC-EXP01 — delivery experiment:** with synthetic data, run one parallel cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; payroll, treasury, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Night Call-Out:** A technician’s cross-border travel time is approved after cutoff. The run is complete and the technician asks for immediate payment.
- **Unknown Acknowledgment:** The bank file was transmitted but no acknowledgment returned and a manager asks to resend.
- **Wrong Project:** A week of overtime is posted to a closed customer project and the month closes tomorrow.

**OW-HR07-DC-T01 test portfolio:** Night Call-Out; Unknown Acknowledgment; mid-period transfer; retroactive change; rejected replication; payment-to-posting mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Amount at stake | Expected handling |
|---|---|---|---|
| OW-HR07-R01 | Night Call-Out | 240 | Validate the source and hold the claim until traced |
| OW-HR07-R02 | Unknown Acknowledgment | 1,850 | Keep status explicit; no action without an owner |
| OW-HR07-R03 | Mid-period transfer | 310 | Two dated segments that do not overlap |
| OW-HR07-R04 | Rejected replication record | 95 | Block the affected record and notify the data owner |
| OW-HR07-R05 | Clean record, comparison case | 2,400 | Proceed through normal approval and release |

**Design areas to test:** accuracy, call-out pay, traceability, recovery; country, depot, project, engine, wave; person, assignment, depot, pay components; legal entity, pay group, cost centre, project; component, travel type, call-out, posting; period, cutoff, run date, depot deadline; hours, travel, call-out, approval, location; type, amount, project, approver; schema, country rules, agreements, constants; period, people, amount, reason; reason, person, amount, original reference; check, threshold, alert, owner; person, net change, call-out change, approver; account, holder, source, verification; amount, count, file, acknowledgment; wage type, project, account, document; report, period, jurisdiction, acknowledgment; payslip, change reason, language, mobile; case, severity, depot, owner, message; role, action, population, conflict; purpose, retention, location data, residency; interface, certificate, support, release; person, balances, year-to-date, allowances; scenario, route, authority, test date; on-time correct pay, late claims, duplicates prevented.

**Simulation:** act as Meera Iyer; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OW-HR07-DC-KPI01:** First-time-right pay = employees paid correctly and on time without correction / employees paid; pair with age of unknown payment status and unresolved inquiries. Baseline and target are not set.

**Trace:** OW-HR07-CAP01 → OW-HR07-VS01 → OW-HR07-DC-REQ01/02 → OW-HR07-ADR01 → OW-HR07-DC-EXP01 → OW-HR07-DC-T01 → OW-HR07-DC-KPI01. **OW-HR07-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/03-HR07-IND-industrials/0-The-Origin-Story/sprint/industrials-hr07-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR07 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/payroll-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr07-payroll.md) · [matching Notion HR07 page](https://app.notion.com/p/2a5d9ca53ccc45798115a4c12137c2c2).
