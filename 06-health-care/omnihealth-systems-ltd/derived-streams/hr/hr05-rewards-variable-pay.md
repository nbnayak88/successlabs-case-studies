# OHS-HR05 — Compensation and variable pay

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OHS-HR05

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR05) and adapted to Health Care; people, records and amounts are fictional. **Enterprise sponsors:** OHS-P03, OHS-P06, OHS-P07. **Master anchors:** OHS-M03, OHS-M11, OHS-M18, OHS-M19. **Lead:** Daniel Okoro — Global Rewards Transformation Director.

**Teaching profile:** OmniHealth Systems Ltd · 126,000 staff (fictional) · 19 countries.

### A — Understand (master 01–04)
**Mission:** **Reward performance while protecting patient safety and quality, equity, compliance and affordability.**
OmniHealth Systems is a fictional enterprise of 126,000 staff in 19 countries, with hospitals, clinics, diagnostic centres, pharmacy, digital health and research. Scarce clinical skills, shift patterns and professional agreements shape pay.

**Incident:** A retention award for a diagnostic team cites fast turnaround and fits the budget. The measure ignores service mix, one transferred worker appears on both facility worksheets and a proposed row is labelled paid with no payroll confirmation. These facts are teaching fiction.

**Personas and proposed decision rights:**
- **OHS-HR05-P01 — Daniel Okoro, Global Rewards Transformation Director:** One fair approach across professions. Synthetic character added for this case. Proposed domain design owner; sponsor approves funding.
- **OHS-HR05-P02 — Dr. Arjun Mehta, Chief Clinical Operations Officer:** Keeping scarce teams staffed. Same name as enterprise persona OHS-P04. Domain counterpart; validate authority during discovery.
- **OHS-HR05-P03 — Helen Park, Pay Equity and Inclusion Lead:** Differences across professions and shifts. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OHS-HR05-P04 — Aaliyah Grant, Ward Manager and Staff Representative:** Night and shift staff treated fairly. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OHS-HR05-P05 — Michael Chen, Group CFO:** Budget and paid status that are true. Same name as enterprise persona OHS-P02. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Approving while funds remain is easy. Refusing any differentiation loses people. Examining evidence and equity takes time during a shortage.

**Discovery questions:** Approve because funds remain, refuse differentiation or examine evidence and equity? Which measures may never be used to pay clinical staff? How is service mix and shift pattern considered? When may a row be called paid? What may an agent flag about staff pay, and what must people decide?

**Today:** Retention awards are decided case by case; Turnaround measures ignore service mix; Transferred staff appear on two sheets; Professional and shift agreements are applied by hand; Proposed and paid are confused in spreadsheets; Recognition favours day teams.

**Options:** retain and control existing local practice; impose a uniform template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OHS-HR05-CAP01 capability group:** reward policy; eligibility; merit planning; incentive calculation; equity review.

**OHS-HR05-VS01 value stream:** Budget → eligibility → recommendation → equity and safety review → approve → publish → reconcile.

**Information objects:** pay range; currency; eligible service segment; goal weight; achievement; payout; approval. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Compensation plans base-pay changes; Variable Pay calculates governed incentives; payroll calculates and pays net entitlements; Finance owns accrual controls. This is a proposed design, not a configured tenant.

**OHS-HR05-ADR01 (proposed):** Examine evidence, comparison across roles and working patterns, correct the duplicate, keep proposed, approved and paid distinct and require a bounded human approval, using SAP SuccessFactors Compensation, Variable Pay and Rewards and Recognition.

### D — Transformation (master 13–16)
**OHS-HR05-DC-REQ01:** every in-scope reward change has a unique reference, authorized decision, effective date and traceable payroll outcome. **OHS-HR05-DC-REQ02:** a rejected, held or delayed award stays visible to an accountable owner.

**OHS-HR05-DC-EXP01 — delivery experiment:** with synthetic data, run one hospital, one diagnostic-centre population and one research population. Replay the decision scenes, compare outcomes and collect worker feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the safety owner, payroll and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Speed Without Context:** A retention award rests on faster turnaround with no service-mix adjustment while a patient-safety review is open.
- **On Two Facility Sheets:** A transferred worker appears on both worksheets and a proposed row is labelled paid.
- **Thank-You Becomes a Ranking:** A hospital publishes a recognition leaderboard and incident reports fall on the lowest-ranked wards.

**OHS-HR05-DC-T01 test portfolio:** Speed Without Context; On Two Facility Sheets; mid-period transfer; currency change; over-budget exception; statement-to-payroll mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Proposed award | Expected handling |
|---|---|---|---|
| OHS-HR05-R01 | Speed Without Context | 1,000 | Hold for safety review |
| OHS-HR05-R02 | On Two Facility Sheets | 1,200 | Recheck eligibility and proration |
| OHS-HR05-R03 | Mid-period transfer | 900 | Two dated segments that do not overlap |
| OHS-HR05-R04 | Currency rate version differs | 800 | Hold until one rate version is approved |
| OHS-HR05-R05 | Clean record, comparison case | 1,100 | Proceed through normal approval |

**Design areas to test:** purpose, pay elements, patient safety, retention, equity; profession, grade, range, currency, validity date; plan, profession, facility, service dates, reason; person, assignment, shift pattern, salary, basis; facility and service pool, currency, rate date, owner; rating, range position, minimum, maximum; fields, visibility, instructions, deadline; steps, approver, delegate, due date; plan, basis, target, component, formula; goal, weight, direction, actual, certifier; segment, dates, plan, factor; cap, override, reason, approver; event, status, scope, decision, evidence date; period, rating, status, source form; group, factor, difference, sample size; currency pair, rate, date, version; amounts, explanation, status, query route; person, gross amount, currency, wage item, version; role, population, field, export; purpose, retention, access log, residency; program, category, level, budget, approver; points, value, balance, redemption, country; mechanic, purpose, behaviour, opt-out, review date; person, element, amount, currency, period; cycle time, budget use, reconciliation, equity, reach.

**Simulation:** act as Daniel Okoro; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OHS-HR05-DC-KPI01:** Approved-to-paid reconciliation = matched approved award amounts / total approved award amounts; pair with unexplained pay differences and planning time. Baseline and target are not set.

**Trace:** OHS-HR05-CAP01 → OHS-HR05-VS01 → OHS-HR05-DC-REQ01/02 → OHS-HR05-ADR01 → OHS-HR05-DC-EXP01 → OHS-HR05-DC-T01 → OHS-HR05-DC-KPI01. **OHS-HR05-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/06-HR05-HC-health-care/0-The-Origin-Story/sprint/health-care-rewards-performance-evolution-sprint.md) (its own REQ/EXP/T identifiers are unchanged; this case uses the DC- prefix) · [HR05 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/compensation-rewards-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr05-rewards-variable-pay.md) · [matching Notion HR05 page](https://app.notion.com/p/3d0ce6de608981a48467e5ffce2c5e47).
