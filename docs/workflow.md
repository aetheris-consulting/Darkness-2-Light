# D2L–Nexus Workflow

This workflow structures discovery and review. It does not make an AI output authoritative or grant permission to access, disclose, or act on information.

## Sequence

1. **Orient** — declare actor, role, task, purpose, scope, authority, consequence level, and forbidden actions.
2. **Ground** — identify the evidence boundary, sources inspected, unavailable sources, time range, and collection limitations.
3. **Classify** — identify the problem type, risk, uncertainty, and appropriate mode: exploration, analysis, simulation, validation, or review.
4. **Register** — create a discovery record. Separate claims, observations, interpretations, unknowns, and verified absences.
5. **Assign D2L states** — give each relevant evidence item or claim a provisional state and rationale. Keep access restrictions separate.
6. **Map with Nexus** — create a bounded relational trace. Mark relation types, evidence, assumptions, counterexamples, candidate origins, and downstream paths.
7. **Form investigation tracks** — branch only when a material assumption, method, or explanation differs. State what each track tests and what result could discriminate it.
8. **Validate** — compare candidate claims to suitable evidence. Record source quality, measurement limits, replication, causal strength, and unresolved contradictions.
9. **Review and govern** — route for human/domain, safety, privacy, policy, or legal review as required. Sanitize or redact through the designated control.
10. **Reconcile and close** — choose an explicit endpoint, preserve unresolved items, produce an audit summary, and state whether any separately authorized integration is recommended.

## Stop, return, and branch conditions

| Condition | Response |
|---|---|
| Scope, authority, or evidence boundary is missing | Pause and clarify; do not infer permission |
| A relation is asserted without evidence | Mark it as a hypothesis or remove it from the supported map |
| Key evidence conflicts or is incomplete | Keep the claim Grey and register the conflict |
| A proposed track violates a hard constraint | Reject or redesign the track; do not treat the constraint as a preference |
| Simulation is presented as real-world validation | Block promotion and identify the simulation-to-reality gap |
| High-consequence claim requires review | Return a human-review packet; do not self-approve |
| Sensitive content is involved | Preserve access controls and route through the applicable sanitation/policy process |
| No valid conclusion is available | Preserve the unknown and name the evidence needed next |

## Valid endpoints

A run should explicitly end in one of these states, with local extensions documented:

- `candidate_for_review`
- `preserved_unknown`
- `needs_more_evidence`
- `human_review_required`
- `revised_method`
- `rejected_claim_or_track`
- `quarantined`
- `scoped_light_candidate`
- `no_commit_recommended`

An endpoint is a report about the run. It is not itself authorization to publish, share, execute, or commit into a knowledge base.

## Minimum closeout

Record:

- question, scope, purpose, and evidence boundary;
- D2L state changes with rationale;
- Nexus map/trace identifier and provenance;
- competing explanations and preserved unknowns;
- validation performed and not performed;
- gates passed, failed, or not applicable;
- review decisions still required;
- final endpoint and recommended next evidence;
- operator and timestamp.
