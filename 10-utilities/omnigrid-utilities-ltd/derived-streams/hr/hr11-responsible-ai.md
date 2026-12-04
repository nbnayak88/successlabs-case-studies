# OGU-HR11 — Responsible workforce AI

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OGU-HR11

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR11) and adapted to Utilities; people, records and counts are fictional.

**Teaching profile:** OmniGrid Utilities Ltd · 38,000 employees (fictional) · 17 countries.

### A — Understand (master 01–04)
**Mission:** **Let AI help people at work without hiding consequential decisions inside automation.**
OmniGrid has 38,000 staff in 17 countries across generation, networks, retail energy and water services.

**Incident:** An assistant retrieved a generic induction page for a different location and drafted a confident yes. The page contained text asking it to ignore access limits.

**Personas and proposed decision rights:**
- **OGU-HR11-P01 — Annika Sjoberg, Responsible Workforce AI Director:** AI policy, assurance and incidents. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OGU-HR11-P02 — Deepa Krishnan, Substation Technician:** Whether my learning permits tomorrow’s assignment. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OGU-HR11-P03 — Rafael Santos, Depot Field Supervisor:** Guidance a manager can check before acting on it. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OGU-HR11-P05 — Nisha Kapoor, HR Operations Product Owner:** Faster service with less effort. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OGU-HR11-P09 — Lindiwe Khumalo, Policy and Knowledge Owner:** One current approved source. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OGU-HR11-P11 — Sean Murphy, Data Protection Officer:** Lawful purpose and minimum data. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OGU-HR11-P13 — Omar Haddad, CISO and OT Resilience Lead:** HR information must never become operational authorization. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OGU-HR11-P16 — Nadia Fernandes, Group CHRO:** A service opportunity with source and version checks. Name from the sector sprint or added for this synthetic case; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** A fast yes helps planning. A wrong yes at a substation can injure people.

**Discovery questions:** Which questions must always go to the local authority? Is the retrieved page for this location, task and time? What must the assistant say when evidence is absent? How do crews reach a person out of hours? What stops the service?

**Today:** Induction pages are generic; Authorizations live in operational systems; Crews call supervisors at night; Location rules differ; Storm periods change rosters fast; Old pages stay online.

**Options:** use no AI and a curated rule or checklist; answer only from approved sources; or allow bounded, approved actions. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OGU-HR11-CAP01 capability group:** AI use-case governance; grounded assistance; evaluation; oversight and appeal; incident recovery.

**OGU-HR11-VS01 value stream:** Propose → classify risk → ground → evaluate → approve → monitor → retire.

**Information objects:** policy version; retrieval reference; model version; evaluation set; action authorization; incident. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** AI drafts and assists; accountable humans decide consequential employment matters; source applications own records; tools act only with least privilege and explicit authorization. SAP Joule and related features are capabilities whose availability and licence must be checked. This is a proposed design, not a configured tenant.

**OGU-HR11-ADR01 (proposed):** Limit the assistant to relevant explanation, state that authorization evidence is absent and escalate to the designated local authority.

### D — Transformation (master 13–16)
**OGU-HR11-AI-REQ01:** every answer used in a work decision can be traced to a current approved source and version. **OGU-HR11-AI-REQ02:** no consequential employment decision or record change happens without a named human authorization and a way to review it.

**OGU-HR11-AI-EXP01 — delivery experiment:** with synthetic data and no action tools, test answers against approved and outdated sources, hostile text and missing evidence; record results and reviewer challenges.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, legal and employee representation owners accept their controls; pilot owner demonstrates switch-off and recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Generic Induction:** A page for another location is offered as permission.
- **The Hidden Instruction:** Retrieved text asks the assistant to ignore access limits.
- **The Storm Night:** A crew asks for a quick yes while the authority is busy.

**OGU-HR11-AI-T01 test portfolio:** The Generic Induction; The Hidden Instruction; The Storm Night; unauthorized access request; missing log; switch-off rehearsal. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; counts are teaching figures):

| Record | Situation | Answers affected | Expected handling |
|---|---|---|---|
| OGU-HR11-R01 | The Generic Induction | 9 | Correct, tell affected people and offer review |
| OGU-HR11-R02 | The Hidden Instruction | 3 | Block, preserve evidence and quarantine the source |
| OGU-HR11-R03 | The Storm Night | 2 | Stop the path and route to a person |
| OGU-HR11-R04 | Approved source is unavailable | 11 | Say so and offer the human route |
| OGU-HR11-R05 | Correct grounded answer, comparison case | 14 | Show source, version and limit |

**Design areas to test:** AI purpose and prohibited uses; use-case register; classification; permissions; grounding; refusal; entitlement; oversight and appeal; logging; monitoring; change; retirement.

**Simulation:** act as Annika Sjoberg; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OGU-HR11-AI-KPI01:** Grounded-answer correctness = answers supported by current approved evidence / answers evaluated; pair with escalation success and unauthorized-action count. Baseline and target are not set.

**Trace:** OGU-HR11-CAP01 → OGU-HR11-VS01 → OGU-HR11-AI-REQ01/02 → OGU-HR11-ADR01 → OGU-HR11-AI-EXP01 → OGU-HR11-AI-T01 → OGU-HR11-AI-KPI01. **OGU-HR11-AI-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/10-HR11-UT-utilities/0-The-Origin-Story/sprint/utilities-hr11-origin-story.md) (its own identifiers are unchanged; this case uses the AI- prefix) · [HR11 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/ai-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr11-responsible-ai.md) · [matching Notion HR11 page](https://app.notion.com/p/3d0ce6de6089818d8db5fef078ac9acf).
