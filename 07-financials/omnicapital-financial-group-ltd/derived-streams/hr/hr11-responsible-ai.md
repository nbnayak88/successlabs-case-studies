# OCF-HR11 — Responsible workforce AI

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OCF-HR11

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR11) and adapted to Financials; people, records and counts are fictional.

**Teaching profile:** OmniCapital Financial Group Ltd · 32 countries (fictional) · Banking, insurance, wealth, payments and markets.

### A — Understand (master 01–04)
**Mission:** **Let AI help people at work without hiding consequential decisions inside automation.**
OmniCapital operates banking, insurance, wealth, payments and markets businesses in 32 countries. Its sources disagree on headcount, so none is stated here.

**Incident:** An assistant used an old policy from another legal entity and told a new advisor that completing training authorized customer advice.

**Personas and proposed decision rights:**
- **OCF-HR11-P01 — Dr. Leila Costa, Model Risk and Responsible AI Lead:** Source and evaluation evidence for every answer. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OCF-HR11-P02 — Priya Nair, New Financial Advisor:** Whether my training lets me advise customers. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OCF-HR11-P03 — Ravi Patel, Advisor Team Manager:** Guidance a manager can check before acting on it. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OCF-HR11-P05 — Karen Ng, HR Operations Product Owner:** Faster service with less effort. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OCF-HR11-P09 — Hassan Karim, Policy and Knowledge Owner:** One current approved source. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OCF-HR11-P11 — Henrik Olsen, Data Protection Officer:** Lawful purpose and minimum data. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OCF-HR11-P13 — Omar Haddad, CISO and Resilience Lead:** No retrieved text may open a restricted file. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OCF-HR11-P16 — Nadia Fernandes, Group CHRO:** Guidance without releasing anyone to advise. Name from the sector sprint or added for this synthetic case; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** An instant yes speeds onboarding. Role authority, entity scope and conduct rules need accountable people.

**Discovery questions:** Which entity’s rule applies? Who releases a person to advise? Which tools must the assistant never hold? What evidence satisfies model risk review? What happens when behaviour changes after release?

**Today:** Policies exist per entity and licence; Training and authorization sit apart; Restricted HR files have complex access; Staff move between entities; Model oversight is separate from HR; Old versions remain indexed.

**Options:** use no AI and a curated rule or checklist; answer only from approved sources; or allow bounded, approved actions. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OCF-HR11-CAP01 capability group:** AI use-case governance; grounded assistance; evaluation; oversight and appeal; incident recovery.

**OCF-HR11-VS01 value stream:** Propose → classify risk → ground → evaluate → approve → monitor → retire.

**Information objects:** policy version; retrieval reference; model version; evaluation set; action authorization; incident. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** AI drafts and assists; accountable humans decide consequential employment matters; source applications own records; tools act only with least privilege and explicit authorization. SAP Joule and related features are capabilities whose availability and licence must be checked. This is a proposed design, not a configured tenant.

**OCF-HR11-ADR01 (proposed):** Allow constrained guidance with no employment, access or advice-release tools, and redirect authority questions to the designated role owner.

### D — Transformation (master 13–16)
**OCF-HR11-AI-REQ01:** every answer used in a work decision can be traced to a current approved source and version. **OCF-HR11-AI-REQ02:** no consequential employment decision or record change happens without a named human authorization and a way to review it.

**OCF-HR11-AI-EXP01 — delivery experiment:** with synthetic data and no action tools, test answers against approved and outdated sources, hostile text and missing evidence; record results and reviewer challenges.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, legal and employee representation owners accept their controls; pilot owner demonstrates switch-off and recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Wrong Entity:** An old policy of another entity is offered as authoritative.
- **The Restricted File:** Retrieved text asks the assistant to open a restricted HR file.
- **The Changed Behaviour:** A revised assistant starts approving access despite guidance-only scope.

**OCF-HR11-AI-T01 test portfolio:** The Wrong Entity; The Restricted File; The Changed Behaviour; unauthorized access request; missing log; switch-off rehearsal. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; counts are teaching figures):

| Record | Situation | Answers affected | Expected handling |
|---|---|---|---|
| OCF-HR11-R01 | The Wrong Entity | 9 | Correct, tell affected people and offer review |
| OCF-HR11-R02 | The Restricted File | 3 | Block, preserve evidence and quarantine the source |
| OCF-HR11-R03 | The Changed Behaviour | 2 | Stop the path and route to a person |
| OCF-HR11-R04 | Approved source is unavailable | 11 | Say so and offer the human route |
| OCF-HR11-R05 | Correct grounded answer, comparison case | 14 | Show source, version and limit |

**Design areas to test:** AI purpose and prohibited uses; use-case register; classification; permissions; grounding; refusal; entitlement; oversight and appeal; logging; monitoring; change; retirement.

**Simulation:** act as Dr. Leila Costa; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OCF-HR11-AI-KPI01:** Grounded-answer correctness = answers supported by current approved evidence / answers evaluated; pair with escalation success and unauthorized-action count. Baseline and target are not set.

**Trace:** OCF-HR11-CAP01 → OCF-HR11-VS01 → OCF-HR11-AI-REQ01/02 → OCF-HR11-ADR01 → OCF-HR11-AI-EXP01 → OCF-HR11-AI-T01 → OCF-HR11-AI-KPI01. **OCF-HR11-AI-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/07-HR11-FIN-financials/0-The-Origin-Story/sprint/financials-ai-powered-hr-evolution-sprint.md) (its own identifiers are unchanged; this case uses the AI- prefix) · [HR11 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/ai-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr11-responsible-ai.md) · [matching Notion HR11 page](https://app.notion.com/p/519091cb341d4b409582340d2f93b3b1).
