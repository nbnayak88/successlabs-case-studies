# ODG-HR05 — Compensation and variable pay

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — ODG-HR05

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR05) and adapted to Consumer Staples; people, records and amounts are fictional. **Enterprise sponsors:** ODG-P06, ODG-P09, ODG-P10. **Master anchors:** ODG-M03, ODG-M11, ODG-M18, ODG-M19. **Lead:** Anil Kumar — Global Rewards Transformation Director.

**Teaching profile:** OmniDaily Consumer Goods Ltd · 84,000 employees (fictional) · 57 countries.

### A — Understand (master 01–04)
**Mission:** **Reward performance while protecting food safety and quality, equity, compliance and affordability.**
OmniDaily Consumer Goods is a fictional enterprise of 84,000 employees across 57 countries, with factories, distribution centres and distributors. Corporate, commercial, manufacturing, supply-chain and frontline roles are rewarded differently.

**Incident:** A plant-to-commercial transfer is under review. Two local worksheets each propose a full-period award, the worker changed roles mid-year and the applicable plan terms have not been confirmed. These facts are teaching fiction.

**Personas and proposed decision rights:**
- **ODG-HR05-P01 — Anil Kumar, Global Rewards Transformation Director:** One governed cycle across brands. Synthetic character added for this case. Proposed domain design owner; sponsor approves funding.
- **ODG-HR05-P02 — Margaret Hill, Supply Chain President:** Reward for delivering peak volume. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **ODG-HR05-P03 — Carlos Mendes, Pay Equity and Inclusion Lead:** Factory and commercial differences explained. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **ODG-HR05-P04 — Grace Njoroge, Line Manager and Workforce Representative:** Rules factory staff can follow. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **ODG-HR05-P05 — James Whitfield, Group CFO:** One award funded once. Same name as enterprise persona ODG-P02. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Honouring both sheets overpays. Taking one annual snapshot ignores part of the work. Confirming terms and segments delays the cycle.

**Discovery questions:** Accept both claims, take a snapshot or apply policy-based segments? Which plan terms are confirmed for each segment? Does a volume target survive a quality hold? Who approves the combined award and the budget? What may an agent flag about duplicates, and what must people decide?

**Today:** Local worksheets overlap for people who move; Volume bonuses ignore quality holds until later; Seasonal eligibility differs by market; Commercial and factory plans use different calendars; Distributor-facing incentives are tracked by hand; Budget approval and payroll input drift apart.

**Options:** retain and control existing local practice; impose a uniform template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**ODG-HR05-CAP01 capability group:** reward policy; eligibility; merit planning; incentive calculation; equity review.

**ODG-HR05-VS01 value stream:** Budget → eligibility → recommendation → equity and quality review → approve → publish → reconcile.

**Information objects:** pay range; currency; eligible service segment; goal weight; achievement; payout; approval. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Compensation plans base-pay changes; Variable Pay calculates governed incentives; payroll calculates and pays net entitlements; Finance owns accrual controls. This is a proposed design, not a configured tenant.

**ODG-HR05-ADR01 (proposed):** Apply policy-based assignment segments with confirmed plan terms, one approval and one reconciled handoff, using SAP SuccessFactors Compensation, Variable Pay and Rewards and Recognition.

### D — Transformation (master 13–16)
**ODG-HR05-DC-REQ01:** every in-scope reward change has a unique reference, authorized decision, effective date and traceable payroll outcome. **ODG-HR05-DC-REQ02:** a rejected, held or delayed award stays visible to an accountable owner.

**ODG-HR05-DC-EXP01 — delivery experiment:** with synthetic data, run one factory, one distribution population and one commercial population. Replay the decision scenes, compare outcomes and collect worker feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the quality owner, payroll and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Volume Met, Batch Held:** A factory meets volume while a product quality hold is still open and statements are due.
- **Plant to Commercial:** Two worksheets each propose a full-period award for one transferred worker.
- **Season-Peak Recognition:** A line launches points for output, and quality deviation reports fall in the same weeks.

**ODG-HR05-DC-T01 test portfolio:** Volume Met, Batch Held; Plant to Commercial; mid-period transfer; currency change; over-budget exception; statement-to-payroll mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Proposed award | Expected handling |
|---|---|---|---|
| ODG-HR05-R01 | Volume Met, Batch Held | 1,000 | Hold for quality review |
| ODG-HR05-R02 | Plant to Commercial | 1,200 | Recheck eligibility and proration |
| ODG-HR05-R03 | Mid-period transfer | 900 | Two dated segments that do not overlap |
| ODG-HR05-R04 | Currency rate version differs | 800 | Hold until one rate version is approved |
| ODG-HR05-R05 | Clean record, comparison case | 1,100 | Proceed through normal approval |

**Design areas to test:** purpose, pay elements, quality, service, affordability; job family, grade, range, currency, validity date; plan, assignment, season, service dates, reason; person, assignment, contract type, salary, basis; brand and plant pool, currency, rate date, owner; rating, range position, minimum, maximum; fields, visibility, instructions, deadline; steps, approver, delegate, due date; plan, basis, target, component, formula; goal, weight, direction, actual, certifier; segment, dates, plan, factor; cap, override, reason, approver; event, status, scope, decision, evidence date; period, rating, status, source form; group, factor, difference, sample size; currency pair, rate, date, version; amounts, explanation, status, query route; person, gross amount, currency, wage item, version; role, population, field, export; purpose, retention, access log, residency; program, category, level, budget, approver; points, value, balance, redemption, country; mechanic, purpose, behaviour, opt-out, review date; person, element, amount, currency, period; cycle time, budget use, reconciliation, equity, reach.

**Simulation:** act as Anil Kumar; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**ODG-HR05-DC-KPI01:** Approved-to-paid reconciliation = matched approved award amounts / total approved award amounts; pair with unexplained pay differences and planning time. Baseline and target are not set.

**Trace:** ODG-HR05-CAP01 → ODG-HR05-VS01 → ODG-HR05-DC-REQ01/02 → ODG-HR05-ADR01 → ODG-HR05-DC-EXP01 → ODG-HR05-DC-T01 → ODG-HR05-DC-KPI01. **ODG-HR05-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/05-HR05-CS-consumer-staples/0-The-Origin-Story/sprint/consumer-staples-hr05-origin-evolution-sprint.md) (its own REQ/EXP/T identifiers are unchanged; this case uses the DC- prefix) · [HR05 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/compensation-rewards-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr05-rewards-variable-pay.md) · [matching Notion HR05 page](https://app.notion.com/p/3d0ce6de608981e786e4d3aab23e24a7).
