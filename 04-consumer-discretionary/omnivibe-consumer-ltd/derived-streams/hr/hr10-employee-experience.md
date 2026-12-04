# OVC-HR10 — Digital employee experience

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OVC-HR10

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR10) and adapted to Consumer Discretionary; people, records and amounts are fictional. **Enterprise sponsors:** OVC-P04, OVC-P05, OVC-P08, OVC-P09, OVC-P10, OVC-P16. **Master anchors:** OVC-M03, OVC-M09, OVC-M10, OVC-M15, OVC-M18. **Lead:** Camille Laurent.

**Teaching profile:** OmniVibe Consumer Ltd · 72,000 employees (fictional) · 48 countries.

### A — Understand (master 01–04)
**Mission:** **Help every worker find the right service, know their request arrived and reach a person, without surveillance.**
OmniVibe has 72,000 employees in 48 countries, with owned and franchise stores, e-commerce sites, distribution centres and micro-fulfilment locations. Whether franchise staff count as employees is unresolved.

**Incident:** A store associate asked about a missing time record. The connection dropped after submit, the article shown belonged to another market and a confidential concern could have been seen on the shared device.

**Personas and proposed decision rights:**
- **OVC-HR10-P01 — Camille Laurent, Chief People Experience Officer:** One front door that respects brand, market and franchise boundaries. Name taken from the sprint or added for this synthetic case. Proposed domain design owner; sponsor approves funding.
- **OVC-HR10-P02 — Nikhil Das, Store Associate and Workforce Representative:** Quick, private help on a store device. Same name as enterprise persona OVC-P16. Domain counterpart; validate authority during discovery.
- **OVC-HR10-P03 — Nadia Rahman, Distribution Centre Picker:** Help from a handheld or kiosk on the floor. Same name as enterprise persona OVC-P05. Domain counterpart; validate authority during discovery.
- **OVC-HR10-P04 — Grace Lim, Internal Communications Lead:** Messages that reach the right people without noise. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OVC-HR10-P05 — Tom Becker, HR Service Delivery Owner:** Cases routed to the right employer and market. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** One page that exposes everything is quick to build. It shows the wrong guidance and too much data.

**Discovery questions:** Which store tasks go first? Do franchise staff use this front door, and on whose authority? How is guidance scoped by market and brand? What may a shared store device keep? What can an assistant answer during a shift?

**Today:** Each brand and market keeps its own pages; Franchise access is undecided; Store devices are shared across shifts; Submissions can end without a receipt; Campaigns and time-record news compete; Peak season adds temporary staff.

**Options:** keep local portals with clear ownership; move to one front door for everything; or use a common front door with a few justified journeys and local content. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OVC-HR10-CAP01 capability group:** journey orchestration; content and knowledge; notifications; identity and access; accessible services; assisted routes; employee listening.

**OVC-HR10-VS01 value stream:** Need → discover service → authenticate → act → track → resolve → feedback.

**Information objects:** service case; journey; language; accessibility need; notification priority; feedback. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and service applications own facts and transactions; SAP SuccessFactors Work Zone presents and orchestrates; Joule and Qualtrics are capabilities whose licensing must be checked; a portal card never overwrites a source record. This is a proposed design, not a configured tenant.

**OVC-HR10-ADR01 (proposed):** Build a role-aware front door with minimal data, market-scoped guidance and clear service ownership.

### D — Transformation (master 13–16)
**OVC-HR10-DX-REQ01:** a request is shown as received only when the owning service confirms it with a reference. **OVC-HR10-DX-REQ02:** a failed or unknown outcome stays visible as such, can be retried without duplication and has a human route.

**OVC-HR10-DX-EXP01 — delivery experiment:** with synthetic data, run one journey for a small group, replay the scenes on real devices and signal, check receipts against the owning system and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, accessibility and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Journey scenes:**
- **The Dropped Submit:** Connectivity drops after an associate presses submit on a missing time record.
- **The Wrong Market:** Search offers a stale article from another market during an urgent store problem.
- **The Shared Device:** A confidential concern is opened on a kiosk with another associate nearby.

**OVC-HR10-DX-T01 test portfolio:** The Dropped Submit; The Wrong Market; lost response and retry; shared-device sign-out; keyboard-only task; out-of-region content. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; values are teaching figures):

| Record | Situation | Requests affected | Expected handling |
|---|---|---|---|
| OVC-HR10-R01 | The Dropped Submit | 10 | Retrieve the state before any resend |
| OVC-HR10-R02 | The Wrong Market | 4 | One current owned answer |
| OVC-HR10-R03 | The Shared Device | 3 | Private route to a person |
| OVC-HR10-R04 | One service connection is down | 12 | Say unavailable and offer the fallback |
| OVC-HR10-R05 | Confirmed request, comparison case | 8 | Show reference, owner and state |

**Design areas to test:** purpose, brand scope, employer boundary, review; role, brand, market, device, language, contract; worker ID, employer, account, device; brand, market, store, role, end date; role page, brand audience, market rule; menu, store words, order, language; card, source, market, as-of time; onboarding step, store, owner, date; article, market, brand, version, expiry; query, brand term, market filter, zero result; type, priority, trading window, sender; store incident line, security channel, pointer; request key, state, receipt, owner; topic, employer, urgency, context; store signal, handheld, retry, queue; task, font size, language, assistive use; session length, auto-reset, cache, print; browsing data, purpose, viewer, retention; time, pay, schedule, learning connection; store community, moderator, closure; question, market source, confirmation; pulse, QR or kiosk route, threshold; brand portal, owner, usage, redirect; release note, device regression, freeze; task, attempts, completed, assisted.

**Simulation:** act as Camille Laurent; open with the first journey scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OVC-HR10-DX-KPI01:** Receipt coverage = submissions confirmed by the owning service / submissions sampled; pair with task success by worker group and open accessibility defects. Baseline and target are not set.

**Trace:** OVC-HR10-CAP01 → OVC-HR10-VS01 → OVC-HR10-DX-REQ01/02 → OVC-HR10-ADR01 → OVC-HR10-DX-EXP01 → OVC-HR10-DX-T01 → OVC-HR10-DX-KPI01. **OVC-HR10-DX-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/04-HR10-CD-consumer-discretionary/0-The-Origin-Story/sprint/consumer-discretionary-hr10-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DX- prefix) · [HR10 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/experience-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr10-employee-experience.md) · [matching Notion HR10 page](https://app.notion.com/p/3d0ce6de608981aca694f95833f0870f).
