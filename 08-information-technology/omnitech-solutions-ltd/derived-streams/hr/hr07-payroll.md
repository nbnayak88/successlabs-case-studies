# OTS-HR07 — Autonomous payroll

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OTS-HR07

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR07) and adapted to Information Technology; people, records and amounts are fictional. **Enterprise sponsors:** OTS-P06, OTS-P07, OTS-P13. **Master anchors:** OTS-M03, OTS-M09, OTS-M11, OTS-M18. **Lead:** Meera Iyer.

**Teaching profile:** OmniTech Solutions Ltd · 98,000 employees (fictional) · 41 countries.

### A — Understand (master 01–04)
**Mission:** **Pay every worker correctly, on time and explainably, and prove each stage.**
OmniTech Solutions delivers cloud, software, cybersecurity, AI and managed services in 41 countries with 98,000 employees. Pay includes on-call and incident shifts, remote-work allowances, equity-linked items and frequent cross-border moves.

**Incident:** A managed-service engineer’s approved incident-shift allowance arrived after payroll cutoff while the original bank instruction had unknown status, and someone asked for an immediate resend.

**Personas and proposed decision rights:**
- **OTS-HR07-P01 — Meera Iyer, Global Payroll Transformation Executive:** Accuracy, controls, migration and employee trust. Name taken from the sprint or added for this synthetic case. Proposed domain design owner; sponsor approves funding.
- **OTS-HR07-P02 — Isabel Cruz, Country Payroll Lead:** Local tax and employment rules are applied. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OTS-HR07-P03 — Mina Park, Managed-Service Engineer:** Incident pay that is fast, correct and explained. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OTS-HR07-P04 — David Chen, Group Financial Controller or Sponsor:** Reconciled postings, liabilities and evidence. Same name as enterprise persona OTS-P02. Domain counterpart; validate authority during discovery.
- **OTS-HR07-P05 — Laura Benedetti, On-Call and Allowance Rules Lead:** Incident and standby time valued from approvals. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** A fast resend may duplicate. Waiting without an owner damages trust. Automation that retries by default makes the risk larger.

**Discovery questions:** What happened to the original instruction? Which correction route and period? What may automation retry? Which country pays a remote worker? How does a worker challenge a status?

**Today:** On-call data comes from ticket tools; Remote work moves are known late; Equity and benefit files arrive separately; Integrations retry automatically; Country vendors report in different formats; Engineers raise pay issues as chat messages.

**Options:** retain and control local engines; move to one global template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OTS-HR07-CAP01 capability group:** input replication; time valuation; gross-to-net calculation; release control; posting and reconciliation; employee explanation.

**OTS-HR07-VS01 value stream:** Approved input → replicate → cutoff → calculate → check → approve → release → post and reconcile → explain.

**Information objects:** pay component; wage type; payroll period; time record; payroll result; payment instruction and acknowledgment; posting document. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment inputs; SAP SuccessFactors Employee Central Payroll calculates gross-to-net and statutory results; treasury authorizes disbursement; finance accepts postings. Country coverage must be verified. This is a proposed design, not a configured tenant.

**OTS-HR07-ADR01 (proposed):** Separate late-input correction from settlement reconciliation, give each an owner, hold any duplicate instruction and give the engineer an accessible explanation and challenge route.

### D — Transformation (master 13–16)
**OTS-HR07-DC-REQ01:** every payment instruction has one identity and a status backed by evidence. **OTS-HR07-DC-REQ02:** a rejected, missing or unknown item stays visible to an accountable owner.

**OTS-HR07-DC-EXP01 — delivery experiment:** with synthetic data, run one parallel cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; payroll, treasury, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Allowance After Cutoff:** An approved incident shift arrives after cutoff. The engineer asks for payment today.
- **Retry by Default:** An integration is set to retry failed payment calls and the last call timed out.
- **Working From Elsewhere:** An engineer reveals three months of work from another country one week before the run.

**OTS-HR07-DC-T01 test portfolio:** Allowance After Cutoff; Retry by Default; mid-period transfer; retroactive change; rejected replication; payment-to-posting mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Amount at stake | Expected handling |
|---|---|---|---|
| OTS-HR07-R01 | Allowance After Cutoff | 240 | Validate the source and hold the claim until traced |
| OTS-HR07-R02 | Retry by Default | 1,850 | Keep status explicit; no action without an owner |
| OTS-HR07-R03 | Mid-period transfer | 310 | Two dated segments that do not overlap |
| OTS-HR07-R04 | Rejected replication record | 95 | Block the affected record and notify the data owner |
| OTS-HR07-R05 | Clean record, comparison case | 2,400 | Proceed through normal approval and release |

**Design areas to test:** accuracy, explainability, human challenge, recovery; country, entity, remote-work policy, wave; person, location, assignment, pay components; legal entity, pay group, cost centre, client code; component, on-call, allowance, equity item; period, cutoff, run date, pay date; ticket, shift, hours, approval; type, amount, source file, approver; schema, rules, constants, social values; period, people, amount, reason; reason, person, amount, original; check, threshold, alert, owner; person, net change, explanation; account, holder, source, verification; amount, instruction ID, acknowledgment; wage type, account, project, document; report, period, jurisdiction, acknowledgment; payslip, change reason, language, challenge route; case, severity, owner, message; role, privileged action, population, conflict; purpose, logging, retention, residency; interface, API version, secret rotation, release; person, balances, year-to-date, equity history; scenario, route, authority, test date; correct pay, automation overrides, duplicates prevented.

**Simulation:** act as Meera Iyer; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OTS-HR07-DC-KPI01:** First-time-right pay = employees paid correctly and on time without correction / employees paid; pair with age of unknown payment status and unresolved inquiries. Baseline and target are not set.

**Trace:** OTS-HR07-CAP01 → OTS-HR07-VS01 → OTS-HR07-DC-REQ01/02 → OTS-HR07-ADR01 → OTS-HR07-DC-EXP01 → OTS-HR07-DC-T01 → OTS-HR07-DC-KPI01. **OTS-HR07-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/08-HR07-IT-information-technology/0-The-Origin-Story/sprint/information-technology-hr07-origin-story.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR07 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/payroll-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr07-payroll.md) · [matching Notion HR07 page](https://app.notion.com/p/3d0ce6de608981379b16df400df66d7f).
