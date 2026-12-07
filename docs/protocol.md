# D2L and Nexus Protocol

**Version:** 0.1  
**Status:** Working draft

## 1. Purpose

Darkness-to-Light (D2L) is a governed discovery process for making the status of evidence, claims, and unresolved questions visible. It structures the path from obscured or unprocessed material toward knowledge that is sufficiently justified for a stated purpose.

Nexus Relational Topology Protocol (NRTP) is the relational investigation method used to map a focal problem through its relevant system. It explores plausible structural origins, assumptions, dependencies, constraints, feedback, and downstream effects.

The protocols are complementary:

| Protocol | Primary question | Owns |
|---|---|---|
| D2L | What is the current evidence and justification state? | Evidence ledger, unknowns, confidence rationale, scoped transitions |
| Nexus / NRTP | What is related to this problem, and how? | Relational map, typed edges, candidate pathways, provenance trail |

D2L records what can currently be justified. Nexus helps determine what to investigate and how the system may be organized. Neither protocol alone establishes truth or grants authority to act.

## 2. D2L states

### Dark

Use for material that is unknown, unprocessed, unclear, unverified, inaccessible, or otherwise not yet suitable to support the intended claim.

Examples: an uncited assertion; an observation with unknown collection conditions; a missing dependency; an unexplored alternative.

Dark is not synonymous with false, dangerous, or classified.

### Grey

Use for a structured but provisional item: partially supported, disputed, extrapolated, model-generated, incomplete, or awaiting a required validation step.

Grey should carry the reason it is provisional and the evidence or review needed to change state.

### Light

Use when evidence justifies a specific claim for a specified purpose, scope, time, and review threshold. A Light item must retain its source trail, limitations, and validation basis.

Light does not mean absolute certainty, universal applicability, public disclosure permission, or authorization to execute. It can regress to Grey or Dark when evidence changes, expires, or is contradicted.

### State is separate from sensitivity

Track epistemic status separately from classification, privacy, consent, and access controls. Promotion to Light never declassifies or authorizes sharing of restricted material.

## 3. State transition record

Every transition should record:

- item or claim identifier;
- previous and proposed state;
- transition date and responsible actor;
- evidence references and validation method;
- scope, purpose, and applicable threshold;
- rationale, limitations, and unresolved counterevidence;
- required reviewer or authority;
- resulting endpoint and audit reference.

Do not promote an item solely because an AI or simulation produced it. A model output may be an investigative lead, not independent validation.

## 4. Nexus relational investigation

Begin with a focal entity, event, claim, workflow, or observed problem. Define the investigation boundary before expanding the map.

Trace backward to candidate origins and forward to possible downstream effects. Re-abstraction may expose a reusable pattern, but the original evidence and local exceptions must remain linked.

### Minimum relation fields

Each node and edge should identify its source or provenance. An edge should record at least:

- source node and target node;
- relation type;
- direction and time scope, where applicable;
- evidence references;
- confidence or status;
- competing interpretation or known limitation.

Suggested relation types include **observed association**, **dependency**, **mechanism hypothesis**, **causal claim**, **constraint**, **authority**, **boundary**, and **feedback**. Do not collapse these into a generic “related to” edge when the distinction matters.

Cycles may represent real feedback. Do not force all maps into a directed acyclic graph. When temporal order matters, use time-indexed nodes or another explicit representation.

### Nexus outputs

A trace may produce candidate origins, propagation paths, competing explanations, evidence requests, contradictions, hidden assumptions, unresolved frontiers, and a provenance trail. These are investigation results, not confirmed causes.

## 5. Separation of responsibilities

Keep these functions distinct in implementations and documentation:

1. **Discovery:** find, classify, and relate candidate material.
2. **Evidence-state evaluation:** record why an item is Dark, Grey, or Light for a stated scope.
3. **Sanitation and policy review:** handle redaction, de-identification, consent, access, safety, and policy checks.
4. **Governance decision:** determine whether an output may be shared, piloted, or acted on.
5. **Commit and memory integration:** persist only through a defined authority and audit process.

The Aetheris source material assigns sanitation and policy checks to AI Gauntlet and places final integration behind governance/Gate 8 controls. This repository preserves that separation. A D2L state label does not replace any of those controls.

## 6. Guardrails

- Preserve unknowns; do not fill gaps with confident-sounding prose.
- Distinguish unsupported, disputed, absent, unavailable, and not yet checked.
- Keep observations, interpretations, hypotheses, and decisions separately identifiable.
- Preserve counterevidence and competing explanations.
- Scope every Light assessment.
- Treat simulation results as candidate outputs until validated against suitable evidence.
- Apply human or domain review when consequences, uncertainty, or governing policy require it.
- Never allow a system to self-authorize a high-consequence knowledge commit.
- Maintain provenance when re-abstracting a local result into a general pattern.

## 7. Open design questions

- Should D2L name both the discovery workflow and the evidence-state model, or should the workflow receive a distinct name?
- What evidence threshold qualifies an item as Light for each domain and use?
- How should stale evidence and time-bounded claims be represented?
- Which relation ontology is the minimum interoperable core, and which types remain domain-specific?
- What review and commit roles are required for each consequence level?

Until resolved, implementations should state their local definitions and avoid implying that one universal threshold exists.
