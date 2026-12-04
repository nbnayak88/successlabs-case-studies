# OCF-HR05 — Compensation and variable pay

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OCF-HR05

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR05) and adapted to Financials; people, records and amounts are fictional. **Enterprise sponsors:** OCF-P05, OCF-P07. **Master anchors:** OCF-M03, OCF-M10, OCF-M11, OCF-M18. **Lead:** Thomas Berg — Global Rewards Transformation Director.

**Teaching profile:** OmniCapital Financial Group Ltd · 32 countries (fictional) · Banking, insurance, wealth and markets.

### A — Understand (master 01–04)
**Mission:** **Reward performance while protecting risk and conduct, equity, compliance and affordability.**
OmniCapital Financial Group is a fictional enterprise spanning banking, insurance, wealth, payments and markets across 32 countries. Variable pay is shaped by role risk, deferral rules and local regulation.

**Incident:** A bonus is proposed for a wealth team. The business wants it paid to retain people, while compliance sees an unresolved conduct review and an uncertain deferral classification for one role. The worksheet amount is only a recommendation. These facts are teaching fiction.

**Personas and proposed decision rights:**
- **OCF-HR05-P01 — Thomas Berg, Global Rewards Transformation Director:** A model regulators and employees can follow. Synthetic character added for this case. Proposed domain design owner; sponsor approves funding.
- **OCF-HR05-P02 — Priya Rao, Retail and Customer Business President:** Retention without delay. Same name as enterprise persona OCF-P03. Domain counterpart; validate authority during discovery.
- **OCF-HR05-P03 — Isabel Torres, Pay Equity and Inclusion Lead:** Differences across business lines. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OCF-HR05-P04 — Michael Obi, Team Manager and Employee Representative:** A fair and accessible query route. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OCF-HR05-P05 — David Morgan, Group CFO:** Accruals that match authorised awards. Same name as enterprise persona OCF-P02. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Paying now may breach the policy. Cancelling every award punishes without a finding. Separating eligibility, risk review, decision and payroll release is slower.

**Discovery questions:** Pay now, cancel all or separate eligibility, review, decision and release? Which roles need remuneration review before approval? Where is deferral decided and administered? What may never happen automatically after a conduct allegation? What may an agent flag about a person, and what must authorised people decide?

**Today:** Recommendations are read as promises; Role risk classification is kept in spreadsheets; Deferral decisions are recorded outside the cycle; Conduct information arrives late; Business lines run different calendars; Accruals and approvals do not always agree.

**Options:** retain and control existing local practice; impose a uniform template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OCF-HR05-CAP01 capability group:** reward policy; eligibility; merit planning; incentive calculation; equity review.

**OCF-HR05-VS01 value stream:** Budget → eligibility → recommendation → equity and conduct review → approve → publish → reconcile.

**Information objects:** pay range; currency; eligible service segment; goal weight; achievement; payout; approval. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Compensation plans base-pay changes; Variable Pay calculates governed incentives; payroll calculates and pays net entitlements; Finance owns accrual controls. This is a proposed design, not a configured tenant.

**OCF-HR05-ADR01 (proposed):** Keep the proposal visible without treating it as owed, require authorised remuneration review and a documented deferral decision, separate base from variable and proposed from approved, using SAP SuccessFactors Compensation and Variable Pay with a controlled handoff.

### D — Transformation (master 13–16)
**OCF-HR05-DC-REQ01:** every in-scope reward change has a unique reference, authorized decision, effective date and traceable payroll outcome. **OCF-HR05-DC-REQ02:** a rejected, held or delayed award stays visible to an accountable owner.

**OCF-HR05-DC-EXP01 — delivery experiment:** with synthetic data, run one wealth team, one retail population and one control-function population. Replay the decision scenes, compare outcomes and collect worker feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the conduct owner, payroll and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Open Conduct Review:** A wealth-team bonus is proposed while a conduct review is unresolved for one member.
- **Deferral Classification:** A role’s risk classification changes mid-period and the deferral treatment is uncertain.
- **Sales Contest Pressure:** A branch launches a ranked product contest and complaint escalations drop.

**OCF-HR05-DC-T01 test portfolio:** Open Conduct Review; Deferral Classification; mid-period transfer; currency change; over-budget exception; statement-to-payroll mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Proposed award | Expected handling |
|---|---|---|---|
| OCF-HR05-R01 | Open Conduct Review | 1,000 | Hold for conduct review |
| OCF-HR05-R02 | Deferral Classification | 1,200 | Recheck eligibility and proration |
| OCF-HR05-R03 | Mid-period transfer | 900 | Two dated segments that do not overlap |
| OCF-HR05-R04 | Currency rate version differs | 800 | Hold until one rate version is approved |
| OCF-HR05-R05 | Clean record, comparison case | 1,100 | Proceed through normal approval |

**Design areas to test:** purpose, pay elements, customer outcomes, risk, conduct; job family, grade, role risk class, range, currency; plan, role class, entity, service dates, reason; person, assignment, entity, salary, basis; pool, risk adjustment, currency, approver; rating, range position, minimum, maximum; fields, visibility, instructions, deadline; steps, approver, delegate, due date; plan, basis, target, component, formula; goal, weight, direction, actual, certifier; segment, dates, plan, factor; cap, override, deferral decision, approver; event, status, scope, decision, evidence date; period, rating, status, source form; group, factor, difference, sample size; currency pair, rate, date, version; amounts, explanation, status, query route; person, gross amount, currency, wage item, release status; role, population, field, export; purpose, retention, access log, residency; program, category, level, budget, approver; points, value, balance, redemption, country; mechanic, purpose, behaviour, opt-out, review date; person, element, amount, deferral status, period; cycle time, budget use, reconciliation, equity, conduct flags.

**Simulation:** act as Thomas Berg; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OCF-HR05-DC-KPI01:** Approved-to-paid reconciliation = matched approved award amounts / total approved award amounts; pair with unexplained pay differences and planning time. Baseline and target are not set.

**Trace:** OCF-HR05-CAP01 → OCF-HR05-VS01 → OCF-HR05-DC-REQ01/02 → OCF-HR05-ADR01 → OCF-HR05-DC-EXP01 → OCF-HR05-DC-T01 → OCF-HR05-DC-KPI01. **OCF-HR05-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/07-HR05-FIN-financials/0-The-Origin-Story/sprint/financials-rewards-performance-evolution-sprint.md) (its own REQ/EXP/T identifiers are unchanged; this case uses the DC- prefix) · [HR05 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/compensation-rewards-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr05-rewards-variable-pay.md) · [matching Notion HR05 page](https://app.notion.com/p/8b37b4fdb1dc48adacf42862ef439fa5).
