# OTS-HR06 — Learning and mobility

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OTS-HR06

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR06) and adapted to Information Technology; people, records and measures are fictional. **Enterprise sponsors:** OTS-P06, OTS-P07, OTS-P13. **Master anchors:** OTS-M03, OTS-M09, OTS-M11, OTS-M18. **Lead:** Sofia Tan.

**Teaching profile:** OmniTech Solutions Ltd · 98,000 employees (fictional) · 41 countries.

### A — Understand (master 01–04)
**Mission:** **Turn learning into verified capability and fair movement while protecting security.**
OmniTech Solutions builds software, cloud and managed services in 41 countries with 98,000 employees. Skills expire quickly, client contracts set their own access rules and cyber-sensitive platform teams need more than a certificate.

**Incident:** A learner completed a cloud course and its lab. The lab had used a superseded security policy. A staffing view suggested the learner for a cyber-sensitive platform team, whose client requires a separate access review before anyone joins.

**Personas and proposed decision rights:**
- **OTS-HR06-P01 — Sofia Tan, Chief Learning and Mobility Architect:** Join learning, evidence and opportunity without confusing them. Same name as enterprise persona OTS-P06. Proposed domain design owner; sponsor approves funding.
- **OTS-HR06-P02 — Arvind Rao, Platform Engineer seeking a cyber-sensitive assignment:** Credit for learning and a clear route to access. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OTS-HR06-P03 — Omar Haddad, Chief Information Security Officer:** No access inferred from a course. Same name as enterprise persona OTS-P10. Domain counterpart; validate authority during discovery.
- **OTS-HR06-P04 — Nadia Fernandes, Engineering Academy Lead:** Labs that match current policy. Same name as enterprise persona OTS-P07. Domain counterpart; validate authority during discovery.
- **OTS-HR06-P05 — Viktor Hanak, Client Delivery Lead:** A staffing date that can be defended. Synthetic character added for this case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Treating the course as readiness meets the date. Rebuilding the lab and waiting for access review misses it. Hiding the policy change damages trust.

**Discovery questions:** How is a lab marked when its policy is superseded? What closes the gap without repeating everything? Who grants access to a client platform? What may a skills match propose? How are vendor certificates verified and aged?

**Today:** Vendor certificates are tracked in team sheets; Labs are copied between teams and rarely retired; Bench staff learn between assignments; Client access rules differ by contract; Skills profiles are self-declared; Applied-AI work has no agreed levels.

**Options:** retain and control existing local practice; impose a uniform curriculum; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OTS-HR06-CAP01 capability group:** role and skill framework; assigned learning; competence evidence; authorization handover; opportunity matching.

**OTS-HR06-VS01 value stream:** Need → assign → learn → assess → authorize (outside Learning) → apply → renew.

**Information objects:** role requirement and effective date; learning item and revision; completion; practical assessment; assessor scope; credential and expiry; skill and source; opportunity application. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Learning manages assignments and learning records; qualified people judge competence; the accountable security owner and source systems decide authorization; Opportunity Marketplace recommends and people decide. This is a proposed design, not a configured tenant.

**OTS-HR06-ADR01 (proposed):** Version labs against current policy, show the course as completed on an earlier policy, offer a short delta lab, and keep access approval with the client and security owners, outside Learning.

### D — Transformation (master 13–16)
**OTS-HR06-DC-REQ01:** every readiness status states what was completed, what was assessed, by whom and until when. **OTS-HR06-DC-REQ02:** missing, stale or disputed evidence shows as unknown to an accountable owner.

**OTS-HR06-DC-EXP01 — delivery experiment:** with synthetic data, run two pilots: application support to cloud operations, and infrastructure engineer to platform security. Replay the decision scenes, compare outcomes and collect learner feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the security owner, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Yesterday’s Policy:** A learner passes a cloud lab built on a superseded security policy and is suggested for a cyber-sensitive platform team.
- **The Client’s Door:** A trained engineer must start Monday, but the client’s separate access review has not begun.
- **Self-Declared Expert:** A profile claims advanced identity skills and a bid team plans to name the person to a client.

**OTS-HR06-DC-T01 test portfolio:** Yesterday’s Policy; The Client’s Door; expired credential; stale feed; assessor outside scope; correction of a wrong completion. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented):

| Record | Situation | Learning status | Expected handling |
|---|---|---|---|
| OTS-HR06-R01 | Yesterday’s Policy | Course complete | Not ready; name the missing evidence |
| OTS-HR06-R02 | The Client’s Door | In progress or unclear | Hold the claim and open a development step |
| OTS-HR06-R03 | Credential past its expiry date | Complete, expired | Show expired; route renewal to the owner |
| OTS-HR06-R04 | Feed older than its agreed limit | Unknown | Show unknown with last refresh time |
| OTS-HR06-R05 | Clean record, comparison case | Complete and assessed | Send to the authorization owner for decision |

**Design areas to test:** purpose, course, lab policy version, demonstrated skill, access; role, technology, skill, level, currency date; person, practice, client assignment, location, contract; item, product version, policy version, lab image, owner; requirement, client contract, interval, evidence; role, client, items, start and end; bench time, remote access, lab quota, language; cohort, time zone, sandbox, capacity, mentor; task, environment, policy version, reviewer, date; reviewer, technology scope, independence; vendor, certificate ID, expiry, verification, batch; completion, lab log, correction, approver; role, client, evidence, status, policy date; certification, issuer, level, expiry, check; waiver, requirement, reason, end, approver; skill, source, verified flag, date; project, skills, client restrictions, effort; applicant, delta plan, release, knowledge handover; role, client boundary, privileged action; purpose, telemetry, retention, residency; source docs, draft, security review, version; feed, owner, API version, secret rotation, alert; person, certificate, legacy skill, source date; message, team, behaviour sought, opt-out; time to verified skill, stale share, lab currency.

**Simulation:** act as Sofia Tan; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OTS-HR06-DC-KPI01:** Evidence-backed readiness = people shown ready who have current assessed evidence / all people shown ready; pair with unknown rate and access to learning by shift or work setting. Baseline and target are not set.

**Trace:** OTS-HR06-CAP01 → OTS-HR06-VS01 → OTS-HR06-DC-REQ01/02 → OTS-HR06-ADR01 → OTS-HR06-DC-EXP01 → OTS-HR06-DC-T01 → OTS-HR06-DC-KPI01. **OTS-HR06-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/08-HR06-IT-information-technology/0-The-Origin-Story/sprint/information-technology-hr06-origin-story.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR06 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/learning-mobility-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr06-learning-mobility.md) · [matching Notion HR06 page](https://app.notion.com/p/3d0ce6de608981529b8ed7786573b3c1).
