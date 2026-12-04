# OMF-HR05 — Compensation and variable pay

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OMF-HR05

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR05) and adapted to Materials; people, records and amounts are fictional. **Enterprise sponsors:** OMF-P05, OMF-P16. **Master anchors:** OMF-M03, OMF-M11, OMF-M18, OMF-M19. **Lead:** Rhea Banerjee — Global Rewards Transformation Director.

**Teaching profile:** OmniForge Materials Ltd · 46,000 employees (fictional) · 31 countries.

### A — Understand (master 01–04)
**Mission:** **Reward performance while protecting safety and quality, equity, compliance and affordability.**
OmniForge Materials spans steel, cement, chemicals, mining and advanced materials, with 46,000 employees in 31 countries. Quarry crews, kiln operators, engineers and commercial teams are paid under different agreements, shift rules and incentive plans.

**Incident:** A plant met its margin objective, and the proposed award also used a recycled-content result that nobody had validated. A worker who moved from quarry operations mid-year appeared in the receiving plant’s plan for the whole year. A payroll preview then differed from the approved gross award. These facts are teaching fiction.

**Personas and proposed decision rights:**
- **OMF-HR05-P01 — Rhea Banerjee, Global Rewards Transformation Director:** A model plants and mines can both explain. Synthetic character added for this case. Proposed domain design owner; sponsor approves funding.
- **OMF-HR05-P02 — Pedro Alves, Cement Business President:** Strong differentiation for plant margin. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OMF-HR05-P03 — Leila Fraser, Pay Equity and Inclusion Lead:** Unexplained differences across shifts and sites. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OMF-HR05-P04 — Nikhil Sen, Shift Supervisor and Workforce Representative:** How a transferred worker understands and challenges a figure. Same name as enterprise persona OMF-P16. Domain counterpart; validate authority during discovery.
- **OMF-HR05-P05 — Thomas van Dijk, Group CFO:** A like-for-like match of approved and paid. Same name as enterprise persona OMF-P02. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Releasing the spreadsheet result is quick. Cancelling the incentive punishes people for a data problem. Validating inputs and service segments takes time nobody planned.

**Discovery questions:** Release, cancel or validate the affected award? Who certifies a recycled-content or emissions-intensity figure before it moves money? Which plan applies to each period of a transferred worker? Which gross amount is compared with payroll, and in which version? What may an agent flag about a plant result, and what must people decide?

**Today:** Plant bonuses are calculated in local spreadsheets; Sustainability figures arrive late and without an owner; Transfers between quarry and plant are prorated by hand; Shift allowances and furnace premiums are handled by exception; Quality holds are known after calculation; Approved awards and payroll previews do not always match.

**Options:** retain and control existing local practice; impose a uniform template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OMF-HR05-CAP01 capability group:** reward policy; eligibility; merit planning; incentive calculation; equity review.

**OMF-HR05-VS01 value stream:** Budget → eligibility → recommendation → equity and safety review → approve → publish → reconcile.

**Information objects:** pay range; currency; eligible service segment; goal weight; achievement; payout; approval. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Compensation plans base-pay changes; Variable Pay calculates governed incentives; payroll calculates and pays net entitlements; Finance owns accrual controls. This is a proposed design, not a configured tenant.

**OMF-HR05-ADR01 (proposed):** Hold only the affected inputs, prorate by service segment, validate the sustainability figure with a named owner and reconcile approved to payroll, using SAP SuccessFactors Compensation, Variable Pay and Rewards and Recognition.

### D — Transformation (master 13–16)
**OMF-HR05-DC-REQ01:** every in-scope reward change has a unique reference, authorized decision, effective date and traceable payroll outcome. **OMF-HR05-DC-REQ02:** a rejected, held or delayed award stays visible to an accountable owner.

**OMF-HR05-DC-EXP01 — delivery experiment:** with synthetic data, run one cement plant, one quarry operation and one commercial population. Replay the decision scenes, compare outcomes and collect worker feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the safety owner, payroll and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Unvalidated Input:** The plant met margin, but the recycled-content result in the scorecard has no validated denominator and statements are due.
- **Transfer Between Plans:** A worker moved from a quarry plan to a cement plant plan mid-year and both sheets claim the full period.
- **Preview Mismatch:** The payroll preview differs from the approved gross award, and one side uses an outdated award version.

**OMF-HR05-DC-T01 test portfolio:** Unvalidated Input; Transfer Between Plans; mid-period transfer; currency change; over-budget exception; statement-to-payroll mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Proposed award | Expected handling |
|---|---|---|---|
| OMF-HR05-R01 | Unvalidated Input | 1,000 | Hold for safety review |
| OMF-HR05-R02 | Transfer Between Plans | 1,200 | Recheck eligibility and proration |
| OMF-HR05-R03 | Mid-period transfer | 900 | Two dated segments that do not overlap |
| OMF-HR05-R04 | Currency rate version differs | 800 | Hold until one rate version is approved |
| OMF-HR05-R05 | Clean record, comparison case | 1,100 | Proceed through normal approval |

**Design areas to test:** purpose, pay elements, safety and quality, sustainability, affordability; job family, grade, range, currency, validity date; plan, shift group, service dates, agreement, reason; person, assignment, shift pattern, salary, basis; plant pool, currency, rate date, owner; rating, range position, minimum, maximum; fields, visibility, instructions, deadline; steps, approver, delegate, due date; plan, basis, target, component, formula; goal, weight, direction, actual, certifier; segment, dates, plan, factor; cap, override, reason, approver; event, status, scope, decision, evidence date; period, rating, status, source form; group, factor, difference, sample size; currency pair, rate, date, version; amounts, explanation, status, query route; person, gross amount, currency, wage item, version; role, population, field, export; purpose, retention, access log, residency; program, category, level, budget, approver; points, value, balance, redemption, country; mechanic, purpose, behaviour, opt-out, review date; person, element, amount, currency, period; cycle time, budget use, reconciliation, equity, reach.

**Simulation:** act as Rhea Banerjee; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OMF-HR05-DC-KPI01:** Approved-to-paid reconciliation = matched approved award amounts / total approved award amounts; pair with unexplained pay differences and planning time. Baseline and target are not set.

**Trace:** OMF-HR05-CAP01 → OMF-HR05-VS01 → OMF-HR05-DC-REQ01/02 → OMF-HR05-ADR01 → OMF-HR05-DC-EXP01 → OMF-HR05-DC-T01 → OMF-HR05-DC-KPI01. **OMF-HR05-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/02-HR05-MAT-materials/0-The-Origin-Story/sprint/materials-rewards-performance-evolution-sprint.md) (its own REQ/EXP/T identifiers are unchanged; this case uses the DC- prefix) · [HR05 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/compensation-rewards-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr05-rewards-variable-pay.md) · [matching Notion HR05 page](https://app.notion.com/p/386f53c20d9c4aa5bc2847f6d8b1e941).
