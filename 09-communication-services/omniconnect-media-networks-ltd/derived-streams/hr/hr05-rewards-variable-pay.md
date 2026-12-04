# OCN-HR05 — Compensation and variable pay

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OCN-HR05

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR05) and adapted to Communication Services; people, records and amounts are fictional. **Enterprise sponsors:** OCN-P04, OCN-P07, OCN-P08. **Master anchors:** OCN-M03, OCN-M09, OCN-M11, OCN-M18. **Lead:** Adebayo Ojo — Global Rewards Transformation Director.

**Teaching profile:** OmniConnect Media Networks Ltd · 62,000 employees (fictional) · 28 countries.

### A — Understand (master 01–04)
**Mission:** **Reward performance while protecting service activation and customer conduct, equity, compliance and affordability.**
OmniConnect Media Networks is a fictional enterprise of 62,000 employees across 28 countries, spanning connectivity, media and digital services. Sales, field network and creative teams are paid under different plans and agreements.

**Incident:** An enterprise sales bonus counts a connectivity contract as activated while the service owner still records partial fulfilment. The sale is valid, part of the service is unavailable and the policy requires verified activation for one component. These facts are teaching fiction.

**Personas and proposed decision rights:**
- **OCN-HR05-P01 — Adebayo Ojo, Global Rewards Transformation Director:** One rule from sale to verified service. Synthetic character added for this case. Proposed domain design owner; sponsor approves funding.
- **OCN-HR05-P02 — Arjun Mehta, Chief Network Officer:** Recognition that does not rush activation. Same name as enterprise persona OCN-P04. Domain counterpart; validate authority during discovery.
- **OCN-HR05-P03 — Silvia Greco, Pay Equity and Inclusion Lead:** Differences between sales, field and creative staff. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OCN-HR05-P04 — Dana Levi, Field Team Manager and Employee Representative:** Appeal route field staff can use. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OCN-HR05-P05 — David Chen, Group CFO:** Accruals tied to verified results. Same name as enterprise persona OCN-P02. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Paying from the dashboard rewards an unfinished service. Cancelling the whole award ignores a valid sale. Holding one component needs a rule and a record.

**Discovery questions:** Pay from the dashboard, cancel the award or hold the uncertain component? Which record proves activation, and who owns it? What stays in a commission system and what belongs in Variable Pay? How does the employee appeal a held component? What may an agent compare, and what must people decide?

**Today:** Dashboards are treated as proof of service; Commission and bonus plans overlap; Field allowances are handled by exception; Media and network calendars differ; Held components are tracked by email; Sales and delivery blame each other for gaps.

**Options:** retain and control existing local practice; impose a uniform template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OCN-HR05-CAP01 capability group:** reward policy; eligibility; merit planning; incentive calculation; equity review.

**OCN-HR05-VS01 value stream:** Budget → eligibility → recommendation → equity and service review → approve → publish → reconcile.

**Information objects:** pay range; currency; eligible service segment; goal weight; achievement; payout; approval. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Compensation plans base-pay changes; Variable Pay calculates governed incentives; payroll calculates and pays net entitlements; Finance owns accrual controls. This is a proposed design, not a configured tenant.

**OCN-HR05-ADR01 (proposed):** Preserve the sales evidence, hold only the uncertain component pending evidence review and appeal, and keep order, invoice, activation and payment distinct, using SAP SuccessFactors Compensation and Variable Pay with commission handled outside it.

### D — Transformation (master 13–16)
**OCN-HR05-DC-REQ01:** every in-scope reward change has a unique reference, authorized decision, effective date and traceable payroll outcome. **OCN-HR05-DC-REQ02:** a rejected, held or delayed award stays visible to an accountable owner.

**OCN-HR05-DC-EXP01 — delivery experiment:** with synthetic data, run one enterprise sales team, one field-network population and one media population. Replay the decision scenes, compare outcomes and collect worker feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the service owner, payroll and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Partial Activation:** A bonus component depends on activation that the service owner records as partial.
- **Sale Across Two Teams:** A seller moves teams mid-period and the same contract appears in two plans.
- **Activation Race:** A contest ranks activations per day and technicians stop logging faults.

**OCN-HR05-DC-T01 test portfolio:** Partial Activation; Sale Across Two Teams; mid-period transfer; currency change; over-budget exception; statement-to-payroll mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Proposed award | Expected handling |
|---|---|---|---|
| OCN-HR05-R01 | Partial Activation | 1,000 | Hold for service review |
| OCN-HR05-R02 | Sale Across Two Teams | 1,200 | Recheck eligibility and proration |
| OCN-HR05-R03 | Mid-period transfer | 900 | Two dated segments that do not overlap |
| OCN-HR05-R04 | Currency rate version differs | 800 | Hold until one rate version is approved |
| OCN-HR05-R05 | Clean record, comparison case | 1,100 | Proceed through normal approval |

**Design areas to test:** purpose, pay elements, verified service, customer conduct; job family, grade, range, currency, validity date; plan, channel, assignment, service dates, reason; person, assignment, allowance, salary, basis; unit pool, currency, rate date, owner; rating, range position, minimum, maximum; fields, visibility, instructions, deadline; steps, approver, delegate, due date; plan, basis, target, component, formula; goal, weight, direction, actual, certifier; segment, dates, plan, factor; cap, override, held component, reason, approver; event, status, scope, decision, evidence date; period, rating, status, source form; group, factor, difference, sample size; currency pair, rate, date, version; amounts, explanation, status, query route; person, gross amount, currency, wage item, release status; role, population, field, export; purpose, retention, access log, residency; program, category, level, budget, approver; points, value, balance, redemption, country; mechanic, purpose, behaviour, opt-out, review date; person, element, amount, currency, period; cycle time, budget use, reconciliation, equity, holds.

**Simulation:** act as Adebayo Ojo; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OCN-HR05-DC-KPI01:** Approved-to-paid reconciliation = matched approved award amounts / total approved award amounts; pair with unexplained pay differences and planning time. Baseline and target are not set.

**Trace:** OCN-HR05-CAP01 → OCN-HR05-VS01 → OCN-HR05-DC-REQ01/02 → OCN-HR05-ADR01 → OCN-HR05-DC-EXP01 → OCN-HR05-DC-T01 → OCN-HR05-DC-KPI01. **OCN-HR05-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/09-HR05-COM-communication-services/0-The-Origin-Story/sprint/communication-services-hr05-origin-evolution-sprint.md) (its own REQ/EXP/T identifiers are unchanged; this case uses the DC- prefix) · [HR05 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/compensation-rewards-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr05-rewards-variable-pay.md) · [matching Notion HR05 page](https://app.notion.com/p/3d0ce6de60898167b267c971304a11cb).
