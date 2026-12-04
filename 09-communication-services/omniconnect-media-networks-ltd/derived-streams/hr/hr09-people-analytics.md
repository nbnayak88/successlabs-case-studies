# OCN-HR09 — Workforce intelligence

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OCN-HR09

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR09) and adapted to Communication Services; people, records and amounts are fictional. **Enterprise sponsors:** OCN-P04, OCN-P07, OCN-P08. **Master anchors:** OCN-M03, OCN-M09, OCN-M11, OCN-M18. **Lead:** Nadia Fernandes.

**Teaching profile:** OmniConnect Media Networks Ltd · 62,000 employees (fictional) · 28 countries.

### A — Understand (master 01–04)
**Mission:** **Turn trusted workforce data into explainable decisions and measurable action, not employee surveillance.**
OmniConnect provides mobile and 5G, fibre, media and streaming, enterprise network and advertising services with 62,000 employees in 28 countries.

**Incident:** For a service peak, one report shows 100 people and another 120 employments. Only 80 are task-ready and a model recommends more overtime.

**Personas and proposed decision rights:**
- **OCN-HR09-P01 — Nadia Fernandes, Group Chief Human Resources Officer:** Staffing evidence that includes rest and readiness. Same name as enterprise persona OCN-P07. Proposed domain design owner; sponsor approves funding.
- **OCN-HR09-P02 — Marcus Okoro, Service Assurance and NOC Director:** Task-ready cover for the service peak. Same name as enterprise persona OCN-P08. Domain counterpart; validate authority during discovery.
- **OCN-HR09-P03 — Kiran Shah, Workforce Data Product Manager:** Reconciled people, employments and readiness. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCN-HR09-P04 — Valerie Dubois, Employee Privacy Representative:** No opaque prediction, hidden scoring or surveillance. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCN-HR09-P05 — Ravi Patel, Field Operations Manager:** Actions a team can take this week. Same name as enterprise persona OCN-P14. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Averaging or trusting the bigger number fills a slide. Overtime may be recommended to people who lack readiness or rest.

**Discovery questions:** Which population answers the peak question? What makes someone task-ready? Should an overtime recommendation be shown? May subscriber or audience data be joined? What may an agent draft, and what must a person decide?

**Today:** People and employments mixed; Readiness held by field teams; Overtime recommended without rest data; NOC and field hierarchies differ; Media and network roles defined differently; Reports copied into slide decks.

**Options:** keep local reporting under control; move to one enterprise metric model; or use a governed common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OCN-HR09-CAP01 capability group:** decision inventory; metric definition; data quality and lineage; reporting; access and cohort protection; planning scenarios; action review.

**OCN-HR09-VS01 value stream:** Decision need → define metric → govern data → analyze → decide → evaluate.

**Information objects:** metric definition; as-of date; population; lineage; forecast horizon; cohort; decision log. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and domain applications own source facts; SAP SuccessFactors Story reports read live SuccessFactors data; People Intelligence and planning tools are separately licensed options; analytics never overwrites a source fact. Subscription and tool availability must be verified. This is a proposed design, not a configured tenant.

**OCN-HR09-ADR01 (proposed):** Separate people, employments, contracted capacity and task-ready coverage before considering alternatives, and keep subscriber data out of workforce views.

### D — Transformation (master 13–16)
**OCN-HR09-DC-REQ01:** every published measure states its population, as-of date, definition version and lineage. **OCN-HR09-DC-REQ02:** a missing, conflicting or suppressed value stays visible as such to an accountable owner and is never averaged or inferred.

**OCN-HR09-DC-EXP01 — delivery experiment:** with synthetic data, answer one real decision for a small population, replay the decision scenes, reconcile totals to source records and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; data, privacy, security and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Two Headcounts:** People and employment totals differ before a service peak.
- **The Overtime Suggestion:** A model recommends overtime although rest and readiness are not included.
- **The Audience Join:** An analyst proposes joining audience data to staff data to explain demand.

**OCN-HR09-DC-T01 test portfolio:** Two Headcounts; The Overtime Suggestion; concurrent employments; stale load; small-cohort filter; reorganised hierarchy. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Rows affected | Expected handling |
|---|---|---|---|
| OCN-HR09-R01 | Two Headcounts | 10 | Separate the units and show the date |
| OCN-HR09-R02 | The Overtime Suggestion | 4 | Named decision; no individual inference |
| OCN-HR09-R03 | The Audience Join | 3 | Suppress or refuse, with the reason |
| OCN-HR09-R04 | One source feed arrives late | 12 | Show freshness and hold the total |
| OCN-HR09-R05 | Reconciled measure, comparison case | 8 | Publish with definition and lineage |

**Design areas to test:** service decision, purpose, prohibited use; peak cover decision, owner, action; person, employment, assignment, region, validity; measure, formula, business, owner, version; headcount, FTE, task-ready, vacancy; as-of date, snapshot, region, valid from; region, network domain, parent, effective date; field, region, error, owner, due date; readiness, roster, ticket demand, person key; contractor, work order, readiness, period; report, owner, audience, review date; query, join, filter, snapshot; threshold, owner, action, due date; team size, filter, suppression, export; role, region population, field, action; file, recipient, schedule, expiry; attribute, legal basis, aggregation; data product, entitlement, refresh; source count, loaded count, rejects, time; scenario, peak demand, ready supply, range; signal, features, error, review; question, definition, citation, log; report, usage, owner, target; release note, regression, certification; decision, evidence, action, result.

**Simulation:** act as Nadia Fernandes; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OCN-HR09-DC-KPI01:** Metric consistency = published metric instances that reconcile / instances tested; pair with open quality defects and failed cohort or access tests. Baseline and target are not set.

**Trace:** OCN-HR09-CAP01 → OCN-HR09-VS01 → OCN-HR09-DC-REQ01/02 → OCN-HR09-ADR01 → OCN-HR09-DC-EXP01 → OCN-HR09-DC-T01 → OCN-HR09-DC-KPI01. **OCN-HR09-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/09-HR09-COM-communication-services/0-The-Origin-Story/sprint/communication-services-hr09-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR09 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/intelligence-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr09-people-analytics.md) · [matching Notion HR09 page](https://app.notion.com/p/3d0ce6de608981a5ba59fc50d6dc7ba6).
