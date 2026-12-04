# OCN-HR06 — Learning and mobility

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OCN-HR06

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR06) and adapted to Communication Services; people, records and measures are fictional. **Enterprise sponsors:** OCN-P04, OCN-P07, OCN-P08. **Master anchors:** OCN-M03, OCN-M09, OCN-M11, OCN-M18. **Lead:** Arjun Mehta.

**Teaching profile:** OmniConnect Media Networks Ltd · 62,000 employees (fictional) · 28 countries.

### A — Understand (master 01–04)
**Mission:** **Turn learning into verified capability and fair movement while protecting safety.**
OmniConnect Media Networks runs mobile and 5G, fiber, media and streaming, enterprise networks and advertising in 28 countries with 62,000 employees. Legacy-network staff are being moved into fiber and software-led work.

**Incident:** A legacy-network field technician completed classroom fiber training and appeared on tomorrow’s fiber assignment. No observed practice and no local authorization for the site existed.

**Personas and proposed decision rights:**
- **OCN-HR06-P01 — Arjun Mehta, Chief Learning and Mobility Architect:** Join learning, evidence and opportunity without confusing them. Same name as enterprise persona OCN-P04. Proposed domain design owner; sponsor approves funding.
- **OCN-HR06-P02 — Pieter Janssen, Legacy-network Field Technician moving to fiber:** Practice and a fair route before solo work. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OCN-HR06-P03 — Dr. Salma Aziz, Field Safety and Authorization Director:** No site work without observed practice and local authorization. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OCN-HR06-P04 — Nadia Fernandes, Network Academy Lead:** Rigs, pairing and assessor coverage. Same name as enterprise persona OCN-P07. Domain counterpart; validate authority during discovery.
- **OCN-HR06-P05 — Rasmus Holt, Fiber Rollout Manager:** Install dates built on real eligibility. Synthetic character added for this case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Sending the technician keeps the promise. Holding them back slows the fiber rollout and the reskilling story. Pairing with an experienced installer costs two people for one job.

**Discovery questions:** What may a technician do with classroom completion only? Who observes fiber practice and grants local authorization? How does dispatch see eligibility? How are legacy skills recognized in the new path? What may an opportunity match promise?

**Today:** Dispatch tools hold their own skill codes; Classroom results arrive after the course week; Field crews work alone and far apart; Contractors splice under separate records; Legacy skills are not mapped to fiber; Network-software roles are loosely defined.

**Options:** retain and control existing local practice; impose a uniform curriculum; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OCN-HR06-CAP01 capability group:** role and skill framework; assigned learning; competence evidence; authorization handover; opportunity matching.

**OCN-HR06-VS01 value stream:** Need → assign → learn → assess → authorize (outside Learning) → apply → renew.

**Information objects:** role requirement and effective date; learning item and revision; completion; practical assessment; assessor scope; credential and expiry; skill and source; opportunity application. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Learning manages assignments and learning records; qualified people judge competence; the accountable safety owner and source systems decide authorization; Opportunity Marketplace recommends and people decide. This is a proposed design, not a configured tenant.

**OCN-HR06-ADR01 (proposed):** Allow paired, supervised work only, require observed practice and local authorization before solo assignment, with SAP SuccessFactors Learning holding records and dispatch reading eligibility without changing it.

### D — Transformation (master 13–16)
**OCN-HR06-DC-REQ01:** every readiness status states what was completed, what was assessed, by whom and until when. **OCN-HR06-DC-REQ02:** missing, stale or disputed evidence shows as unknown to an accountable owner.

**OCN-HR06-DC-EXP01 — delivery experiment:** with synthetic data, run two pilots: copper network technician to fiber installer, and field engineer to network automation. Replay the decision scenes, compare outcomes and collect learner feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the safety owner, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Tomorrow at Eight:** A technician with classroom fiber training only is assigned to a solo customer install tomorrow morning.
- **Dispatch Code Drift:** The dispatch tool still carries a skill code that includes an expired ladder and height requirement.
- **Where Do I Practise?:** A rural crew member has no training rig within reach and the legacy work ends next quarter.

**OCN-HR06-DC-T01 test portfolio:** Tomorrow at Eight; Dispatch Code Drift; expired credential; stale feed; assessor outside scope; correction of a wrong completion. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented):

| Record | Situation | Learning status | Expected handling |
|---|---|---|---|
| OCN-HR06-R01 | Tomorrow at Eight | Course complete | Not ready; name the missing evidence |
| OCN-HR06-R02 | Dispatch Code Drift | In progress or unclear | Hold the claim and open a development step |
| OCN-HR06-R03 | Credential past its expiry date | Complete, expired | Show expired; route renewal to the owner |
| OCN-HR06-R04 | Feed older than its agreed limit | Unknown | Show unknown with last refresh time |
| OCN-HR06-R05 | Clean record, comparison case | Complete and assessed | Send to the authorization owner for decision |

**Design areas to test:** purpose, classroom, observed practice, local authorization; role, network technology, skill, level, legacy mapping; person, region, depot, contract, crew; item, technology, equipment vendor, revision, language; requirement, hazard, site type, interval; role, technology, region, items, removal; mobile offline, travel, language, daylight; rig, session, travel, shift, mentor; task, site type, criteria, observer, date; assessor, technology, region, independence; contractor, certificate, code, date, batch; completion, job ID, correction, approver; job type, site, evidence, authorization, status; licence, class, expiry, verification; waiver, outage, reason, end, approver; skill, source, observed flag, technology, date; assignment, region, supervision, skills, travel; applicant, gap, pairing plan, release; role, region, contractor boundary, action; purpose, location trace, retention, labour terms; vendor manual, draft, reviewer, version; feed, owner, code mapping, change, alert; person, legacy skill, certificate, source; message, crew, behaviour sought, opt-out; time to solo authorization, rework, pairing reach.

**Simulation:** act as Arjun Mehta; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OCN-HR06-DC-KPI01:** Evidence-backed readiness = people shown ready who have current assessed evidence / all people shown ready; pair with unknown rate and access to learning by shift or work setting. Baseline and target are not set.

**Trace:** OCN-HR06-CAP01 → OCN-HR06-VS01 → OCN-HR06-DC-REQ01/02 → OCN-HR06-ADR01 → OCN-HR06-DC-EXP01 → OCN-HR06-DC-T01 → OCN-HR06-DC-KPI01. **OCN-HR06-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/09-HR06-COM-communication-services/0-The-Origin-Story/sprint/communication-services-hr06-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR06 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/learning-mobility-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr06-learning-mobility.md) · [matching Notion HR06 page](https://app.notion.com/p/3d0ce6de608981e88cd7d9604ef0eb4e).
