# OVC-HR05 — Compensation and variable pay

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OVC-HR05

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR05) and adapted to Consumer Discretionary; people, records and amounts are fictional. **Enterprise sponsors:** OVC-P04, OVC-P05, OVC-P08, OVC-P09, OVC-P10, OVC-P16. **Master anchors:** OVC-M03, OVC-M09, OVC-M10, OVC-M15, OVC-M18. **Lead:** Daniel Weber — Head of Rewards and Performance.

**Teaching profile:** OmniVibe Consumer Ltd · 72,000 employees (fictional) · 48 countries.

### A — Understand (master 01–04)
**Mission:** **Reward performance while protecting customer conduct and service, equity, compliance and affordability.**
OmniVibe Consumer is a fictional group of 72,000 employees across 48 countries, with owned and franchised stores, e-commerce sites and fulfilment centres. Store, digital and fulfilment teams are paid under different employers, rosters and incentive rules.

**Incident:** A proposed sales award spans two stores. Returns were delayed, and the associate transferred during the award period. The high sales total settles neither eligibility nor good service. These facts are teaching fiction.

**Personas and proposed decision rights:**
- **OVC-HR05-P01 — Daniel Weber, Head of Rewards and Performance:** Awards that hold up after returns. Same name as enterprise persona OVC-P10. Proposed domain design owner; sponsor approves funding.
- **OVC-HR05-P02 — Peter Lang, Retail Region President:** Fast visible rewards before peak. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OVC-HR05-P03 — Sunita Rao, Pay Equity and Inclusion Lead:** Part-time and seasonal staff treated fairly. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OVC-HR05-P04 — Nikhil Das, Store Associate and Workforce Representative:** A rule associates can understand. Same name as enterprise persona OVC-P16. Domain counterpart; validate authority during discovery.
- **OVC-HR05-P05 — Adrian Tan, Group CFO:** Margin and accrual that reconcile. Same name as enterprise persona OVC-P02. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Paying on raw sales is simple and can reward mis-selling. One universal rule ignores franchise and local employment. Waiting for every return delays earned reward.

**Discovery questions:** Pay on raw sales, apply a universal rule or use documented eligibility with safeguards? When do returns count, and was that rule known in advance? Who is the employer and approver in a franchise store? How is a transfer between stores shared? What may an agent flag about selling behaviour, and what must people decide?

**Today:** Sales awards are calculated before returns settle; Store transfers are prorated by hand; Franchise and owned-store rules are mixed; Part-time eligibility differs by market; Digital and store teams compete for the same sale; Payroll queries repeat every peak.

**Options:** retain and control existing local practice; impose a uniform template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OVC-HR05-CAP01 capability group:** reward policy; eligibility; merit planning; incentive calculation; equity review.

**OVC-HR05-VS01 value stream:** Budget → eligibility → recommendation → equity and service review → approve → publish → reconcile.

**Information objects:** pay range; currency; eligible service segment; goal weight; achievement; payout; approval. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Compensation plans base-pay changes; Variable Pay calculates governed incentives; payroll calculates and pays net entitlements; Finance owns accrual controls. This is a proposed design, not a configured tenant.

**OVC-HR05-ADR01 (proposed):** Pay from documented eligibility with service safeguards and a stated returns rule, prorate transfers, keep franchise scope explicit and reconcile to payroll, using SAP SuccessFactors Compensation, Variable Pay and Rewards and Recognition.

### D — Transformation (master 13–16)
**OVC-HR05-DC-REQ01:** every in-scope reward change has a unique reference, authorized decision, effective date and traceable payroll outcome. **OVC-HR05-DC-REQ02:** a rejected, held or delayed award stays visible to an accountable owner.

**OVC-HR05-DC-EXP01 — delivery experiment:** with synthetic data, run one store region, one fulfilment population and one e-commerce population. Replay the decision scenes, compare outcomes and collect worker feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the service owner, payroll and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Returns After the Award:** A high sales total is proposed before delayed returns and complaints are reviewed.
- **Two Stores, One Associate:** An associate transfers mid-period and both stores claim the sales.
- **Recognition That Became a Sales Race:** A public ranking drives pushy selling and complaints go unrecorded.

**OVC-HR05-DC-T01 test portfolio:** Returns After the Award; Two Stores, One Associate; mid-period transfer; currency change; over-budget exception; statement-to-payroll mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Proposed award | Expected handling |
|---|---|---|---|
| OVC-HR05-R01 | Returns After the Award | 1,000 | Hold for service review |
| OVC-HR05-R02 | Two Stores, One Associate | 1,200 | Recheck eligibility and proration |
| OVC-HR05-R03 | Mid-period transfer | 900 | Two dated segments that do not overlap |
| OVC-HR05-R04 | Currency rate version differs | 800 | Hold until one rate version is approved |
| OVC-HR05-R05 | Clean record, comparison case | 1,100 | Proceed through normal approval |

**Design areas to test:** purpose, pay elements, service, margin, fairness; job family, grade, range, currency, validity date; plan, employer, store, service dates, reason; person, store, contract hours, salary, basis; brand and region pool, currency, rate date, owner; rating, range position, minimum, maximum; fields, visibility, instructions, deadline; steps, approver, delegate, due date; plan, basis, target, component, formula; goal, weight, direction, actual, certifier; segment, dates, plan, factor; cap, override, reason, approver; event, status, scope, decision, evidence date; period, rating, status, source form; group, factor, difference, sample size; currency pair, rate, date, version; amounts, explanation, status, query route; person, gross amount, currency, wage item, version; role, population, field, export; purpose, retention, access log, residency; program, category, level, budget, approver; points, value, balance, redemption, country; mechanic, purpose, behaviour, opt-out, review date; person, element, amount, currency, period; cycle time, budget use, reconciliation, equity, reach.

**Simulation:** act as Daniel Weber; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OVC-HR05-DC-KPI01:** Approved-to-paid reconciliation = matched approved award amounts / total approved award amounts; pair with unexplained pay differences and planning time. Baseline and target are not set.

**Trace:** OVC-HR05-CAP01 → OVC-HR05-VS01 → OVC-HR05-DC-REQ01/02 → OVC-HR05-ADR01 → OVC-HR05-DC-EXP01 → OVC-HR05-DC-T01 → OVC-HR05-DC-KPI01. **OVC-HR05-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/04-HR05-CD-consumer-discretionary/0-The-Origin-Story/sprint/consumer-discretionary-hr05-origin-evolution-sprint.md) (its own REQ/EXP/T identifiers are unchanged; this case uses the DC- prefix) · [HR05 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/compensation-rewards-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr05-rewards-variable-pay.md) · [matching Notion HR05 page](https://app.notion.com/p/3d0ce6de60898117b85ac6235309b6a5).
