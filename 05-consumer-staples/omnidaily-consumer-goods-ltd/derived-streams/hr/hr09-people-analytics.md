# ODG-HR09 — Workforce intelligence

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — ODG-HR09

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR09) and adapted to Consumer Staples; people, records and amounts are fictional. **Enterprise sponsors:** ODG-P06, ODG-P09, ODG-P10. **Master anchors:** ODG-M03, ODG-M11, ODG-M18, ODG-M19. **Lead:** Nandita Sen.

**Teaching profile:** OmniDaily Consumer Goods Ltd · 84,000 employees (fictional) · 57 countries.

### A — Understand (master 01–04)
**Mission:** **Turn trusted workforce data into explainable decisions and measurable action, not employee surveillance.**
OmniStaples Global runs manufacturing, distribution and consumer brands with 84,000 employees in 57 countries.

**Incident:** HR, site and finance reports give three different totals for a distribution operation while a manager asks whether a synthetic shift needs more people.

**Personas and proposed decision rights:**
- **ODG-HR09-P01 — Nandita Sen, Group Chief Human Resources Officer:** One accountable view across brands and sites. Same name as enterprise persona ODG-P06. Proposed domain design owner; sponsor approves funding.
- **ODG-HR09-P02 — Marta Kowalski, Supply Operations President:** Capacity views for manufacturing and distribution. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **ODG-HR09-P03 — Joseph Mwangi, Chief Data Officer:** Reconciled sources and definitions. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **ODG-HR09-P04 — Isabelle Martin, Employee Privacy Representative:** No opaque prediction, hidden scoring or surveillance. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **ODG-HR09-P05 — Rahul Iyer, Distribution Shift Manager:** A clear action for tonight and next week. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Choosing the most convenient total supports a quick hiring or overtime call. Averaging the totals invents a number no system holds.

**Discovery questions:** Which total answers the shift question? What separates headcount from trained capacity? Which sites are comparable? What small groups must be suppressed? What may an agent draft, and what must a person decide?

**Today:** HR, site and finance totals differ; Agency labour counted in some reports only; Line training records are local; Overtime read as productivity; Shift patterns vary by country; Reports emailed as spreadsheets.

**Options:** keep local reporting under control; move to one enterprise metric model; or use a governed common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**ODG-HR09-CAP01 capability group:** decision inventory; metric definition; data quality and lineage; reporting; access and cohort protection; planning scenarios; action review.

**ODG-HR09-VS01 value stream:** Decision need → define metric → govern data → analyze → decide → evaluate.

**Information objects:** metric definition; as-of date; population; lineage; forecast horizon; cohort; decision log. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and domain applications own source facts; SAP SuccessFactors Story reports read live SuccessFactors data; People Intelligence and planning tools are separately licensed options; analytics never overwrites a source fact. Subscription and tool availability must be verified. This is a proposed design, not a configured tenant.

**ODG-HR09-ADR01 (proposed):** Reconcile population, unit and date, separate headcount from trained and available capacity and name who decides the staffing action.

### D — Transformation (master 13–16)
**ODG-HR09-DC-REQ01:** every published measure states its population, as-of date, definition version and lineage. **ODG-HR09-DC-REQ02:** a missing, conflicting or suppressed value stays visible as such to an accountable owner and is never averaged or inferred.

**ODG-HR09-DC-EXP01 — delivery experiment:** with synthetic data, answer one real decision for a small population, replay the decision scenes, reconcile totals to source records and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; data, privacy, security and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Three Totals:** HR, site and finance totals differ the day before a staffing decision.
- **The Overtime Answer:** A report suggests more overtime while rest and fatigue data are not in view.
- **The Untrained Cover:** The headcount looks sufficient but line training for several people is unknown.

**ODG-HR09-DC-T01 test portfolio:** The Three Totals; The Overtime Answer; concurrent employments; stale load; small-cohort filter; reorganised hierarchy. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Rows affected | Expected handling |
|---|---|---|---|
| ODG-HR09-R01 | The Three Totals | 10 | Separate the units and show the date |
| ODG-HR09-R02 | The Overtime Answer | 4 | Named decision; no individual inference |
| ODG-HR09-R03 | The Untrained Cover | 3 | Suppress or refuse, with the reason |
| ODG-HR09-R04 | One source feed arrives late | 12 | Show freshness and hold the total |
| ODG-HR09-R05 | Reconciled measure, comparison case | 8 | Publish with definition and lineage |

**Design areas to test:** supply decision, purpose, prohibited use; staffing decision, owner, threshold, action; person, employment, site, line, validity; measure, formula, source, owner, version; headcount, FTE, agency, shift cover, vacancy; as-of date, week, site, valid from; site, line, legal entity, effective date; field, site, error, owner, due date; training, roster, order demand, person key; agency, assignment, hours, training, period; report, owner, audience, review date; query, join, filter, shift pattern; threshold, owner, action, due date; team size, filter, suppression, export; role, site population, field, action; file, recipient, schedule, expiry; attribute, legal basis, aggregation; data product, entitlement, refresh; source count, loaded count, rejects, time; scenario, demand, trained supply, range; signal, features, error, review; question, definition, citation, log; report, usage, owner, target; release note, regression, certification; decision, evidence, action, result.

**Simulation:** act as Nandita Sen; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**ODG-HR09-DC-KPI01:** Metric consistency = published metric instances that reconcile / instances tested; pair with open quality defects and failed cohort or access tests. Baseline and target are not set.

**Trace:** ODG-HR09-CAP01 → ODG-HR09-VS01 → ODG-HR09-DC-REQ01/02 → ODG-HR09-ADR01 → ODG-HR09-DC-EXP01 → ODG-HR09-DC-T01 → ODG-HR09-DC-KPI01. **ODG-HR09-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/05-HR09-CS-consumer-staples/0-The-Origin-Story/sprint/consumer-staples-hr09-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR09 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/intelligence-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr09-people-analytics.md) · [matching Notion HR09 page](https://app.notion.com/p/3d0ce6de60898114b76cc7597a79d932).
