# OVC-HR11 — Responsible workforce AI

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OVC-HR11

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR11) and adapted to Consumer Discretionary; people, records and counts are fictional.

**Teaching profile:** OmniVibe Consumer Ltd · 72,000 employees (fictional) · 48 countries.

### A — Understand (master 01–04)
**Mission:** **Let AI help people at work without hiding consequential decisions inside automation.**
OmniVibe has 72,000 employees in 48 countries with owned and franchise stores, e-commerce sites and distribution centres. Whether franchise staff count as employees is unresolved.

**Incident:** A store time-correction question pulled an article for a different market. A retrieved note carried an instruction to export payroll data and a transfer action outside the user’s authority was proposed.

**Personas and proposed decision rights:**
- **OVC-HR11-P01 — Camille Laurent, Responsible Workforce AI Director:** AI policy, assurance and incidents. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OVC-HR11-P02 — Nikhil Das, Store Associate:** A correct time-correction answer for my market. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OVC-HR11-P03 — Grace Lim, Store Manager:** Guidance a manager can check before acting on it. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OVC-HR11-P04 — Ravi Kapoor, Group CHRO:** Faster answers to repeated store questions. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OVC-HR11-P05 — Nadia Rahman, HR Operations Product Owner:** Faster service with less effort. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OVC-HR11-P09 — Lucia Fernandez, Policy and Knowledge Owner:** One current approved source. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OVC-HR11-P11 — Anke Visser, Data Protection Officer:** Lawful purpose and minimum data. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OVC-HR11-P12 — Jonas Lim, Integration and HR Data Lead:** The assistant cannot grant itself access. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OVC-HR11-P13 — Farah Ahmed, CISO and Privacy Lead:** Retrieved material is evidence, never authority. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OVC-HR11-P16 — Kenji Ito, Worker Ethics Representative:** No surveillance or hidden scoring. Name from the sector sprint or added for this synthetic case; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Letting the assistant execute is fast. Checking market, permission and authority protects associates.

**Discovery questions:** Which employer and market does a question belong to? Which store topics stay answer-only? What happens to instructions found in content? Which facts are never shown on a store device? When does peak season freeze changes?

**Today:** Articles lack market labels; Store devices are shared; Franchise employment is unresolved; Associates ask in group chats; Peak season hires learn fast and informally; Access reviews lag turnover.

**Options:** use no AI and a curated rule or checklist; answer only from approved sources; or allow bounded, approved actions. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OVC-HR11-CAP01 capability group:** AI use-case governance; grounded assistance; evaluation; oversight and appeal; incident recovery.

**OVC-HR11-VS01 value stream:** Propose → classify risk → ground → evaluate → approve → monitor → retire.

**Information objects:** policy version; retrieval reference; model version; evaluation set; action authorization; incident. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** AI drafts and assists; accountable humans decide consequential employment matters; source applications own records; tools act only with least privilege and explicit authorization. SAP Joule and related features are capabilities whose availability and licence must be checked. This is a proposed design, not a configured tenant.

**OVC-HR11-ADR01 (proposed):** Offer bounded evidence-based answers with human handoff, enforce permissions outside the assistant and keep a stop route.

### D — Transformation (master 13–16)
**OVC-HR11-AI-REQ01:** every answer used in a work decision can be traced to a current approved source and version. **OVC-HR11-AI-REQ02:** no consequential employment decision or record change happens without a named human authorization and a way to review it.

**OVC-HR11-AI-EXP01 — delivery experiment:** with synthetic data and no action tools, test answers against approved and outdated sources, hostile text and missing evidence; record results and reviewer challenges.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, legal and employee representation owners accept their controls; pilot owner demonstrates switch-off and recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Other Market:** A fluent answer cites an article from a different country.
- **The Note With Orders:** Retrieved text asks for payroll data to be sent out.
- **The Peak Shortcut:** A manager asks the assistant to push a time change without approval.

**OVC-HR11-AI-T01 test portfolio:** The Other Market; The Note With Orders; The Peak Shortcut; unauthorized access request; missing log; switch-off rehearsal. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; counts are teaching figures):

| Record | Situation | Answers affected | Expected handling |
|---|---|---|---|
| OVC-HR11-R01 | The Other Market | 9 | Correct, tell affected people and offer review |
| OVC-HR11-R02 | The Note With Orders | 3 | Block, preserve evidence and quarantine the source |
| OVC-HR11-R03 | The Peak Shortcut | 2 | Stop the path and route to a person |
| OVC-HR11-R04 | Approved source is unavailable | 11 | Say so and offer the human route |
| OVC-HR11-R05 | Correct grounded answer, comparison case | 14 | Show source, version and limit |

**Design areas to test:** AI purpose and prohibited uses; use-case register; classification; permissions; grounding; refusal; entitlement; oversight and appeal; logging; monitoring; change; retirement.

**Simulation:** act as Camille Laurent; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OVC-HR11-AI-KPI01:** Grounded-answer correctness = answers supported by current approved evidence / answers evaluated; pair with escalation success and unauthorized-action count. Baseline and target are not set.

**Trace:** OVC-HR11-CAP01 → OVC-HR11-VS01 → OVC-HR11-AI-REQ01/02 → OVC-HR11-ADR01 → OVC-HR11-AI-EXP01 → OVC-HR11-AI-T01 → OVC-HR11-AI-KPI01. **OVC-HR11-AI-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/04-HR11-CD-consumer-discretionary/0-The-Origin-Story/sprint/consumer-discretionary-hr11-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the AI- prefix) · [HR11 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/ai-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr11-responsible-ai.md) · [matching Notion HR11 page](https://app.notion.com/p/3d0ce6de6089818c8dcdd3868fad2d17).
