# OGU-HR06 — Learning and mobility

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OGU-HR06

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR06) and adapted to Utilities; people, records and measures are fictional. **Enterprise sponsors:** OGU-P04, OGU-P07, OGU-P08. **Master anchors:** OGU-M03, OGU-M09, OGU-M11, OGU-M18. **Lead:** Grace Menon.

**Teaching profile:** OmniGrid Utilities Ltd · 38,000 employees (fictional) · 17 countries.

### A — Understand (master 01–04)
**Mission:** **Turn learning into verified capability and fair movement while protecting safety.**
OmniGrid Utilities runs generation, networks, retail energy and water services in 17 countries with 38,000 employees. Field authorizations are specific to network, voltage, asset and region, and must survive emergencies.

**Incident:** An electricity field technician applied to water operations. A current confined-space course appeared to satisfy the new role, but it covered a different equipment context and did not include the water asset’s isolation practice.

**Personas and proposed decision rights:**
- **OGU-HR06-P01 — Grace Menon, Chief Learning and Mobility Architect:** Join learning, evidence and opportunity without confusing them. Same name as enterprise persona OGU-P11. Proposed domain design owner; sponsor approves funding.
- **OGU-HR06-P02 — Stefan Berger, Electricity Field Technician moving to water operations:** Credit for experience and a fair test of the difference. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OGU-HR06-P03 — Dr. Amina Yusuf, Network Authorization and Safety Director:** No authorization from course title alone. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OGU-HR06-P04 — Nadia Fernandes, Technical Training Centre Lead:** Context-specific content and assessors. Same name as enterprise persona OGU-P07. Domain counterpart; validate authority during discovery.
- **OGU-HR06-P05 — Lars Nyman, Water Operations Manager:** A rota built on authorized people. Synthetic character added for this case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Accepting the course fills the rota. Requiring full requalification discards real experience. Assessing only the difference takes scarce experts off live work.

**Discovery questions:** Which prior evidence transfers between networks? Who assesses the difference in context? Where does network authorization live? How is emergency deployment limited? What may a match say about authorized work?

**Today:** Authorization cards are held per network area; Contractor competence arrives from schemes; Control rooms phone to confirm status; Remote crews work with weak connectivity; Retirements are removing hard-won knowledge; Grid-analytics roles are new.

**Options:** retain and control existing local practice; impose a uniform curriculum; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OGU-HR06-CAP01 capability group:** role and skill framework; assigned learning; competence evidence; authorization handover; opportunity matching.

**OGU-HR06-VS01 value stream:** Need → assign → learn → assess → authorize (outside Learning) → apply → renew.

**Information objects:** role requirement and effective date; learning item and revision; completion; practical assessment; assessor scope; credential and expiry; skill and source; opportunity application. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Learning manages assignments and learning records; qualified people judge competence; the accountable safety owner and source systems decide authorization; Opportunity Marketplace recommends and people decide. This is a proposed design, not a configured tenant.

**OGU-HR06-ADR01 (proposed):** Compare requirements context by context, recognise what transfers, assess the difference under supervision, and keep network authorization with the authorizing engineer, with SAP SuccessFactors Learning holding records.

### D — Transformation (master 13–16)
**OGU-HR06-DC-REQ01:** every readiness status states what was completed, what was assessed, by whom and until when. **OGU-HR06-DC-REQ02:** missing, stale or disputed evidence shows as unknown to an accountable owner.

**OGU-HR06-DC-EXP01 — delivery experiment:** with synthetic data, run two pilots: electricity field work to water operations, and control-room support to grid analytics. Replay the decision scenes, compare outcomes and collect learner feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the safety owner, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Different Water:** An electricity field technician with a current confined-space course is proposed for a water pumping asset with different isolation practice.
- **Storm Night:** Mutual-aid crews arrive during a storm and their competence records cannot be confirmed.
- **The Veteran Retires:** The only assessor for an ageing pump type retires next month and no method is written down.

**OGU-HR06-DC-T01 test portfolio:** Different Water; Storm Night; expired credential; stale feed; assessor outside scope; correction of a wrong completion. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented):

| Record | Situation | Learning status | Expected handling |
|---|---|---|---|
| OGU-HR06-R01 | Different Water | Course complete | Not ready; name the missing evidence |
| OGU-HR06-R02 | Storm Night | In progress or unclear | Hold the claim and open a development step |
| OGU-HR06-R03 | Credential past its expiry date | Complete, expired | Show expired; route renewal to the owner |
| OGU-HR06-R04 | Feed older than its agreed limit | Unknown | Show unknown with last refresh time |
| OGU-HR06-R05 | Clean record, comparison case | Complete and assessed | Send to the authorization owner for decision |

**Design areas to test:** purpose, course, context, competence, authorization; role, network, asset type, skill, level; person, area, network, crew, contract; item, network, asset, procedure revision, language; requirement, licence condition, interval, area; role, network, region, items, end date; offline access, travel, shift, language; session, training yard, shift, seats, expert; task, asset, criteria, assessor, supervised hours; assessor, network scope, validity, independence; scheme, card number, category, expiry, batch; completion, work order, correction, approver; asset, task, evidence, authorization, status; licence, class, expiry, regulator check; waiver, emergency, reason, end, approver; skill, source, observed flag, network, date; assignment, network, supervision, skills, release; applicant, difference plan, release, cover; role, area, contractor boundary, action; purpose, critical infrastructure data, retention; procedure source, draft, engineer review, version; feed, owner, outage behaviour, change, alert; person, card, paper authorization, source; message, crew, behaviour sought, opt-out; time to context competence, expert load, unknowns.

**Simulation:** act as Grace Menon; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OGU-HR06-DC-KPI01:** Evidence-backed readiness = people shown ready who have current assessed evidence / all people shown ready; pair with unknown rate and access to learning by shift or work setting. Baseline and target are not set.

**Trace:** OGU-HR06-CAP01 → OGU-HR06-VS01 → OGU-HR06-DC-REQ01/02 → OGU-HR06-ADR01 → OGU-HR06-DC-EXP01 → OGU-HR06-DC-T01 → OGU-HR06-DC-KPI01. **OGU-HR06-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/10-HR06-UT-utilities/0-The-Origin-Story/sprint/utilities-hr06-origin-story.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR06 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/learning-mobility-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr06-learning-mobility.md) · [matching Notion HR06 page](https://app.notion.com/p/3d0ce6de60898112b3f1ccb28e3d75aa).
