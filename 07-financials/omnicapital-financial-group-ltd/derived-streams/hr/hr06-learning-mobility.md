# OCF-HR06 — Learning and mobility

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OCF-HR06

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR06) and adapted to Financials; people, records and measures are fictional. **Enterprise sponsors:** OCF-P05, OCF-P07. **Master anchors:** OCF-M03, OCF-M10, OCF-M11, OCF-M18. **Lead:** Farah Qureshi.

**Teaching profile:** OmniCapital Financial Group Ltd · 32 countries · Banking, insurance, wealth and payments.

### A — Understand (master 01–04)
**Mission:** **Turn learning into verified capability and fair movement while protecting conduct.**
OmniCapital Financial Group works across banking, insurance, wealth, payments and markets in 32 countries. Training, competence, licensing and permission to advise are separate, and each has a different accountable owner.

**Incident:** An adviser completed a product course and was still learning. A team lead saw the completion and began booking customer advice meetings, although no competence sign-off or permission existed for that product.

**Personas and proposed decision rights:**
- **OCF-HR06-P01 — Farah Qureshi, Chief Learning and Mobility Architect:** Join learning, evidence and opportunity without confusing them. Synthetic character added for this case. Proposed domain design owner; sponsor approves funding.
- **OCF-HR06-P02 — Liam O’Connor, Financial Adviser learning a new product:** Honest status and supervised practice. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OCF-HR06-P03 — Dr. Helena Voss, Chief Compliance and Authorization Officer:** No advice without competence and permission. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OCF-HR06-P04 — Ritu Bansal, Professional Standards Academy Lead:** Content per product and legal entity. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OCF-HR06-P05 — Pooja Desai, Branch and Wealth Business Head:** Customers served by permitted people. Synthetic character added for this case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Using completions as permission is quick. Cancelling meetings disappoints customers. Supervised meetings need a licensed colleague’s time.

**Discovery questions:** What three states must every view separate? Which record grants permission to advise? What happens to meetings already booked? How is supervised practice recorded? What may an opportunity match say about licensed work?

**Today:** Licensing registers sit with compliance teams; Product training differs by legal entity; Supervision notes are held by team leads; Contact-centre staff learn between calls; Annual refreshers cluster at year end; Movers carry access before new learning.

**Options:** retain and control existing local practice; impose a uniform curriculum; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OCF-HR06-CAP01 capability group:** role and skill framework; assigned learning; competence evidence; authorization handover; opportunity matching.

**OCF-HR06-VS01 value stream:** Need → assign → learn → assess → authorize (outside Learning) → apply → renew.

**Information objects:** role requirement and effective date; learning item and revision; completion; practical assessment; assessor scope; credential and expiry; skill and source; opportunity application. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Learning manages assignments and learning records; qualified people judge competence; the accountable compliance owner and source systems decide authorization; Opportunity Marketplace recommends and people decide. This is a proposed design, not a configured tenant.

**OCF-HR06-ADR01 (proposed):** Separate completion, competence and permission in every view, require supervisor sign-off and the licensing record before advice, and offer supervised practice, with SAP SuccessFactors Learning never granting permission.

### D — Transformation (master 13–16)
**OCF-HR06-DC-REQ01:** every readiness status states what was completed, what was assessed, by whom and until when. **OCF-HR06-DC-REQ02:** missing, stale or disputed evidence shows as unknown to an accountable owner.

**OCF-HR06-DC-EXP01 — delivery experiment:** with synthetic data, run two pilots: branch service to licensed advice, and operations to financial-crime analysis. Replay the decision scenes, compare outcomes and collect learner feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the conduct owner, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Booked Too Early:** An adviser has completed a product course but has no competence sign-off. A team lead has booked three customer advice meetings.
- **Entity Border:** An adviser moves to another legal entity. The old course appears complete but the licence does not carry over.
- **December Rush:** Thousands of refreshers are due in the last week and pass rates look perfect in very short sittings.

**OCF-HR06-DC-T01 test portfolio:** Booked Too Early; Entity Border; expired credential; stale feed; assessor outside scope; correction of a wrong completion. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented):

| Record | Situation | Learning status | Expected handling |
|---|---|---|---|
| OCF-HR06-R01 | Booked Too Early | Course complete | Not ready; name the missing evidence |
| OCF-HR06-R02 | Entity Border | In progress or unclear | Hold the claim and open a development step |
| OCF-HR06-R03 | Credential past its expiry date | Complete, expired | Show expired; route renewal to the owner |
| OCF-HR06-R04 | Feed older than its agreed limit | Unknown | Show unknown with last refresh time |
| OCF-HR06-R05 | Clean record, comparison case | Complete and assessed | Send to the authorization owner for decision |

**Design areas to test:** purpose, completion, competence, licence, permission; role, product, entity, skill, level; person, legal entity, role, supervisor, country; item, product, regulation, version, market; requirement, regulatory basis, interval, consequence; entity, role, product, items, removal date; protected time, accessibility, language, device; session, market, seats, supervisor, exam slot; scenario, product, criteria, supervisor, date; supervisor, product scope, licence, independence; provider, qualification, date, entity, batch; completion, attempt, duration, correction; adviser, product, evidence, status, effective date; licence, regulator, jurisdiction, expiry, check; waiver, requirement, reason, end, approver; skill, source, assessed flag, product, date; assignment, team, skills, conflicts check, release; applicant, gap, supervised plan, release; role, entity, barrier, action; purpose, retention, cross-border rule, access log; policy source, draft, legal review, version; feed, owner, schema change, permission effect; person, qualification, legacy record, source; message, team, behaviour sought, opt-out; time to competence, supervision ratio, breaches found.

**Simulation:** act as Farah Qureshi; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OCF-HR06-DC-KPI01:** Evidence-backed readiness = people shown ready who have current assessed evidence / all people shown ready; pair with unknown rate and access to learning by shift or work setting. Baseline and target are not set.

**Trace:** OCF-HR06-CAP01 → OCF-HR06-VS01 → OCF-HR06-DC-REQ01/02 → OCF-HR06-ADR01 → OCF-HR06-DC-EXP01 → OCF-HR06-DC-T01 → OCF-HR06-DC-KPI01. **OCF-HR06-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/07-HR06-FIN-financials/0-The-Origin-Story/sprint/financials-learning-mobility-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR06 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/learning-mobility-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr06-learning-mobility.md) · [matching Notion HR06 page](https://app.notion.com/p/4b41534a51ea460daf77848e33b2e003).
