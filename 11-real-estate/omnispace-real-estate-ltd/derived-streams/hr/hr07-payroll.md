# OSP-HR07 — Autonomous payroll

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OSP-HR07

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR07) and adapted to Real Estate; people, records and amounts are fictional. **Enterprise sponsors:** OSP-P06, OSP-P07, OSP-P14. **Master anchors:** OSP-M03, OSP-M10, OSP-M11, OSP-M18. **Lead:** Meera Iyer.

**Teaching profile:** OmniSpace Real Estate Ltd · 19,000 employees (fictional) · 24 countries.

### A — Understand (master 01–04)
**Mission:** **Pay every worker correctly, on time and explainably, and prove each stage.**
OmniSpace Real Estate develops, manages and operates property in 24 countries with 19,000 employees. Payroll spans facilities, security, cleaning, leasing, development and corporate staff, with several payroll systems and regional groupings.

**Incident:** After an approved retroactive allowance correction for a property team, the calculation completed but the payment interface timed out. The payment reference appears in an outbound file with no final acknowledgment.

**Personas and proposed decision rights:**
- **OSP-HR07-P01 — Meera Iyer, Global Payroll Transformation Executive:** Accuracy, controls, migration and employee trust. Name taken from the sprint or added for this synthetic case. Proposed domain design owner; sponsor approves funding.
- **OSP-HR07-P02 — Elisa Marino, Country Payroll Lead:** Regional statutory rules are protected. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OSP-HR07-P03 — Daniel Okoro, Property Team Member:** A retroactive amount that arrives once and is explained. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OSP-HR07-P04 — David Chen, Group Financial Controller or Sponsor:** Reconciled postings, liabilities and evidence. Same name as enterprise persona OSP-P02. Domain counterpart; validate authority during discovery.
- **OSP-HR07-P05 — Anders Holm, Site Time and Allowance Rules Lead:** Client-site shifts and allowances valued as agreed. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Rerunning may double pay. Declaring it paid may leave people short. Holding replay needs a clear owner and an honest message.

**Discovery questions:** Rerun, declare paid, or hold? What proves the bank outcome? Which of six payrolls moves first? How are client-site allowances approved? How do frontline staff get an answer?

**Today:** Six payroll systems with different calendars; Seven regional groupings with manual handoffs; Client-site hours arrive late; Allowances are keyed from emails; Reconciliation is weak and after close; Frontline staff query through supervisors.

**Options:** retain and control local engines; move to one global template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OSP-HR07-CAP01 capability group:** input replication; time valuation; gross-to-net calculation; release control; posting and reconciliation; employee explanation.

**OSP-HR07-VS01 value stream:** Approved input → replicate → cutoff → calculate → check → approve → release → post and reconcile → explain.

**Information objects:** pay component; wage type; payroll period; time record; payroll result; payment instruction and acknowledgment; posting document. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment inputs; SAP SuccessFactors Employee Central Payroll calculates gross-to-net and statutory results; treasury authorizes disbursement; finance accepts postings. Country coverage must be verified. This is a proposed design, not a configured tenant.

**OSP-HR07-ADR01 (proposed):** Hold replay, have the payroll controller reconcile reference, approved input and payment outcome, and give employees an honest status with an escalation contact.

### D — Transformation (master 13–16)
**OSP-HR07-DC-REQ01:** every payment instruction has one identity and a status backed by evidence. **OSP-HR07-DC-REQ02:** a rejected, missing or unknown item stays visible to an accountable owner.

**OSP-HR07-DC-EXP01 — delivery experiment:** with synthetic data, run one parallel cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; payroll, treasury, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **No Acknowledgment:** The payment reference is in the outbound file, no acknowledgment exists and a rerun is requested.
- **Client Hours Late:** A client approves security shift hours the day after cutoff.
- **Two Calendars:** A transferred cleaner falls between two regional payroll calendars and expects pay this week.

**OSP-HR07-DC-T01 test portfolio:** No Acknowledgment; Client Hours Late; mid-period transfer; retroactive change; rejected replication; payment-to-posting mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Amount at stake | Expected handling |
|---|---|---|---|
| OSP-HR07-R01 | No Acknowledgment | 240 | Validate the source and hold the claim until traced |
| OSP-HR07-R02 | Client Hours Late | 1,850 | Keep status explicit; no action without an owner |
| OSP-HR07-R03 | Mid-period transfer | 310 | Two dated segments that do not overlap |
| OSP-HR07-R04 | Rejected replication record | 95 | Block the affected record and notify the data owner |
| OSP-HR07-R05 | Clean record, comparison case | 2,400 | Proceed through normal approval and release |

**Design areas to test:** accuracy, one meaning of paid, evidence, recovery; country, region, current system, wave; person, property, assignment, pay components; legal entity, pay group, property, client code; component, site allowance, shift, account; period, cutoff, client deadline, pay date; hours, site, shift, client approval; type, amount, reason, approver; schema, rules, constants, statutory values; period, people, amount, reason; reason, person, amount, original; check, threshold, alert, owner; person, net change, allowance change; account, holder, source, verification; reference, amount, outbound file, acknowledgment; wage type, property, account, document; report, period, submission, acknowledgment; payslip, change reason, language, shared device; case, severity, property, owner, message; role, action, region, conflict; purpose, client sharing, retention, residency; interface, certificate, support, release; person, balances, year-to-date, history; scenario, route, authority, test date; correct pay, unknown aged, manual handoffs.

**Simulation:** act as Meera Iyer; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OSP-HR07-DC-KPI01:** First-time-right pay = employees paid correctly and on time without correction / employees paid; pair with age of unknown payment status and unresolved inquiries. Baseline and target are not set.

**Trace:** OSP-HR07-CAP01 → OSP-HR07-VS01 → OSP-HR07-DC-REQ01/02 → OSP-HR07-ADR01 → OSP-HR07-DC-EXP01 → OSP-HR07-DC-T01 → OSP-HR07-DC-KPI01. **OSP-HR07-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/11-HR07-RE-real-estate/0-The-Origin-Story/sprint/real-estate-payroll-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR07 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/payroll-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr07-payroll.md) · [matching Notion HR07 page](https://app.notion.com/p/3cdce6de608981148fd1fb697b7853cb).
