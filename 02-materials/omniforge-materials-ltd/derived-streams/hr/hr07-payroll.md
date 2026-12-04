# OMF-HR07 — Autonomous payroll

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OMF-HR07

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR07) and adapted to Materials; people, records and amounts are fictional. **Enterprise sponsors:** OMF-P05, OMF-P16. **Master anchors:** OMF-M03, OMF-M11, OMF-M18, OMF-M19. **Lead:** Ines Moreira.

**Teaching profile:** OmniForge Materials Ltd · 46,000 employees (fictional) · 31 countries.

### A — Understand (master 01–04)
**Mission:** **Pay every worker correctly, on time and explainably, and prove each stage.**
OmniForge Materials spans steel, cement, chemicals, mining and advanced materials in 31 countries with 46,000 employees. Quarry, kiln, plant and laboratory pay carries shift patterns, maintenance call-ins, allowances and site agreements.

**Incident:** A quarry worker supported an extra maintenance shift during a quarry-to-plant supply disruption. The approved time correction arrived after processing cutoff, the dashboard says the run completed, and the payment service then timed out on a related instruction.

**Personas and proposed decision rights:**
- **OMF-HR07-P01 — Ines Moreira, Global Payroll Transformation Executive:** Accuracy, controls, migration and employee trust. Name taken from the sprint or added for this synthetic case. Proposed domain design owner; sponsor approves funding.
- **OMF-HR07-P02 — Katrin Vogel, Country Payroll Lead:** Site agreements and statutory rules are protected. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OMF-HR07-P03 — Samuel Owusu, Quarry Worker:** A shift correction that appears and is explained. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OMF-HR07-P04 — Thomas van Dijk, Group Financial Controller or Sponsor:** Reconciled postings, liabilities and evidence. Same name as enterprise persona OMF-P02. Domain counterpart; validate authority during discovery.
- **OMF-HR07-P05 — Pedro Alves, Shift and Allowance Rules Lead:** Call-ins and plant premiums valued as agreed. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Resending everything may pay twice. Waiting without an owner leaves the worker short. Rerunning hides what was already released.

**Discovery questions:** Is the correction approved, calculated, released and settled? Retroactive in the next run or off-cycle now? Who may resubmit a timed-out instruction? What is the crew told, and by whom? Which site variations are local rules and which are habits?

**Today:** Site shift sheets are keyed into local payrolls; Call-ins are approved by phone; Corrections travel in supervisor emails; Each country reconciles in its own spreadsheet; Bank status is checked by hand; Site allowances have local names.

**Options:** retain and control local engines; move to one global template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OMF-HR07-CAP01 capability group:** input replication; time valuation; gross-to-net calculation; release control; posting and reconciliation; employee explanation.

**OMF-HR07-VS01 value stream:** Approved input → replicate → cutoff → calculate → check → approve → release → post and reconcile → explain.

**Information objects:** pay component; wage type; payroll period; time record; payroll result; payment instruction and acknowledgment; posting document. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central owns employment inputs; SAP SuccessFactors Employee Central Payroll calculates gross-to-net and statutory results; treasury authorizes disbursement; finance accepts postings. Country coverage must be verified. This is a proposed design, not a configured tenant.

**OMF-HR07-ADR01 (proposed):** Validate the correction, reconcile calculation, release and bank status separately, and pay any difference through a controlled retroactive or off-cycle route with an independent release.

### D — Transformation (master 13–16)
**OMF-HR07-DC-REQ01:** every payment instruction has one identity and a status backed by evidence. **OMF-HR07-DC-REQ02:** a rejected, missing or unknown item stays visible to an accountable owner.

**OMF-HR07-DC-EXP01 — delivery experiment:** with synthetic data, run one parallel cycle for a small population, replay the decision scenes, compare results person by person and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; payroll, treasury, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Late Shift Correction:** An approved quarry shift correction arrives after cutoff. The dashboard says the run completed and Nikhil asks why the amount is not on the payslip.
- **The Silent Bank:** The payment service times out after the instruction is sent. Nobody can say whether the bank accepted it.
- **Kiln Premium Mapping:** A new kiln premium is approved but its wage type mapping is missing two days before cutoff.

**OMF-HR07-DC-T01 test portfolio:** The Late Shift Correction; The Silent Bank; mid-period transfer; retroactive change; rejected replication; payment-to-posting mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Amount at stake | Expected handling |
|---|---|---|---|
| OMF-HR07-R01 | The Late Shift Correction | 240 | Validate the source and hold the claim until traced |
| OMF-HR07-R02 | The Silent Bank | 1,850 | Keep status explicit; no action without an owner |
| OMF-HR07-R03 | Mid-period transfer | 310 | Two dated segments that do not overlap |
| OMF-HR07-R04 | Rejected replication record | 95 | Block the affected record and notify the data owner |
| OMF-HR07-R05 | Clean record, comparison case | 2,400 | Proceed through normal approval and release |

**Design areas to test:** accuracy, timeliness, correction route, explanation; country, site, engine, agreement, wave; person, site, job, pay components, effective date; legal entity, pay group, cost centre, plant; component, wage type, premium, posting account; period, cutoff, run date, pay date, approver; hours, shift code, call-in, approval, site; payment type, amount, reason, approver; schema, rules, constants, statutory values; retro period, affected people, amount, recovery; reason, person, amount, link to original; check, threshold, alert, owner, status; person, net change, premium change, approver; account, holder, change source, verification; amount, count, file reference, acknowledgment; wage type, account, cost centre, document; report, period, submission, acknowledgment; payslip, change reason, language, kiosk access; case, severity, crew, owner, message; role, action, population, conflict; purpose, retention, access log, residency; interface, certificate, support level, release; person, balances, year-to-date, shift history; scenario, route, authority, last-good data; correct on-time pay, late corrections, off-cycle, breaks.

**Simulation:** act as Ines Moreira; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OMF-HR07-DC-KPI01:** First-time-right pay = employees paid correctly and on time without correction / employees paid; pair with age of unknown payment status and unresolved inquiries. Baseline and target are not set.

**Trace:** OMF-HR07-CAP01 → OMF-HR07-VS01 → OMF-HR07-DC-REQ01/02 → OMF-HR07-ADR01 → OMF-HR07-DC-EXP01 → OMF-HR07-DC-T01 → OMF-HR07-DC-KPI01. **OMF-HR07-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/02-HR07-MAT-materials/0-The-Origin-Story/sprint/materials-payroll-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR07 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR07-APE7-Architecting-Autonomous-Payroll-Enterprises/payroll-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr07-payroll.md) · [matching Notion HR07 page](https://app.notion.com/p/a188952438bd4e31a6325f93ce3efb0a).
