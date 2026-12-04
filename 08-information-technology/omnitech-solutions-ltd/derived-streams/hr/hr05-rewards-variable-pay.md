# OTS-HR05 — Compensation and variable pay

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OTS-HR05

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR05) and adapted to Information Technology; people, records and amounts are fictional. **Enterprise sponsors:** OTS-P06, OTS-P07, OTS-P13. **Master anchors:** OTS-M03, OTS-M09, OTS-M11, OTS-M18. **Lead:** Dev Patel — Global Rewards Transformation Director.

**Teaching profile:** OmniTech Solutions Ltd · 98,000 employees (fictional) · 41 countries.

### A — Understand (master 01–04)
**Mission:** **Reward performance while protecting security and service reliability, equity, compliance and affordability.**
OmniTech Solutions is a fictional multinational of 98,000 employees in 41 countries, with cloud and platform, enterprise software, cybersecurity, AI and data and managed-service businesses. Scarce skills and fast reorganisations shape pay.

**Incident:** A scarce-skill award for cloud engineers is proposed to reward platform reuse. The same engineering contribution appears in two incentive measures, and the figures do not yet agree on evidence, eligibility or currency. These facts are teaching fiction.

**Personas and proposed decision rights:**
- **OTS-HR05-P01 — Dev Patel, Global Rewards Transformation Director:** One model that engineers trust. Synthetic character added for this case. Proposed domain design owner; sponsor approves funding.
- **OTS-HR05-P02 — Maya Sterling, Chief Product Officer:** Reward platform reuse quickly. Same name as enterprise persona OTS-P03. Domain counterpart; validate authority during discovery.
- **OTS-HR05-P03 — Carmen Ruiz, Pay Equity and Inclusion Lead:** Premiums that follow manager pressure. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OTS-HR05-P04 — Maya Lind, Engineering Manager and Employee Representative:** Remote staff treated fairly. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OTS-HR05-P05 — David Chen, Group CFO:** One budget number that reconciles. Same name as enterprise persona OTS-P02. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Paying the proposal is quick and may double pay. Cancelling all rewards loses engineers. Reconciling evidence first slows a competitive offer.

**Discovery questions:** Pay the proposal, cancel all or reconcile evidence first? Can one contribution appear in two measures? Which metrics invite gaming or hide risk? Which currency and rate date apply to a distributed team? What may an agent infer from engineering data, and what must it never monitor?

**Today:** Scarce-skill premiums are negotiated one by one; The same work counts in several measures; Team changes outrun eligibility data; Metrics from tools are treated as performance; Currencies differ across one team; Sales and engineering incentives overlap.

**Options:** retain and control existing local practice; impose a uniform template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OTS-HR05-CAP01 capability group:** reward policy; eligibility; merit planning; incentive calculation; equity review.

**OTS-HR05-VS01 value stream:** Budget → eligibility → recommendation → equity and security review → approve → publish → reconcile.

**Information objects:** pay range; currency; eligible service segment; goal weight; achievement; payout; approval. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Compensation plans base-pay changes; Variable Pay calculates governed incentives; payroll calculates and pays net entitlements; Finance owns accrual controls. This is a proposed design, not a configured tenant.

**OTS-HR05-ADR01 (proposed):** Reconcile evidence, eligibility and currency before approval, count each contribution once and state what a budget-approved gross award does and does not prove, using SAP SuccessFactors Compensation, Variable Pay and Rewards and Recognition.

### D — Transformation (master 13–16)
**OTS-HR05-DC-REQ01:** every in-scope reward change has a unique reference, authorized decision, effective date and traceable payroll outcome. **OTS-HR05-DC-REQ02:** a rejected, held or delayed award stays visible to an accountable owner.

**OTS-HR05-DC-EXP01 — delivery experiment:** with synthetic data, run one cloud engineering group, one managed-service population and one sales population. Replay the decision scenes, compare outcomes and collect worker feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the security owner, payroll and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Outage Beside a Target Met:** A platform group meets its adoption target while a major outage review is open.
- **Counted Twice:** One contribution appears in two incentive measures for engineers paid in different currencies.
- **Leaderboard of Closed Tickets:** A support ranking launches and tickets are closed early while vulnerability reports fall.

**OTS-HR05-DC-T01 test portfolio:** Outage Beside a Target Met; Counted Twice; mid-period transfer; currency change; over-budget exception; statement-to-payroll mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Proposed award | Expected handling |
|---|---|---|---|
| OTS-HR05-R01 | Outage Beside a Target Met | 1,000 | Hold for security review |
| OTS-HR05-R02 | Counted Twice | 1,200 | Recheck eligibility and proration |
| OTS-HR05-R03 | Mid-period transfer | 900 | Two dated segments that do not overlap |
| OTS-HR05-R04 | Currency rate version differs | 800 | Hold until one rate version is approved |
| OTS-HR05-R05 | Clean record, comparison case | 1,100 | Proceed through normal approval |

**Design areas to test:** purpose, pay elements, security, reliability, scarce skills; job architecture, level, skill premium, range, currency; plan, team, role, service dates, reason; person, team, location, salary, basis; product and country pool, currency, rate date, owner; rating, range position, minimum, maximum; fields, visibility, instructions, deadline; steps, approver, delegate, due date; plan, basis, target, component, formula; goal, weight, direction, actual, certifier; segment, dates, plan, factor; cap, override, reason, approver; event, status, scope, decision, evidence date; period, rating, status, source form; group, factor, difference, sample size; currency pair, rate, date, version; amounts, explanation, status, query route; person, gross amount, currency, wage item, version; role, population, field, export; purpose, retention, access log, residency; program, category, level, budget, approver; points, value, balance, redemption, country; mechanic, purpose, behaviour, opt-out, review date; person, element, amount, currency, period; cycle time, budget use, reconciliation, equity, reach.

**Simulation:** act as Dev Patel; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OTS-HR05-DC-KPI01:** Approved-to-paid reconciliation = matched approved award amounts / total approved award amounts; pair with unexplained pay differences and planning time. Baseline and target are not set.

**Trace:** OTS-HR05-CAP01 → OTS-HR05-VS01 → OTS-HR05-DC-REQ01/02 → OTS-HR05-ADR01 → OTS-HR05-DC-EXP01 → OTS-HR05-DC-T01 → OTS-HR05-DC-KPI01. **OTS-HR05-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/08-HR05-IT-information-technology/0-The-Origin-Story/sprint/information-technology-hr05-origin-story.md) (its own REQ/EXP/T identifiers are unchanged; this case uses the DC- prefix) · [HR05 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/compensation-rewards-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr05-rewards-variable-pay.md) · [matching Notion HR05 page](https://app.notion.com/p/3d0ce6de608981a8b8e9d13d2895e332).
