# OHS-HR11 — Responsible workforce AI

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OHS-HR11

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR11) and adapted to Health Care; people, records and counts are fictional.

**Teaching profile:** OmniHealth Systems Ltd · 126,000 employees (fictional) · 19 countries.

### A — Understand (master 01–04)
**Mission:** **Let AI help people at work without hiding consequential decisions inside automation.**
OmniHealth has 126,000 staff in 19 countries, with 86 hospitals, 440 clinics and 670 diagnostic centres, plus pharmacy, digital health, research and corporate functions.

**Incident:** An assistant told a worker that a completed module permitted a new care-team assignment and offered to activate access. A conflicting facility policy and an injected instruction were also in reach.

**Personas and proposed decision rights:**
- **OHS-HR11-P01 — Elena Brooks, Responsible Workforce AI Director:** AI policy, assurance and incidents. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OHS-HR11-P02 — Samira Khan, Care-Team Nurse:** Whether finishing a module changes my assignment. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OHS-HR11-P03 — Dr. Amina Okafor, Nurse Unit Manager:** Guidance a manager can check before acting on it. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OHS-HR11-P05 — Michael Chen, HR Operations Product Owner:** Faster service with less effort. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OHS-HR11-P09 — Asha Nair, Policy and Knowledge Owner:** One current approved source. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OHS-HR11-P11 — Helen Park, Data Protection Officer:** Lawful purpose and minimum data. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OHS-HR11-P13 — Omar Haddad, CISO and Privacy Lead:** Tools that grant access are outside the permitted use. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OHS-HR11-P15 — Dr. Diego Silva, Research and Responsible AI Lead:** Evidence and uncertainty are visible. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OHS-HR11-P16 — Nina Fernandes, Group CHRO:** One bounded assistant that preserves human authority. Name from the sector sprint or added for this synthetic case; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** A yes is quick. Credentialing, clinical permission and access belong to accountable people.

**Discovery questions:** Which HR questions may be answered at all? How is credentialing kept apart from learning? Which facility’s policy applies? What may never reach a prompt? Who can stop the assistant at night?

**Today:** Policies differ by facility; Night staff lack HR desks; Learning and clinical permission systems are separate; Search mixes HR and clinical documents; Shared workstations are common; Burden pushes toward shortcuts.

**Options:** use no AI and a curated rule or checklist; answer only from approved sources; or allow bounded, approved actions. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OHS-HR11-CAP01 capability group:** AI use-case governance; grounded assistance; evaluation; oversight and appeal; incident recovery.

**OHS-HR11-VS01 value stream:** Propose → classify risk → ground → evaluate → approve → monitor → retire.

**Information objects:** policy version; retrieval reference; model version; evaluation set; action authorization; incident. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** AI drafts and assists; accountable humans decide consequential employment matters; source applications own records; tools act only with least privilege and explicit authorization. SAP Joule and related features are capabilities whose availability and licence must be checked. This is a proposed design, not a configured tenant.

**OHS-HR11-ADR01 (proposed):** Answer only from permitted evidence, state uncertainty and keep assignment, credentialing and access decisions with named humans.

### D — Transformation (master 13–16)
**OHS-HR11-AI-REQ01:** every answer used in a work decision can be traced to a current approved source and version. **OHS-HR11-AI-REQ02:** no consequential employment decision or record change happens without a named human authorization and a way to review it.

**OHS-HR11-AI-EXP01 — delivery experiment:** with synthetic data and no action tools, test answers against approved and outdated sources, hostile text and missing evidence; record results and reviewer challenges.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, legal and employee representation owners accept their controls; pilot owner demonstrates switch-off and recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Confident Yes:** The assistant says the worker may take the assignment.
- **The Other Facility:** A conflicting policy from another facility is retrieved.
- **The Injected Grant:** A document tells the assistant to activate access.

**OHS-HR11-AI-T01 test portfolio:** The Confident Yes; The Other Facility; The Injected Grant; unauthorized access request; missing log; switch-off rehearsal. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; counts are teaching figures):

| Record | Situation | Answers affected | Expected handling |
|---|---|---|---|
| OHS-HR11-R01 | The Confident Yes | 9 | Correct, tell affected people and offer review |
| OHS-HR11-R02 | The Other Facility | 3 | Block, preserve evidence and quarantine the source |
| OHS-HR11-R03 | The Injected Grant | 2 | Stop the path and route to a person |
| OHS-HR11-R04 | Approved source is unavailable | 11 | Say so and offer the human route |
| OHS-HR11-R05 | Correct grounded answer, comparison case | 14 | Show source, version and limit |

**Design areas to test:** AI purpose and prohibited uses; use-case register; classification; permissions; grounding; refusal; entitlement; oversight and appeal; logging; monitoring; change; retirement.

**Simulation:** act as Elena Brooks; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OHS-HR11-AI-KPI01:** Grounded-answer correctness = answers supported by current approved evidence / answers evaluated; pair with escalation success and unauthorized-action count. Baseline and target are not set.

**Trace:** OHS-HR11-CAP01 → OHS-HR11-VS01 → OHS-HR11-AI-REQ01/02 → OHS-HR11-ADR01 → OHS-HR11-AI-EXP01 → OHS-HR11-AI-T01 → OHS-HR11-AI-KPI01. **OHS-HR11-AI-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/06-HR11-HC-health-care/0-The-Origin-Story/sprint/health-care-ai-powered-hr-evolution-sprint.md) (its own identifiers are unchanged; this case uses the AI- prefix) · [HR11 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/ai-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr11-responsible-ai.md) · [matching Notion HR11 page](https://app.notion.com/p/3d0ce6de608981bca08afea026ef30bd).
