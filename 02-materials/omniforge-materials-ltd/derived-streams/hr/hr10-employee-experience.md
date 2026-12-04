# OMF-HR10 — Digital employee experience

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OMF-HR10

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR10) and adapted to Materials; people, records and amounts are fictional. **Enterprise sponsors:** OMF-P05, OMF-P16. **Master anchors:** OMF-M03, OMF-M11, OMF-M18, OMF-M19. **Lead:** Arjun Mehta.

**Teaching profile:** OmniForge Materials Ltd · 46,000 employees plus contractors (fictional) · 31 countries.

### A — Understand (master 01–04)
**Mission:** **Help every worker find the right service, know their request arrived and reach a person, without surveillance.**
OmniForge Materials runs quarries, cement plants and production sites with 46,000 employees plus contractors. Many people share kiosks, and contractor numbers and device access are not known.

**Incident:** After a quarry-to-cement assignment change, a worker could not find the right HR guidance or a private way to ask. The slow kiosk said "done" although no receipt appeared.

**Personas and proposed decision rights:**
- **OMF-HR10-P01 — Arjun Mehta, Group CHRO:** Help that includes shift workers and contractors without assuming personal devices. Same name as enterprise persona OMF-P05. Proposed domain design owner; sponsor approves funding.
- **OMF-HR10-P02 — Nikhil Sen, Shift Supervisor and Workforce Representative:** A request route workers will accept and can escalate from. Same name as enterprise persona OMF-P16. Domain counterpart; validate authority during discovery.
- **OMF-HR10-P03 — Ramesh Pillai, Quarry Mobile Plant Operator:** Help from a shared device during a short break. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OMF-HR10-P04 — Ingrid Larsen, Internal Communications Lead:** Messages that reach the right people without noise. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OMF-HR10-P05 — Luis Ortega, HR Service Delivery Owner:** Requests that arrive once, with enough context. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Calling the journey a success because the page loaded hides a lost request. Requiring a personal phone excludes people.

**Discovery questions:** Which transfer and help journeys go first? What proves a request was received? Which messages belong in operational channels, not the portal? What may stay on a shared kiosk? When must an assistant hand over to a person?

**Today:** Guidance sits on separate site pages with different dates; Kiosks are shared and slow; Device access for contractors is unknown; Forms report done without a receipt; Private questions are asked at open desks; Site notices and HR news arrive in the same places.

**Options:** keep local portals with clear ownership; move to one front door for everything; or use a common front door with a few justified journeys and local content. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OMF-HR10-CAP01 capability group:** journey orchestration; content and knowledge; notifications; identity and access; accessible services; assisted routes; employee listening.

**OMF-HR10-VS01 value stream:** Need → discover service → authenticate → act → track → resolve → feedback.

**Information objects:** service case; journey; language; accessibility need; notification priority; feedback. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and service applications own facts and transactions; SAP SuccessFactors Work Zone presents and orchestrates; Joule and Qualtrics are capabilities whose licensing must be checked; a portal card never overwrites a source record. This is a proposed design, not a configured tenant.

**OMF-HR10-ADR01 (proposed):** Offer an accessible request route with a named owner and a visible receipt state, without assuming personal devices.

### D — Transformation (master 13–16)
**OMF-HR10-DX-REQ01:** a request is shown as received only when the owning service confirms it with a reference. **OMF-HR10-DX-REQ02:** a failed or unknown outcome stays visible as such, can be retried without duplication and has a human route.

**OMF-HR10-DX-EXP01 — delivery experiment:** with synthetic data, run one journey for a small group, replay the scenes on real devices and signal, check receipts against the owning system and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, accessibility and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Journey scenes:**
- **The Frozen Kiosk:** A transfer question is submitted, the kiosk times out and the worker is about to submit again.
- **The Old Page:** Search returns a transfer policy from before the assignment rules changed.
- **The Private Question:** The worker asks about a concern on a kiosk while colleagues queue behind.

**OMF-HR10-DX-T01 test portfolio:** The Frozen Kiosk; The Old Page; lost response and retry; shared-device sign-out; keyboard-only task; out-of-region content. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; values are teaching figures):

| Record | Situation | Requests affected | Expected handling |
|---|---|---|---|
| OMF-HR10-R01 | The Frozen Kiosk | 10 | Retrieve the state before any resend |
| OMF-HR10-R02 | The Old Page | 4 | One current owned answer |
| OMF-HR10-R03 | The Private Question | 3 | Private route to a person |
| OMF-HR10-R04 | One service connection is down | 12 | Say unavailable and offer the fallback |
| OMF-HR10-R05 | Confirmed request, comparison case | 8 | Show reference, owner and state |

**Design areas to test:** purpose, human route, site limit, review; role, shift, kiosk, phone, language, contractor status; worker ID, account, kiosk sign-in, status; site, assignment, role, effective date; role page, site audience, contractor flag, owner; menu, task name, icon, language; card, source, as-of time, empty message; transfer step, owner, due date, site; policy, site applicability, version, review date; query, local term, result, zero result; type, priority, shift window, sender; alarm, radio, site system, pointer; request key, time, state, owner; topic, urgency, private slot, context; signal, kiosk speed, retry, timeout; task, screen reader, glove use, language; session, timeout, history, download; activity log, purpose, viewer, retention; payroll, time, learning, case connection; site space, moderator, end date; question, approved source, confirmation, handoff; survey, kiosk option, threshold, response; site page, owner, usage, redirect; release note, kiosk regression, rollback; journey, attempts, completed, assisted.

**Simulation:** act as Arjun Mehta; open with the first journey scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OMF-HR10-DX-KPI01:** Receipt coverage = submissions confirmed by the owning service / submissions sampled; pair with task success by worker group and open accessibility defects. Baseline and target are not set.

**Trace:** OMF-HR10-CAP01 → OMF-HR10-VS01 → OMF-HR10-DX-REQ01/02 → OMF-HR10-ADR01 → OMF-HR10-DX-EXP01 → OMF-HR10-DX-T01 → OMF-HR10-DX-KPI01. **OMF-HR10-DX-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/02-HR10-MAT-materials/0-The-Origin-Story/sprint/materials-digital-employee-experience-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DX- prefix) · [HR10 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/experience-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr10-employee-experience.md) · [matching Notion HR10 page](https://app.notion.com/p/4cffd94f29534b00ae1a839a1949c152).
