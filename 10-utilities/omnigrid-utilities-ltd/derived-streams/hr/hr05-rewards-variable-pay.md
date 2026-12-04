# OGU-HR05 — Compensation and variable pay

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OGU-HR05

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR05) and adapted to Utilities; people, records and amounts are fictional. **Enterprise sponsors:** OGU-P04, OGU-P07, OGU-P08. **Master anchors:** OGU-M03, OGU-M09, OGU-M11, OGU-M18. **Lead:** Peter Okello — Global Rewards Transformation Director.

**Teaching profile:** OmniGrid Utilities Ltd · 38,000 staff (fictional) · 17 countries.

### A — Understand (master 01–04)
**Mission:** **Reward performance while protecting safety and service reliability, equity, compliance and affordability.**
OmniGrid Utilities is a fictional utility with 38,000 staff across 17 countries, covering generation, networks, retail energy and water services. Crews, control rooms and customer teams work under agreements, call-out rules and incentive plans.

**Incident:** A crew bonus is proposed for faster restoration. The headline improvement has no comparable baseline, the time data is incomplete and a synthetic plan also awards points for low incident counts, which could discourage reporting. These facts are teaching fiction.

**Personas and proposed decision rights:**
- **OGU-HR05-P01 — Peter Okello, Global Rewards Transformation Director:** One reward approach crews trust. Synthetic character added for this case. Proposed domain design owner; sponsor approves funding.
- **OGU-HR05-P02 — Marcus Okoro, Network Operations President:** Recognition for difficult field work. Same name as enterprise persona OGU-P08. Domain counterpart; validate authority during discovery.
- **OGU-HR05-P03 — Marta Nowak, Pay Equity and Inclusion Lead:** Differences between field, retail and water roles. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OGU-HR05-P04 — Colin Ward, Depot Manager and Workforce Representative:** Reporting without penalty. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OGU-HR05-P05 — David Chen, Group CFO:** A defined plan and verified eligibility. Same name as enterprise persona OGU-P02. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Paying on speed alone is popular. Dropping recognition ignores real effort. A balanced evidence and approval gate takes longer than the storm season allows.

**Discovery questions:** Pay on speed alone, abandon recognition or redesign the evidence and approval gate? Which restoration target and population are defined? Can any reward depend on incident counts? How are call-out and emergency payments kept separate from incentives? What may an agent flag about crews, and what must people decide?

**Today:** Restoration targets have unresolved definitions; Call-out pay and incentives are mixed in spreadsheets; Low incident counts earn points in some places; Crew time data is incomplete; Regional agreements differ; Field staff rarely see their statements.

**Options:** retain and control existing local practice; impose a uniform template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OGU-HR05-CAP01 capability group:** reward policy; eligibility; merit planning; incentive calculation; equity review.

**OGU-HR05-VS01 value stream:** Budget → eligibility → recommendation → equity and safety review → approve → publish → reconcile.

**Information objects:** pay range; currency; eligible service segment; goal weight; achievement; payout; approval. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Compensation plans base-pay changes; Variable Pay calculates governed incentives; payroll calculates and pays net entitlements; Finance owns accrual controls. This is a proposed design, not a configured tenant.

**OGU-HR05-ADR01 (proposed):** Define the plan and baseline, make the review reporting-safe, verify eligibility before approval and keep gross approval distinct from payment, using SAP SuccessFactors Compensation, Variable Pay and Rewards and Recognition.

### D — Transformation (master 13–16)
**OGU-HR05-DC-REQ01:** every in-scope reward change has a unique reference, authorized decision, effective date and traceable payroll outcome. **OGU-HR05-DC-REQ02:** a rejected, held or delayed award stays visible to an accountable owner.

**OGU-HR05-DC-EXP01 — delivery experiment:** with synthetic data, run one network region, one water-services population and one retail population. Replay the decision scenes, compare outcomes and collect worker feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the safety owner, payroll and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Speed Without a Baseline:** A crew bonus is proposed from faster restoration with incomplete time data and an undefined target.
- **Points for Quiet:** A plan awards points for low incident counts and near-miss reports fall.
- **Crew Across Regions:** A technician supports another region mid-period and appears in two regional plans.

**OGU-HR05-DC-T01 test portfolio:** Speed Without a Baseline; Points for Quiet; mid-period transfer; currency change; over-budget exception; statement-to-payroll mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Proposed award | Expected handling |
|---|---|---|---|
| OGU-HR05-R01 | Speed Without a Baseline | 1,000 | Hold for safety review |
| OGU-HR05-R02 | Points for Quiet | 1,200 | Recheck eligibility and proration |
| OGU-HR05-R03 | Mid-period transfer | 900 | Two dated segments that do not overlap |
| OGU-HR05-R04 | Currency rate version differs | 800 | Hold until one rate version is approved |
| OGU-HR05-R05 | Clean record, comparison case | 1,100 | Proceed through normal approval |

**Design areas to test:** purpose, pay elements, safety, reliability, customer, affordability; job family, grade, range, currency, validity date; plan, agreement, region, service dates, reason; person, assignment, call-out basis, salary; regional pool, currency, rate date, owner; rating, range position, minimum, maximum; fields, visibility, instructions, deadline; steps, approver, delegate, due date; plan, basis, target, component, formula; goal, weight, direction, baseline, certifier; segment, dates, plan, factor; cap, override, reason, approver; event, status, scope, decision, evidence date; period, rating, status, source form; group, factor, difference, sample size; currency pair, rate, date, version; amounts, explanation, status, query route; person, gross amount, currency, wage item, version; role, population, field, export; purpose, retention, access log, residency; program, category, level, budget, approver; points, value, balance, redemption, country; mechanic, purpose, behaviour, opt-out, review date; person, element, amount, currency, period; cycle time, budget use, reconciliation, equity, reporting trend.

**Simulation:** act as Peter Okello; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OGU-HR05-DC-KPI01:** Approved-to-paid reconciliation = matched approved award amounts / total approved award amounts; pair with unexplained pay differences and planning time. Baseline and target are not set.

**Trace:** OGU-HR05-CAP01 → OGU-HR05-VS01 → OGU-HR05-DC-REQ01/02 → OGU-HR05-ADR01 → OGU-HR05-DC-EXP01 → OGU-HR05-DC-T01 → OGU-HR05-DC-KPI01. **OGU-HR05-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/10-HR05-UT-utilities/0-The-Origin-Story/sprint/utilities-hr05-origin-story.md) (its own REQ/EXP/T identifiers are unchanged; this case uses the DC- prefix) · [HR05 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/compensation-rewards-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr05-rewards-variable-pay.md) · [matching Notion HR05 page](https://app.notion.com/p/3d0ce6de608981c1aaecf053a62e3510).
