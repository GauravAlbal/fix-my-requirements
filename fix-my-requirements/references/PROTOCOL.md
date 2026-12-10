# Fix My Requirements — Bounded Protocol & Schemas

## Contents
- [Phase 0–1: Ask, boundary, and job records](#phase-01-ask-boundary-and-job-records)
- [Phase 2–3: Register and interrogation schemas](#phase-23-register-and-interrogation-schemas)
- [Phase 4–5: Disposition and boundedness records](#phase-45-disposition-and-boundedness-records)
- [Phase 6–7: Coupling clusters and survivor assembly](#phase-67-coupling-clusters-and-survivor-assembly)

## Phase 0–1: Ask, boundary, and job records

Before reading for conclusions, bind the ask and examined boundary:

```yaml
operator:
  ask: <verbatim or minimally reconstructed without broadening>
  source_scope: <named artifact, revision, or supplied excerpt>
  status: OPEN
analysis:
  evidence_examined: []
  evidence_not_examined: []
  boundary_limits: []
job:
  statement: <one short outcome statement>
  material_invariants: []
  authorities: []
  source_boundary: <same scope as operator.source_scope>
  unresolved_basis: []
```

Do not search outside `source_scope` unless the operator explicitly expands the boundary (if expanded, log the expansion and reason). Missing external authorities stay listed in `evidence_not_examined` / `unresolved_basis` and force `UNKNOWN` on dependent candidates.

## Phase 2–3: Register and interrogation schemas

Extract explicit requirements and materially implied requirements (never pad with sentences or implementation traits) in first-encounter order (`R-01`, `R-02`, ...):

```yaml
requirement:
  id: R-01
  text: <source wording or precise implied obligation>
  source_pointer: <section/line/table/quote locator>
  source_basis: EXPLICIT | INFERRED | EXTERNAL | UNAVAILABLE
  force: MUST | MUST_NOT | SHOULD | SHOULD_NOT | MAY | UNSPECIFIED
  current_authority: <label from REQUIREMENT_LAW authority taxonomy, or UNKNOWN>
  kind: OUTCOME | CONSTRAINT | IMPLEMENTATION_CHOICE | ASSUMPTION | MIXED | UNKNOWN
```

For each material candidate, record its interrogation before assigning a label:

```yaml
interrogation:
  requirement_id: R-01
  contract_surface:
    kind: HUMAN_POLICY | MACHINE_CONSUMED | UNKNOWN
    consumers: []
    consumer_closure:
      status: ESTABLISHED | INCOMPLETE | UNKNOWN
      basis: <authoritative permission or per-consumer preservation evidence, else null>
  ownership_basis: <label + evidence, or UNKNOWN>
  deletion_counterfactual: <specific material break, or none established>
  relaxation_counterfactual: <weaker form + positive sufficiency witness, or null>
  solution_test: OUTCOME_OR_CONSTRAINT | SOLUTION_CHOICE | MIXED | UNKNOWN
  evidence_refs: []
  unresolved: []
```

## Phase 4–5: Disposition and boundedness records

Emit one final disposition per candidate and log runtime coverage (`candidate_cap` is `uncapped` in v0.2.0; smaller evaluation caps must never be substituted):

```yaml
disposition:
  requirement_id: R-01
  current_authority: <preserved binding basis or UNKNOWN>
  recommendation: KEEP | DELETE | RELAX | REWRITE | UNKNOWN
  concrete_break_if_deleted: <named failure, or counterfactual if DELETE, or unresolved>
  proposed_survivor: <surviving text, weaker form, recovered outcome, or null>
  sufficiency_witness: <required for RELAX only: per-invariant proof under weaker form>
  basis: <evidence-grounded rationale>
  source_refs: []
  confidence_boundary: <what remains unestablished>

bounds:
  candidate_cap: uncapped
  cap_selection_basis: v0.2.0-release-uncapped
  candidates_extracted: <count>
  candidates_interrogated: <count>
  deferred_tail: [] # If truncated: [{candidate_id_or_pointer, reason_deferred, expected_materiality}]
  truncated: false
```

If a scan cannot inspect the full source, set `truncated: true`, retain every unexamined item in `deferred_tail` with `recommendation: UNKNOWN` and `analysis_status: DEFERRED`, and disclose the partial boundary in `ANSWER TO OPERATOR`.

## Phase 6–7: Coupling clusters and survivor assembly

Inspect requirement interactions across surviving/provisional items:

```yaml
coupled_cluster:
  cluster_id: C-01
  requirement_ids: [R-04, R-09]
  why_individually_load_bearing: <per-candidate explanation>
  joint_counterfactual: <consequence of joint removal or relaxation>
  recommendation: KEEP_AS_SET | DELETE_AS_SET | RELAX_AS_SET | UNKNOWN
  basis: <source evidence>
  source_refs: []
  confidence_boundary: <scope/uncertainty limit>
```

Assemble `proposed_surviving_requirement_set` (`authority: REVIEW_PROPOSAL_ONLY`, join key `requirement_id + source_pointer`) keeping `KEEP`, `RELAX` (weaker form), `REWRITE` (recovered outcome + removed mechanism), and `UNKNOWN` (with unresolved boundary), while listing `DELETE` IDs separately. Emit `<= 5` ordered investigation/decision `first_moves` and **one** `first_move` (`order: 1`, `exactly_one: true`). Never emit implementation tasks as first moves.
