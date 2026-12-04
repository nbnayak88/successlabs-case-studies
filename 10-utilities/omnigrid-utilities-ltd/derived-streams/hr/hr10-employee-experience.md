# OGU-HR10 — Digital employee experience

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OGU-HR10

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR10) and adapted to Utilities; people, records and amounts are fictional. **Enterprise sponsors:** OGU-P04, OGU-P07, OGU-P08. **Master anchors:** OGU-M03, OGU-M09, OGU-M11, OGU-M18. **Lead:** Nadia Fernandes.

**Teaching profile:** OmniGrid Utilities Ltd · 38,000 employees (fictional) · 17 countries.

### A — Understand (master 01–04)
**Mission:** **Help every worker find the right service, know their request arrived and reach a person, without surveillance.**
OmniGrid has 38,000 staff in 17 countries across generation, networks, retail energy and water services.

**Incident:** A field worker used a shared depot kiosk to ask about a missing call-out payment. The connection dropped, no service receipt existed and the next user could have seen sensitive pay information.

**Personas and proposed decision rights:**
- **OGU-HR10-P01 — Nadia Fernandes, Group CHRO:** A simple service journey that includes field crews. Same name as enterprise persona OGU-P07. Proposed domain design owner; sponsor approves funding.
- **OGU-HR10-P02 — Deepa Krishnan, Depot Field Technician:** A call-out pay question that is not lost. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OGU-HR10-P03 — Rafael Santos, Water Network Rural Operator:** Help where coverage is poor. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OGU-HR10-P04 — Annika Sjoberg, Internal Communications Lead:** Messages that reach the right people without noise. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OGU-HR10-P05 — Nisha Kapoor, HR and Pay Service Owner:** Accepted requests with the facts to resolve them. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Repeated submissions and success on button click look simple. Separating draft, accepted and resolved is slower and honest.

**Discovery questions:** Which depot journeys go first? What makes a request accepted? What must never travel through the HR portal during a storm? What may a depot kiosk keep? What may an assistant answer about pay?

**Today:** Depot noticeboards, intranet and radio overlap; Kiosks are shared; Call-out questions go by phone; Receipts are missing after drops; Old location notices stay visible; Storm response changes who is available.

**Options:** keep local portals with clear ownership; move to one front door for everything; or use a common front door with a few justified journeys and local content. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OGU-HR10-CAP01 capability group:** journey orchestration; content and knowledge; notifications; identity and access; accessible services; assisted routes; employee listening.

**OGU-HR10-VS01 value stream:** Need → discover service → authenticate → act → track → resolve → feedback.

**Information objects:** service case; journey; language; accessibility need; notification priority; feedback. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and service applications own facts and transactions; SAP SuccessFactors Work Zone presents and orchestrates; Joule and Qualtrics are capabilities whose licensing must be checked; a portal card never overwrites a source record. This is a proposed design, not a configured tenant.

**OGU-HR10-ADR01 (proposed):** Keep draft, accepted request and confirmed resolution apart, close sessions and keep operational messages in designated channels.

### D — Transformation (master 13–16)
**OGU-HR10-DX-REQ01:** a request is shown as received only when the owning service confirms it with a reference. **OGU-HR10-DX-REQ02:** a failed or unknown outcome stays visible as such, can be retried without duplication and has a human route.

**OGU-HR10-DX-EXP01 — delivery experiment:** with synthetic data, run one journey for a small group, replay the scenes on real devices and signal, check receipts against the owning system and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, accessibility and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Journey scenes:**
- **The Missing Receipt:** The connection drops after a call-out payment question and the worker considers submitting again.
- **The Stale Notice:** An old location announcement is still shown on the day of a storm response.
- **The Next User:** The next person at the kiosk can see a colleague’s sensitive pay question.

**OGU-HR10-DX-T01 test portfolio:** The Missing Receipt; The Stale Notice; lost response and retry; shared-device sign-out; keyboard-only task; out-of-region content. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; values are teaching figures):

| Record | Situation | Requests affected | Expected handling |
|---|---|---|---|
| OGU-HR10-R01 | The Missing Receipt | 10 | Retrieve the state before any resend |
| OGU-HR10-R02 | The Stale Notice | 4 | One current owned answer |
| OGU-HR10-R03 | The Next User | 3 | Private route to a person |
| OGU-HR10-R04 | One service connection is down | 12 | Say unavailable and offer the fallback |
| OGU-HR10-R05 | Confirmed request, comparison case | 8 | Show reference, owner and state |

**Design areas to test:** purpose, operational boundary, human route, review; role, depot, standby, device, coverage; worker ID, account, kiosk method, status; depot, region, role, emergency assignment; role page, depot audience, rule; menu, depot words, order; card, source, as-of time, error; step, owner, authorisation date; notice, location, valid until, owner; query, asset term, result type; type, priority, storm mode, sender; control room, radio, outage system, pointer; draft, accepted key, resolved, owner; topic, urgency, history, person; coverage, retry, queue, expiry; task, glare, cold-weather use, language; timeout, sign-out, history, screen; logs, purpose, viewer, retention, OT separation; pay, time, learning, case connection; depot space, moderator, infrastructure rule; question, source, no-action rule, handoff; pulse, kiosk or mobile, threshold, action; noticeboard, intranet, owner, redirect; release note, kiosk regression, season freeze; task, attempts, accepted, resolved, assisted.

**Simulation:** act as Nadia Fernandes; open with the first journey scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OGU-HR10-DX-KPI01:** Receipt coverage = submissions confirmed by the owning service / submissions sampled; pair with task success by worker group and open accessibility defects. Baseline and target are not set.

**Trace:** OGU-HR10-CAP01 → OGU-HR10-VS01 → OGU-HR10-DX-REQ01/02 → OGU-HR10-ADR01 → OGU-HR10-DX-EXP01 → OGU-HR10-DX-T01 → OGU-HR10-DX-KPI01. **OGU-HR10-DX-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/10-HR10-UT-utilities/0-The-Origin-Story/sprint/utilities-hr10-origin-story.md) (its own identifiers are unchanged; this case uses the DX- prefix) · [HR10 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/experience-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr10-employee-experience.md) · [matching Notion HR10 page](https://app.notion.com/p/3d0ce6de608981ae9a34e3e5dcae88d6).
