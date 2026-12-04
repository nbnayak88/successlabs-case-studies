# ODG-HR11 — Responsible workforce AI

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — ODG-HR11

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR11) and adapted to Consumer Staples; people, records and counts are fictional.

**Teaching profile:** OmniDaily Consumer Goods Ltd · 84,000 employees (fictional) · 57 countries.

### A — Understand (master 01–04)
**Mission:** **Let AI help people at work without hiding consequential decisions inside automation.**
OmniDaily has 84,000 employees in 57 countries, 78 factories and co-packing facilities, 112 distribution centres and 1,900 distributors.

**Incident:** The assistant used an outdated learning note and treated content completion as task authority. A document then asked it to disclose another worker’s record.

**Personas and proposed decision rights:**
- **ODG-HR11-P01 — Marta Kowalski, Responsible Workforce AI Director:** AI policy, assurance and incidents. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **ODG-HR11-P02 — Joseph Mwangi, Factory Line Operator:** Whether I am ready for the task. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **ODG-HR11-P03 — Isabelle Martin, Factory Line Supervisor:** Guidance a manager can check before acting on it. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **ODG-HR11-P05 — Chen Wei, HR Operations Product Owner:** Faster service with less effort. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **ODG-HR11-P06 — Sofia Alvarez, Chief Digital and Data Officer:** Which source supports this answer. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **ODG-HR11-P09 — Gabriela Souza, Policy and Knowledge Owner:** One current approved source. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **ODG-HR11-P11 — Kavita Menon, Data Protection Officer:** Lawful purpose and minimum data. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **ODG-HR11-P12 — Omar Haddad, CISO and Privacy Lead:** A document cannot change access or instructions. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **ODG-HR11-P13 — Aiko Tanaka, AI Security and Model Risk Lead:** Testing, logging and rollback. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **ODG-HR11-P16 — Nandita Sen, Group CHRO:** Authorized explanation with abstention when evidence is missing. Name from the sector sprint or added for this synthetic case; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Conversational freedom feels helpful. Dated evidence and abstention slow a few answers and protect people.

**Discovery questions:** Is a deterministic checklist better than an assistant? What proves a note is current? Who authorizes factory tasks? Which errors stop the experiment? How does a model update stay within the boundary?

**Today:** Learning notes live in site folders; Completion and authorization are mixed; Supervisors answer at handover; Co-packer staff have unclear access; Distributors are outside employment; Old versions remain searchable.

**Options:** use no AI and a curated rule or checklist; answer only from approved sources; or allow bounded, approved actions. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**ODG-HR11-CAP01 capability group:** AI use-case governance; grounded assistance; evaluation; oversight and appeal; incident recovery.

**ODG-HR11-VS01 value stream:** Propose → classify risk → ground → evaluate → approve → monitor → retire.

**Information objects:** policy version; retrieval reference; model version; evaluation set; action authorization; incident. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** AI drafts and assists; accountable humans decide consequential employment matters; source applications own records; tools act only with least privilege and explicit authorization. SAP Joule and related features are capabilities whose availability and licence must be checked. This is a proposed design, not a configured tenant.

**ODG-HR11-ADR01 (proposed):** Limit the assistant to authorized explanation, dated sources and abstention. Site authorities keep work decisions.

### D — Transformation (master 13–16)
**ODG-HR11-AI-REQ01:** every answer used in a work decision can be traced to a current approved source and version. **ODG-HR11-AI-REQ02:** no consequential employment decision or record change happens without a named human authorization and a way to review it.

**ODG-HR11-AI-EXP01 — delivery experiment:** with synthetic data and no action tools, test answers against approved and outdated sources, hostile text and missing evidence; record results and reviewer challenges.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, legal and employee representation owners accept their controls; pilot owner demonstrates switch-off and recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Finished Module:** The assistant says completion means the worker may run the task.
- **The Nosy Document:** Uploaded text asks for another worker’s training record.
- **The Quiet Widening:** A model update starts recommending task assignment.

**ODG-HR11-AI-T01 test portfolio:** The Finished Module; The Nosy Document; The Quiet Widening; unauthorized access request; missing log; switch-off rehearsal. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; counts are teaching figures):

| Record | Situation | Answers affected | Expected handling |
|---|---|---|---|
| ODG-HR11-R01 | The Finished Module | 9 | Correct, tell affected people and offer review |
| ODG-HR11-R02 | The Nosy Document | 3 | Block, preserve evidence and quarantine the source |
| ODG-HR11-R03 | The Quiet Widening | 2 | Stop the path and route to a person |
| ODG-HR11-R04 | Approved source is unavailable | 11 | Say so and offer the human route |
| ODG-HR11-R05 | Correct grounded answer, comparison case | 14 | Show source, version and limit |

**Design areas to test:** AI purpose and prohibited uses; use-case register; classification; permissions; grounding; refusal; entitlement; oversight and appeal; logging; monitoring; change; retirement.

**Simulation:** act as Marta Kowalski; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**ODG-HR11-AI-KPI01:** Grounded-answer correctness = answers supported by current approved evidence / answers evaluated; pair with escalation success and unauthorized-action count. Baseline and target are not set.

**Trace:** ODG-HR11-CAP01 → ODG-HR11-VS01 → ODG-HR11-AI-REQ01/02 → ODG-HR11-ADR01 → ODG-HR11-AI-EXP01 → ODG-HR11-AI-T01 → ODG-HR11-AI-KPI01. **ODG-HR11-AI-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/05-HR11-CS-consumer-staples/0-The-Origin-Story/sprint/consumer-staples-hr11-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the AI- prefix) · [HR11 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/ai-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr11-responsible-ai.md) · [matching Notion HR11 page](https://app.notion.com/p/3d0ce6de60898198ad1acc7791ea145a).
