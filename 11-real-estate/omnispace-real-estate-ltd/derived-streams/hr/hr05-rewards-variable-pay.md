# OSP-HR05 — Compensation and variable pay

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OSP-HR05

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR05) and adapted to Real Estate; people, records and amounts are fictional. **Enterprise sponsors:** OSP-P06, OSP-P07, OSP-P14. **Master anchors:** OSP-M03, OSP-M10, OSP-M11, OSP-M18. **Lead:** Kwame Boateng — Global Rewards Transformation Director.

**Teaching profile:** OmniSpace Real Estate Ltd · 19,000 employees (fictional) · 24 countries.

**Headcount decision (4 December 2026):** this case uses **19,000 employees**. Earlier HR pages state 5,000+ employees and seven regions; they are superseded for headcount only. AUM, asset count and headquarters are not reconciled by this decision.

### A — Understand (master 01–04)
**Mission:** **Reward performance while protecting service quality and resident safety, equity, compliance and affordability.**
OmniSpace Real Estate is a fictional enterprise with 19,000 employees in 24 countries, spanning leasing, property and facilities management, development and investment. Site, leasing and investment roles are rewarded differently.

**Incident:** A leasing bonus is recommended from signed leases only. Complaints report rushed handovers, one lease was cancelled before the measurement cutoff, one worker changed assignment mid-period and the worksheet mixes currencies. These facts are teaching fiction.

**Personas and proposed decision rights:**
- **OSP-HR05-P01 — Kwame Boateng, Global Rewards Transformation Director:** One reward model across the portfolio. Synthetic character added for this case. Proposed domain design owner; sponsor approves funding.
- **OSP-HR05-P02 — Elena Brooks, Portfolio Operations President:** Leasing results without resident harm. Same name as enterprise persona OSP-P04. Domain counterpart; validate authority during discovery.
- **OSP-HR05-P03 — Annika Strom, Pay Equity and Inclusion Lead:** Equal opportunity for comparable staff. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OSP-HR05-P04 — Fernando Lopez, Site Manager and Workforce Representative:** Site staff included and heard. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OSP-HR05-P05 — David Chen, Group CFO:** One currency, version and approved total. Same name as enterprise persona OSP-P02. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Approving the total pays for harm. Suspending all recognition punishes good work. Reviewing eligibility and performance with a quality safeguard delays the cycle.

**Discovery questions:** Approve the spreadsheet total, suspend recognition or review with a quality safeguard? Which leases are eligible at the cutoff? Did comparable employees have equal opportunity? Which currency and rate version apply? What may an agent draft or flag, and why does it never authorise payment?

**Today:** Leasing bonuses count signatures only; Handover complaints are not linked to rewards; Currencies are mixed in one worksheet; Site staff are rarely included in incentives; Assignment changes are prorated by hand; Development and investment plans run separately.

**Options:** retain and control existing local practice; impose a uniform template; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OSP-HR05-CAP01 capability group:** reward policy; eligibility; merit planning; incentive calculation; equity review.

**OSP-HR05-VS01 value stream:** Budget → eligibility → recommendation → equity and service review → approve → publish → reconcile.

**Information objects:** pay range; currency; eligible service segment; goal weight; achievement; payout; approval. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Compensation plans base-pay changes; Variable Pay calculates governed incentives; payroll calculates and pays net entitlements; Finance owns accrual controls. This is a proposed design, not a configured tenant.

**OSP-HR05-ADR01 (proposed):** Separate eligible performance, proration and currency treatment, add a quality safeguard, require a documented equity review and an employee query route, using SAP SuccessFactors Compensation, Variable Pay and Rewards and Recognition.

### D — Transformation (master 13–16)
**OSP-HR05-DC-REQ01:** every in-scope reward change has a unique reference, authorized decision, effective date and traceable payroll outcome. **OSP-HR05-DC-REQ02:** a rejected, held or delayed award stays visible to an accountable owner.

**OSP-HR05-DC-EXP01 — delivery experiment:** with synthetic data, run one leasing team, one facilities population and one development population. Replay the decision scenes, compare outcomes and collect worker feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the service owner, payroll and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Signed but Complained About:** A leasing bonus rests on signed leases while rushed-handover complaints are under review.
- **Cancelled Lease and Moved Worker:** A lease is cancelled before cutoff and the worker changes assignment, in mixed currencies.
- **Leasing Leaderboard:** A public ranking of signings launches and defect reports stop being logged.

**OSP-HR05-DC-T01 test portfolio:** Signed but Complained About; Cancelled Lease and Moved Worker; mid-period transfer; currency change; over-budget exception; statement-to-payroll mismatch. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Proposed award | Expected handling |
|---|---|---|---|
| OSP-HR05-R01 | Signed but Complained About | 1,000 | Hold for service review |
| OSP-HR05-R02 | Cancelled Lease and Moved Worker | 1,200 | Recheck eligibility and proration |
| OSP-HR05-R03 | Mid-period transfer | 900 | Two dated segments that do not overlap |
| OSP-HR05-R04 | Currency rate version differs | 800 | Hold until one rate version is approved |
| OSP-HR05-R05 | Clean record, comparison case | 1,100 | Proceed through normal approval |

**Design areas to test:** purpose, pay elements, quality, resident safety, long-term value; job family, grade, range, currency, validity date; plan, property, assignment, service dates, reason; person, property, assignment, salary, basis; portfolio pool, currency, rate date, owner; rating, range position, minimum, maximum; fields, visibility, instructions, deadline; steps, approver, delegate, due date; plan, basis, target, component, formula; goal, weight, direction, actual, certifier; segment, dates, plan, factor; cap, override, reason, approver; event, status, scope, decision, evidence date; period, rating, status, source form; group, factor, difference, sample size; currency pair, rate, date, version; amounts, explanation, status, query route; person, gross amount, currency, wage item, version; role, population, field, export; purpose, retention, access log, residency; program, category, level, budget, approver; points, value, balance, redemption, country; mechanic, purpose, behaviour, opt-out, review date; person, element, amount, currency, period; cycle time, budget use, reconciliation, equity, reach.

**Simulation:** act as Kwame Boateng; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OSP-HR05-DC-KPI01:** Approved-to-paid reconciliation = matched approved award amounts / total approved award amounts; pair with unexplained pay differences and planning time. Baseline and target are not set.

**Trace:** OSP-HR05-CAP01 → OSP-HR05-VS01 → OSP-HR05-DC-REQ01/02 → OSP-HR05-ADR01 → OSP-HR05-DC-EXP01 → OSP-HR05-DC-T01 → OSP-HR05-DC-KPI01. **OSP-HR05-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/11-HR05-RE-real-estate/0-The-Origin-Story/sprint/real-estate-rewards-performance-evolution-sprint.md) (its own REQ/EXP/T identifiers are unchanged; this case uses the DC- prefix) · [HR05 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR05-ARP5-Architecting-Rewards-Performance-Excellence/compensation-rewards-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr05-rewards-variable-pay.md) · [matching Notion HR05 page](https://app.notion.com/p/3cdce6de60898178b3bfea42186e87e0).
