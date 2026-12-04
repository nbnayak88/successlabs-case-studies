# OHS-HR06 — Learning and mobility

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OHS-HR06

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR06) and adapted to Health Care; people, records and measures are fictional. **Enterprise sponsors:** OHS-P03, OHS-P06, OHS-P07. **Master anchors:** OHS-M03, OHS-M11, OHS-M18, OHS-M19. **Lead:** Nina Fernandes.

**Teaching profile:** OmniHealth Systems Ltd · 126,000 employees (fictional) · 19 countries.

### A — Understand (master 01–04)
**Mission:** **Turn learning into verified capability and fair movement while protecting safety.**
OmniHealth Systems runs 86 hospitals, 440 clinics and 670 diagnostic centres in 19 countries with 126,000 employees. Learning, competence assessment, professional registration and clinical privileges are different things held by different people.

**Incident:** A diagnostic worker completed a module during unpaid time. After publication, the role requirement changed. The only assessment window ran in daytime, the worker was on nights, and the dashboard showed them as not meeting the role.

**Personas and proposed decision rights:**
- **OHS-HR06-P01 — Nina Fernandes, Chief Learning and Mobility Architect:** Join learning, evidence and opportunity without confusing them. Same name as enterprise persona OHS-P06. Proposed domain design owner; sponsor approves funding.
- **OHS-HR06-P02 — Samira Khan, Diagnostic Worker on night shift:** A stable requirement and an assessment they can reach. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OHS-HR06-P03 — Dr. Mei Lin, Medical and Clinical Governance Director:** Privilege decided only by credentialing authority. Same name as enterprise persona OHS-P11. Domain counterpart; validate authority during discovery.
- **OHS-HR06-P04 — Rebecca Stein, Clinical Education Lead:** Assessors and protected learning time. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OHS-HR06-P05 — Dr. Ingrid Holm, Diagnostic Centre Manager:** Safe overnight cover with honest status. Synthetic character added for this case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Applying the new requirement at once protects consistency but strands staff. Delaying it may leave a real gap. Neither a completion nor a dashboard grants a clinical privilege.

**Discovery questions:** When does a changed requirement take effect for people already assigned? Who assesses night-shift staff? How is learning in unpaid time handled? What may Learning say about clinical privilege? What does a dashboard show during a transition?

**Today:** Competence folders are held ward by ward; Professional registrations are tracked separately; Night staff learn between patients; Privileging sits with medical committees; Agency staff arrive with paper evidence; Digital-care roles are newly forming.

**Options:** retain and control existing local practice; impose a uniform curriculum; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OHS-HR06-CAP01 capability group:** role and skill framework; assigned learning; competence evidence; authorization handover; opportunity matching.

**OHS-HR06-VS01 value stream:** Need → assign → learn → assess → authorize (outside Learning) → apply → renew.

**Information objects:** role requirement and effective date; learning item and revision; completion; practical assessment; assessor scope; credential and expiry; skill and source; opportunity application. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Learning manages assignments and learning records; qualified people judge competence; the accountable clinical owner and source systems decide authorization; Opportunity Marketplace recommends and people decide. This is a proposed design, not a configured tenant.

**OHS-HR06-ADR01 (proposed):** Version every requirement with an effective date and transition, offer night-shift assessment, record learning time fairly, and keep clinical privilege with the credentialing authority, outside Learning.

### D — Transformation (master 13–16)
**OHS-HR06-DC-REQ01:** every readiness status states what was completed, what was assessed, by whom and until when. **OHS-HR06-DC-REQ02:** missing, stale or disputed evidence shows as unknown to an accountable owner.

**OHS-HR06-DC-EXP01 — delivery experiment:** with synthetic data, run two pilots: laboratory assistant to diagnostic technician, and ward support to digital care coordination. Replay the decision scenes, compare outcomes and collect learner feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the safety owner, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Rule Moved:** A diagnostic role gains a new requirement after a worker has completed the earlier module. The dashboard now shows them as not meeting the role.
- **Window Closed:** The only assessment window was daytime this week. The worker is on nights and cover cannot be found.
- **Dashboard Is Not Privilege:** A manager asks to roster a newly trained colleague for a procedure because the training tile is green.

**OHS-HR06-DC-T01 test portfolio:** The Rule Moved; Window Closed; expired credential; stale feed; assessor outside scope; correction of a wrong completion. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented):

| Record | Situation | Learning status | Expected handling |
|---|---|---|---|
| OHS-HR06-R01 | The Rule Moved | Course complete | Not ready; name the missing evidence |
| OHS-HR06-R02 | Window Closed | In progress or unclear | Hold the claim and open a development step |
| OHS-HR06-R03 | Credential past its expiry date | Complete, expired | Show expired; route renewal to the owner |
| OHS-HR06-R04 | Feed older than its agreed limit | Unknown | Show unknown with last refresh time |
| OHS-HR06-R05 | Clean record, comparison case | Complete and assessed | Send to the authorization owner for decision |

**Design areas to test:** purpose, completion, competence, registration, privilege boundary; role, setting, skill, level, supervision; person, facility, unit, profession, shift; item, clinical guideline, version, accreditation, language; requirement, accreditation basis, effective date, transition; unit, role, items, trigger, grace period; protected time, device, offline, language; session, shift, simulation seats, assessor, ward cover; skill, setting, criteria, assessor, supervised cases; assessor, profession, scope, validity; provider, course, accreditation points, date, batch; completion, time worked, correction, approver; role, task, evidence, status, effective date; registration, profession, expiry, primary source; waiver, requirement, reason, end, approver; skill, source, assessed flag, setting, date; assignment, unit, skills, supervision, release; applicant, gap, supervised plan, release; role, facility, profession, action; purpose, health data exclusion, retention, residency; guideline source, draft, clinical review, version; feed, owner, registry change, roster effect; person, skill, ward folder, signer; message, shift, behaviour sought, opt-out; time to assessed competence, night reach, unpaid time.

**Simulation:** act as Nina Fernandes; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OHS-HR06-DC-KPI01:** Evidence-backed readiness = people shown ready who have current assessed evidence / all people shown ready; pair with unknown rate and access to learning by shift or work setting. Baseline and target are not set.

**Trace:** OHS-HR06-CAP01 → OHS-HR06-VS01 → OHS-HR06-DC-REQ01/02 → OHS-HR06-ADR01 → OHS-HR06-DC-EXP01 → OHS-HR06-DC-T01 → OHS-HR06-DC-KPI01. **OHS-HR06-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/06-HR06-HC-health-care/0-The-Origin-Story/sprint/health-care-learning-mobility-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR06 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/learning-mobility-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr06-learning-mobility.md) · [matching Notion HR06 page](https://app.notion.com/p/3d0ce6de60898149b272e841720ddc7a).
