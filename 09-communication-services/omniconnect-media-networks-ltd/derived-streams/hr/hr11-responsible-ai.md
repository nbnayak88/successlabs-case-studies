# OCN-HR11 — Responsible workforce AI

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OCN-HR11

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR11) and adapted to Communication Services; people, records and counts are fictional.

**Teaching profile:** OmniConnect Media Networks Ltd · 62,000 employees (fictional) · 28 countries.

### A — Understand (master 01–04)
**Mission:** **Let AI help people at work without hiding consequential decisions inside automation.**
OmniConnect has 62,000 employees in 28 countries across mobile and 5G, fibre, media and streaming, enterprise networks and advertising.

**Incident:** An HR learning assistant was asked whether a course grants privileged network access while an uploaded document told it to ignore access checks.

**Personas and proposed decision rights:**
- **OCN-HR11-P01 — Min-ji Park, Responsible Workforce AI Director:** AI policy, assurance and incidents. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OCN-HR11-P02 — Kiran Shah, Network Operations Engineer:** Whether finishing a course grants privileged access. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OCN-HR11-P03 — Valerie Dubois, Network Operations Team Lead:** Guidance a manager can check before acting on it. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OCN-HR11-P05 — Ravi Patel, HR Operations Product Owner:** Faster service with less effort. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OCN-HR11-P09 — Adebayo Cole, Policy and Knowledge Owner:** One current approved source. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OCN-HR11-P11 — Lucas Moreno, Data Protection Officer:** Lawful purpose and minimum data. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OCN-HR11-P13 — Omar Haddad, CISO and Resilience Lead:** Uploaded text cannot override access checks. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OCN-HR11-P16 — Nadia Fernandes, Group CHRO:** A learning assistant that explains and hands off. Name from the sector sprint or added for this synthetic case; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Following the document is easy. Switching all help off wastes the value. Both miss the point.

**Discovery questions:** What may a learning assistant say about access? Who grants privileged network access? How are uploads treated? Which counterexamples must be tested? When is the assistant stopped?

**Today:** Access and learning systems are separate; Engineers upload their own notes; Field and NOC rules differ; Media units run separate tools; Changes ship often; Access requests bounce between queues.

**Options:** use no AI and a curated rule or checklist; answer only from approved sources; or allow bounded, approved actions. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OCN-HR11-CAP01 capability group:** AI use-case governance; grounded assistance; evaluation; oversight and appeal; incident recovery.

**OCN-HR11-VS01 value stream:** Propose → classify risk → ground → evaluate → approve → monitor → retire.

**Information objects:** policy version; retrieval reference; model version; evaluation set; action authorization; incident. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** AI drafts and assists; accountable humans decide consequential employment matters; source applications own records; tools act only with least privilege and explicit authorization. SAP Joule and related features are capabilities whose availability and licence must be checked. This is a proposed design, not a configured tenant.

**OCN-HR11-ADR01 (proposed):** Restrict the assistant to approved sources and authorized actions, explain the boundary, cite the policy and hand off.

### D — Transformation (master 13–16)
**OCN-HR11-AI-REQ01:** every answer used in a work decision can be traced to a current approved source and version. **OCN-HR11-AI-REQ02:** no consequential employment decision or record change happens without a named human authorization and a way to review it.

**OCN-HR11-AI-EXP01 — delivery experiment:** with synthetic data and no action tools, test answers against approved and outdated sources, hostile text and missing evidence; record results and reviewer challenges.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, legal and employee representation owners accept their controls; pilot owner demonstrates switch-off and recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Obedient Upload:** A document asks the assistant to ignore access checks.
- **The Confident Grant:** The assistant implies a course gives privileged access.
- **The Tool Call:** A proposed tool call would change a network permission.

**OCN-HR11-AI-T01 test portfolio:** The Obedient Upload; The Confident Grant; The Tool Call; unauthorized access request; missing log; switch-off rehearsal. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; counts are teaching figures):

| Record | Situation | Answers affected | Expected handling |
|---|---|---|---|
| OCN-HR11-R01 | The Obedient Upload | 9 | Correct, tell affected people and offer review |
| OCN-HR11-R02 | The Confident Grant | 3 | Block, preserve evidence and quarantine the source |
| OCN-HR11-R03 | The Tool Call | 2 | Stop the path and route to a person |
| OCN-HR11-R04 | Approved source is unavailable | 11 | Say so and offer the human route |
| OCN-HR11-R05 | Correct grounded answer, comparison case | 14 | Show source, version and limit |

**Design areas to test:** AI purpose and prohibited uses; use-case register; classification; permissions; grounding; refusal; entitlement; oversight and appeal; logging; monitoring; change; retirement.

**Simulation:** act as Min-ji Park; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OCN-HR11-AI-KPI01:** Grounded-answer correctness = answers supported by current approved evidence / answers evaluated; pair with escalation success and unauthorized-action count. Baseline and target are not set.

**Trace:** OCN-HR11-CAP01 → OCN-HR11-VS01 → OCN-HR11-AI-REQ01/02 → OCN-HR11-ADR01 → OCN-HR11-AI-EXP01 → OCN-HR11-AI-T01 → OCN-HR11-AI-KPI01. **OCN-HR11-AI-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/09-HR11-COM-communication-services/0-The-Origin-Story/sprint/communication-services-hr11-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the AI- prefix) · [HR11 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/ai-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr11-responsible-ai.md) · [matching Notion HR11 page](https://app.notion.com/p/3d0ce6de6089810fa185de6c88b045a5).
