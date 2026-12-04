# OVC-HR06 — Learning and mobility

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OVC-HR06

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR06) and adapted to Consumer Discretionary; people, records and measures are fictional. **Enterprise sponsors:** OVC-P04, OVC-P05, OVC-P08, OVC-P09, OVC-P10, OVC-P16. **Master anchors:** OVC-M03, OVC-M09, OVC-M10, OVC-M15, OVC-M18. **Lead:** Priya Raman.

**Teaching profile:** OmniVibe Consumer Ltd · 72,000 employees (fictional) · 48 countries.

### A — Understand (master 01–04)
**Mission:** **Turn learning into verified capability and fair movement while protecting service.**
OmniVibe Consumer serves customers through 3,200 owned and franchise stores, 14 e-commerce sites and 26 distribution centres in 48 countries, with 72,000 employees. Roles are shifting between store service, digital advice and fulfilment, with large seasonal and part-time populations.

**Incident:** A store associate completed the digital-advice pathway and was shown as ready for a live advisory role. Nobody had observed the associate handle a customer conversation, and franchise colleagues doing the same work had no access to the pathway at all.

**Personas and proposed decision rights:**
- **OVC-HR06-P01 — Priya Raman, Chief Learning and Mobility Architect:** Join learning, evidence and opportunity without confusing them. Synthetic character added for this case. Proposed domain design owner; sponsor approves funding.
- **OVC-HR06-P02 — Mateo Garcia, Store Associate seeking a digital-advice role:** Recognition for what they can really do. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OVC-HR06-P03 — Claire Dubois, Retail Standards and Role Readiness Director:** No ready label without demonstrated service. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OVC-HR06-P04 — Aiko Sato, Retail Academy Lead:** Pathways that fit a shop floor. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OVC-HR06-P05 — Lukas Weber, Country Retail Operations Lead:** Advisers in place before peak. Synthetic character added for this case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Counting completions fills the roster fast. Observing service takes manager time on a busy floor. Including franchise staff raises access, privacy and cost questions.

**Discovery questions:** What must be observed before a service role is labelled ready? Are franchise staff inside the learning population, and on what terms? How do part-time and seasonal staff get paid learning time? What may a pathway recommendation claim? Who corrects a readiness label that was wrong?

**Today:** Store induction differs by country and franchise; Completion is the only readiness signal; Seasonal staff join with little system access; Floor managers coach without recording; Fulfilment skills are tracked in warehouse tools; Digital-advice roles have no agreed standard.

**Options:** retain and control existing local practice; impose a uniform curriculum; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OVC-HR06-CAP01 capability group:** role and skill framework; assigned learning; competence evidence; authorization handover; opportunity matching.

**OVC-HR06-VS01 value stream:** Need → assign → learn → assess → authorize (outside Learning) → apply → renew.

**Information objects:** role requirement and effective date; learning item and revision; completion; practical assessment; assessor scope; credential and expiry; skill and source; opportunity application. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Learning manages assignments and learning records; qualified people judge competence; the accountable HR owner and source systems decide authorization; Opportunity Marketplace recommends and people decide. This is a proposed design, not a configured tenant.

**OVC-HR06-ADR01 (proposed):** Require demonstrated service skill before the “ready” label, set an explicit franchise inclusion rule, and give short observed practice on shift, with SAP SuccessFactors Learning holding records and Opportunity Marketplace recommending only.

### D — Transformation (master 13–16)
**OVC-HR06-DC-REQ01:** every readiness status states what was completed, what was assessed, by whom and until when. **OVC-HR06-DC-REQ02:** missing, stale or disputed evidence shows as unknown to an accountable owner.

**OVC-HR06-DC-EXP01 — delivery experiment:** with synthetic data, run two pilots: store service to digital advice, and fulfilment to returns specialist. Replay the decision scenes, compare outcomes and collect learner feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the service owner, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Ready on Paper:** A store associate finishes the digital-advice pathway and appears as ready. No service observation exists and the live chat roster starts Saturday.
- **The Franchise Door:** A franchise store’s staff do the same work but cannot see the pathway, and the partner will not share staff data yet.
- **Peak-Season Shortcut:** Two hundred seasonal hires must work the floor next week and observation slots cover only sixty.

**OVC-HR06-DC-T01 test portfolio:** Ready on Paper; The Franchise Door; expired credential; stale feed; assessor outside scope; correction of a wrong completion. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented):

| Record | Situation | Learning status | Expected handling |
|---|---|---|---|
| OVC-HR06-R01 | Ready on Paper | Course complete | Not ready; name the missing evidence |
| OVC-HR06-R02 | The Franchise Door | In progress or unclear | Hold the claim and open a development step |
| OVC-HR06-R03 | Credential past its expiry date | Complete, expired | Show expired; route renewal to the owner |
| OVC-HR06-R04 | Feed older than its agreed limit | Unknown | Show unknown with last refresh time |
| OVC-HR06-R05 | Clean record, comparison case | Complete and assessed | Send to the authorization owner for decision |

**Design areas to test:** purpose, completion, demonstrated service, ready label, franchise rule; role, channel, skill, level, observation; person, store, ownership type, contract, season; item, brand, product range, language, market; requirement, market, role, interval; role, store, channel, items, start date; shared device, short lessons, paid time, language; session, store cluster, shift, seats, coach; behaviour, setting, criteria, observer, date; observer, role, calibration, relation; franchise ID, course, date, consent, batch; completion, channel, correction, approver; role, channel, evidence, status, refresh; qualification, market, expiry, checker; waiver, market, reason, end, approver; skill, source, observed flag, brand, date; gig, store or site, hours, skills, pay note; applicant, gap, practice plan, release; role, store, franchise boundary, action; purpose, consent, customer data, retention; product source, draft, reviewer, version; feed, owner, partner format, change, alert; person, brand, legacy badge, source; message, shift, behaviour sought, opt-out; time to observed skill, access gap, roster accuracy.

**Simulation:** act as Priya Raman; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OVC-HR06-DC-KPI01:** Evidence-backed readiness = people shown ready who have current assessed evidence / all people shown ready; pair with unknown rate and access to learning by shift or work setting. Baseline and target are not set.

**Trace:** OVC-HR06-CAP01 → OVC-HR06-VS01 → OVC-HR06-DC-REQ01/02 → OVC-HR06-ADR01 → OVC-HR06-DC-EXP01 → OVC-HR06-DC-T01 → OVC-HR06-DC-KPI01. **OVC-HR06-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/04-HR06-CD-consumer-discretionary/0-The-Origin-Story/sprint/consumer-discretionary-hr06-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR06 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/learning-mobility-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr06-learning-mobility.md) · [matching Notion HR06 page](https://app.notion.com/p/3d0ce6de6089810895e7f191ec3b1aab).
