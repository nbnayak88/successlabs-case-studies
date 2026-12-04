# OW-HR05 — Compensation and variable pay

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OW-HR05

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR05) and adapted to Industrials; people, records and amounts are fictional. **Lead:** Rhea Kapoor — Global Rewards Transformation Director.

**Teaching profile:** OmniWorks Industrial Systems Ltd · 74,000 employees (fictional) · 36 countries.

### A — Understand (master 01–04)
**Mission:** **Reward performance while protecting safety and quality, equity, compliance and affordability.**
OmniWorks Industrial Systems is a fictional group of 74,000 employees in 36 countries, with manufacturing, engineering and assembly facilities and service depots. Production, maintenance and field service are paid under different agreements and incentive plans.

**Incident:** A plant exceeded its output target and the incentive calculated a high payout. The same period had a serious safety breach whose attribution is still under review, and an approved gross award differs from the proposed payroll input. These facts are teaching fiction.

**Personas and proposed decision rights:**
- **OW-HR05-P01 — Rhea Kapoor, Global Rewards Transformation Director:** One reward model across plants and depots. Synthetic character added for this case. Proposed domain design owner; sponsor approves funding.
- **OW-HR05-P02 — Marco Bellini, Manufacturing Business President:** Recognition for a plant that beat output. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OW-HR05-P03 — Amina Diallo, Pay Equity and Inclusion Lead:** Unexplained engineering pay variation. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OW-HR05-P04 — Kenji Tanaka, Works Council Representative:** Conditions communicated before the period. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OW-HR05-P05 — Olivia Chen, Group Financial Controller:** One reconciled version of every award. Synthetic character added for this case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Releasing everything ignores the breach. Blocking everyone punishes people without evidence. Changing the rule after the period would be unfair.

**Discovery questions:** Release all awards, hold the affected decision or apply an approved adjustment? Was the safety condition communicated before the performance period? Which agreement applies to a field engineer on assignment? Who may change an award after approval, and what record remains? What may an agent flag about an incident, and what must people decide?

**Today:** Plant output drives incentives before safety review closes; Engineering pay differences are not explained; Field service allowances are handled by exception; Local agreements live in spreadsheets; Programme bonuses use different calendars; Approved awards and payroll inputs diverge.

**Options:** retain and control existing local practice; impose a uniform template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OW-HR05-CAP01 capability group:** reward policy; eligibility; merit planning; incentive calculation; equity review.

**OW-HR05-VS01 value stream:** Budget → eligibility → recommendation → equity and safety review → approve → publish → reconcile.

**Information objects:** pay range; currency; eligible service segment; goal weight; achievement; payout; approval. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Compensation plans base-pay changes; Variable Pay calculates governed incentives; payroll calculates and pays net entitlements; Finance owns accrual controls. This is a proposed design, not a configured tenant.

**OW-HR05-ADR01 (proposed):** Keep the original proposal, hold only the affected decision, apply a documented and previously communicated rule through named approvers, and reconcile approval to payroll in SAP SuccessFactors Compensation and Variable Pay.

### D — Transformation (master 13–16)
**OW-HR05-DC-REQ01:** every in-scope reward change has a unique reference, authorized decision, effective date and traceable payroll outcome. **OW-HR05-DC-REQ02:** a rejected, held or delayed award stays visible to an accountable owner.

**OW-HR05-DC-EXP01 — delivery experiment:** with synthetic data, run one assembly plant, one engineering population and one service-depot population. Replay the decision scenes, compare outcomes and collect worker feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the safety owner, payroll and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Safety Breach Despite Output:** A plant exceeds output and a serious safety breach is still under review while statements are prepared.
- **Assignment Mid-Period:** A field engineer moves between a service plan and a plant plan, with a reverse metric on defects.
- **Approved Is Not Sent:** The proposed payroll input differs from the approved gross award, in a different version.

**OW-HR05-DC-T01 test portfolio:** Safety Breach Despite Output; Assignment Mid-Period; mid-period transfer; currency change; over-budget exception; statement-to-payroll mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Proposed award | Expected handling |
|---|---|---|---|
| OW-HR05-R01 | Safety Breach Despite Output | 1,000 | Hold for safety review |
| OW-HR05-R02 | Assignment Mid-Period | 1,200 | Recheck eligibility and proration |
| OW-HR05-R03 | Mid-period transfer | 900 | Two dated segments that do not overlap |
| OW-HR05-R04 | Currency rate version differs | 800 | Hold until one rate version is approved |
| OW-HR05-R05 | Clean record, comparison case | 1,100 | Proceed through normal approval |

**Design areas to test:** purpose, pay elements, safety, quality, delivery; job family, grade, range, currency, validity date; plan, agreement, assignment, service dates, reason; person, assignment, allowance, salary, basis; programme and plant pool, currency, rate date, owner; rating, range position, minimum, maximum; fields, visibility, instructions, deadline; steps, approver, delegate, due date; plan, basis, target, component, formula; goal, weight, direction, actual, certifier; segment, dates, plan, factor; cap, override, reason, approver; event, status, attribution, decision, evidence date; period, rating, status, source form; group, factor, difference, sample size; currency pair, rate, date, version; amounts, explanation, status, query route; person, gross amount, currency, wage item, version; role, population, field, export; purpose, retention, access log, residency; program, category, level, budget, approver; points, value, balance, redemption, country; mechanic, purpose, behaviour, opt-out, review date; person, element, amount, currency, period; cycle time, budget use, reconciliation, equity, reach.

**Simulation:** act as Rhea Kapoor; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OW-HR05-DC-KPI01:** Approved-to-paid reconciliation = matched approved award amounts / total approved award amounts; pair with unexplained pay differences and planning time. Baseline and target are not set.

**Trace:** OW-HR05-CAP01 → OW-HR05-VS01 → OW-HR05-DC-REQ01/02 → OW-HR05-ADR01 → OW-HR05-DC-EXP01 → OW-HR05-DC-T01 → OW-HR05-DC-KPI01. **OW-HR05-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/03-HR05-IND-industrials/0-The-Origin-Story/sprint/industrials-hr05-origin-evolution-sprint.md) (its own REQ/EXP/T identifiers are unchanged; this case uses the DC- prefix) · [HR05 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/compensation-rewards-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr05-rewards-variable-pay.md) · [matching Notion HR05 page](https://app.notion.com/p/80350c86824c431aad91af24929bea4b).
