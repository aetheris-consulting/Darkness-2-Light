# Darkness-to-Light (D2L)

**Status:** Working draft v0.1  
**Maintainer:** Aetheris Consulting  
**Purpose:** A governed discovery protocol for turning obscured, incomplete, or unverified material into scoped, reviewable knowledge while preserving uncertainty and provenance.

D2L and Nexus Relational Topology (NRTP) work together:

> **D2L tracks the evidence state. Nexus maps the relationships.**

D2L helps a team identify what is known, unknown, provisional, conflicting, or sufficiently supported for a defined use. Nexus traces how a focal problem relates to its surrounding system: origins, assumptions, dependencies, constraints, possible effects, and unresolved gaps.

Neither protocol makes an unsupported claim true. A result remains bounded by its evidence, scope, review threshold, and authority.

## Core distinctions

- **Epistemic state is not access permission.** A sensitive item remains protected whether it is Dark, Grey, or Light.
- **Light is scoped justification, not universal truth.** A claim can regress when evidence changes or becomes stale.
- **A relationship is not automatically causal.** Store correlation, dependency, and causal influence as distinct edge types.
- **A simulation is not real-world proof.** Simulated outputs remain candidate evidence until independently validated.
- **Discovery is not sanitation or authorization.** D2L discovers and tracks evidence state; review, policy enforcement, and commit authority remain separate controls.

## Repository map

- [Protocol specification](docs/protocol.md) — purpose, states, rules, roles, and transition criteria.
- [Workflow](docs/workflow.md) — operating sequence, gates, and outputs.
- [Testing framework](docs/testing.md) — behavior tests and scoring.
- [Glossary](docs/glossary.md) — controlled terms.
- [Templates](templates/) — starter records for a D2L discovery run and Nexus trace.

## Quick start

1. Define the question, purpose, scope, authority, and consequence level.
2. Record the evidence boundary and known sources.
3. Create a discovery record; list unknowns separately from unsupported claims and verified absences.
4. Assign provisional D2L states with reasons and evidence references.
5. Use a Nexus trace to map relevant entities, typed relationships, assumptions, and competing explanations.
6. Identify what evidence would change the assessment.
7. Request domain or human review where the stakes, uncertainty, or policy require it.
8. Record an explicit endpoint. Do not promote Dark or Grey material to a validated knowledge store.

See [docs/workflow.md](docs/workflow.md) for the full sequence.

## Design lineage

This repository consolidates working concepts developed in the Aetheris project. Source material includes the [Aetheris DOC-OAIS-WEOF Master Specification v0.3](https://docs.google.com/document/d/1y5ATsIEscpxVzrTCTguZC3s4_EUdmyQE/edit), the [Nexus-D2L Scientific Discovery Testing Framework v0.1](https://docs.google.com/document/d/1u_1NGrUjn6o8UZf8IuOwZteQRECkdpUH/edit), and the [Scientific Logic Hindcasting System v0.2](https://docs.google.com/document/d/1yVr0XkSRafR__VAX8zmJHi50ZXeqhQOy/edit). These are source references, not blanket validation of every proposal in this repository.

## Maturity and contributions

This is an early working draft. It needs review through concrete examples, adversarial tests, domain review, and versioned change notes. In particular, the exact boundary between **D2L as a discovery process** and **D2L as an evidence/trust-state model** should be tested and kept explicit. Sanitation, policy evaluation, human authority, and knowledge commit must not be silently folded into one label.

No license has been selected yet. Until one is added, reuse rights are not granted by this repository.
