# Fix My Requirements — Formal Sitting Output Template (`v1`)

## Contents
- [Contract rules](#contract-rules)
- [Machine-readable YAML contract (`fix-my-requirements.sitting.v1`)](#machine-readable-yaml-contract)
- [Typed field requirements](#typed-field-requirements)
- [Markdown human-readable template](#markdown-human-readable-template)

## Contract rules

1. Emit sections in the order below when formal structured output is requested; do not collapse the register into prose.
2. Every material register candidate (`R-NN`) appears once across the five `dispositions` lists (`KEEP`, `DELETE`, `RELAX`, `REWRITE`, `UNKNOWN`). Preserve `none` / `[]` rows for empty buckets.
3. Paired Markdown and YAML/JSON renderings must match per `requirement_id` on `contract_surface.kind`, `consumer_closure.status`, `consumer_closure.basis`, and `RELAX` `sufficiency_witness`.
4. `status.mode` MUST be `READ_ONLY_DIAGNOSIS`; `status.authority` MUST be `ADVISORY_NON_AUTHORITATIVE`; `proposed_surviving_requirement_set.authority` MUST be `REVIEW_PROPOSAL_ONLY`.

## Machine-readable YAML contract

```yaml
contract: "fix-my-requirements.sitting.v1"
title: "FIX MY REQUIREMENTS"
status:
  mode: "READ_ONLY_DIAGNOSIS"
  authority: "ADVISORY_NON_AUTHORITATIVE"
  source_mutation: "NOT_PERFORMED"
  implementation_started: "NOT_PERFORMED"
  notes: "<observed status note, or null>"

operator:
  ask: "<verbatim or minimally reconstructed operator question>"
  source_scope: "<named artifact, revision, or supplied material>"
  status: "OPEN | ANSWERED | PARTIALLY_ANSWERED"

evidence_boundary:
  examined_materials: ["<source pointer actually examined>"]
  source_revision: "<revision/version/date or null>"
  excluded_or_unavailable: ["<excluded/unavailable item, or []>"]
  authority_boundary: "<available authority only>"
  factual_uncertainties: ["<unresolved fact affecting disposition, or []>"]

job:
  statement: "<one short intended outcome>"
  material_invariants: ["<must-not-break property>"]
  authorities: ["<named authority or null>"]
  source_boundary: "<same scope>"
  unresolved_basis: ["<missing basis or []>"]

requirement_register:
  - id: "R-01"
    text: "<requirement wording or precise implied obligation>"
    source_pointer: "<stable section/line/quote locator>"
    source_basis: "EXPLICIT | INFERRED | EXTERNAL | UNAVAILABLE"
    force: "MUST | MUST_NOT | SHOULD | SHOULD_NOT | MAY | UNSPECIFIED"
    current_authority: "<current binding basis or UNKNOWN>"
    kind: "OUTCOME | CONSTRAINT | IMPLEMENTATION_CHOICE | ASSUMPTION | MIXED | UNKNOWN"

interrogation:
  - requirement_id: "R-01"
    authority_question: "<who/what binds this?>"
    contract_surface:
      kind: "HUMAN_POLICY | MACHINE_CONSUMED | UNKNOWN"
      consumers: ["<named consumer or []>"]
      consumer_closure:
        status: "ESTABLISHED | INCOMPLETE | UNKNOWN"
        basis: "<authoritative permission or per-consumer proof, or null>"
    deletion_counterfactual: "<specific break if deleted, or none established>"
    relaxation_counterfactual: "<weaker form + sufficiency, or null>"
    requirement_vs_solution: "OUTCOME_OR_CONSTRAINT | SOLUTION_CHOICE | MIXED | UNKNOWN"
    unresolved_questions: ["<open question or []>"]

dispositions:
  KEEP:
    - requirement_id: "R-01"
      current_authority: "<value>"
      recommendation: "KEEP"
      concrete_break_if_deleted: "<specific failure>"
      proposed_survivor: "<obligation>"
      basis: "<source-grounded reason>"
      source_refs: ["<pointer>"]
      confidence_boundary: "<limit>"
  DELETE:
    - requirement_id: "R-02"
      current_authority: "<value>"
      recommendation: "DELETE"
      concrete_break_if_deleted: "<why job + invariants survive removal>"
      proposed_survivor: null
      basis: "<evidence>"
      source_refs: ["<pointer>"]
      confidence_boundary: "<limit>"
  RELAX:
    - requirement_id: "R-03"
      current_authority: "<value>"
      recommendation: "RELAX"
      concrete_break_if_deleted: "<served invariant>"
      proposed_survivor: "<weaker concrete form>"
      sufficiency_witness: "<source-grounded reason each served invariant survives>"
      basis: "<reason>"
      source_refs: ["<pointer>"]
      confidence_boundary: "<limit>"
  REWRITE:
    - requirement_id: "R-04"
      current_authority: "<value>"
      recommendation: "REWRITE"
      concrete_break_if_deleted: "<outcome preserved without mechanism>"
      proposed_survivor: "<recoverable outcome>"
      basis: "<reason>"
      source_refs: ["<pointer>"]
      confidence_boundary: "<limit>"
  UNKNOWN:
    - requirement_id: "R-05"
      current_authority: "<value>"
      recommendation: "UNKNOWN"
      concrete_break_if_deleted: "<unresolved consequence>"
      proposed_survivor: null
      basis: "<specific missing authority/scope/fact/coupling>"
      source_refs: ["<pointer>"]
      confidence_boundary: "<exact uncertainty>"

coupled_requirements:
  - cluster_id: "C-01"
    requirement_ids: ["R-01", "R-02"]
    why_individually_load_bearing: "<explanation>"
    joint_counterfactual: "<consequence of joint removal/relaxation>"
    recommendation: "KEEP_AS_SET | DELETE_AS_SET | RELAX_AS_SET | UNKNOWN"
    basis: "<evidence>"
    source_refs: ["<pointer>"]
    confidence_boundary: "<limit>"

proposed_surviving_requirement_set:
  authority: "REVIEW_PROPOSAL_ONLY"
  join_key: "requirement_id + source_pointer"
  entries:
    - requirement_id: "R-01"
      source_pointer: "<exact register pointer>"
      source_text: "<source text or null>"
      proposed_text: "<surviving obligation>"
      disposition: "KEEP | RELAX | REWRITE | UNKNOWN"
      force: "MUST | MUST_NOT | SHOULD | SHOULD_NOT | MAY | UNSPECIFIED"
      pending_reason: "<reason when UNKNOWN, else null>"
  omitted_deleted_ids: ["<R-ID or []>"]
  set_boundary: "<non-authoritative review limit>"

truncation:
  status: "FULL | TRUNCATED"
  candidate_cap: "uncapped"
  material_candidate_count: "<int or null>"
  examined_candidate_count: "<int>"
  deferred_candidate_count: "<int; 0 when FULL>"
  deferred_tail: []
  deferral_reason: "<reason or null when FULL>"
  continuation_boundary: "<next boundary or null when FULL>"

first_moves:
  - move_id: "M-01"
    order: 1
    action: "<bounded check or decision, never implementation>"
    target_requirement_ids: ["<R-ID or []>"]
    expected_evidence: "<evidence>"
    dependency: "<dependency or null>"

first_move:
  move_id: "M-01"
  rationale: "<why this is first>"
  exactly_one: true

answer_to_operator:
  direct_answer: "<direct answer at stated evidence boundary>"
  limitations: "<material limitation or 'none identified'>"
```

## Typed field requirements

- `contract`: literal `"fix-my-requirements.sitting.v1"`.
- `dispositions`: all five keys (`KEEP`, `DELETE`, `RELAX`, `REWRITE`, `UNKNOWN`) present, every register ID placed once, `RELAX` carrying non-empty `sufficiency_witness`, `MACHINE_CONSUMED` `DELETE`/`RELAX` allowed only with `consumer_closure.status == ESTABLISHED` and non-empty `basis`.
- `first_moves`: 1–5 distinct moves; `first_move.move_id` equals item with `order: 1`; `first_move.exactly_one` is `true`.
- `truncation`: `candidate_cap == "uncapped"`; if `FULL`, `deferred_candidate_count == 0`, `deferred_tail == []`, `deferral_reason == null`, `continuation_boundary == null`.

## Markdown human-readable template

```markdown
# FIX MY REQUIREMENTS

## OPERATOR QUESTION
- Ask: <verbatim or minimally reconstructed question>
- Source scope: <named bounded source>

## EVIDENCE BOUNDARY
- Examined: <materials actually examined>
- Excluded/unavailable: <missing material or `none identified`>
- Authority boundary: <available authority only>
- Analysis status: <FULL or TRUNCATED; cap and counts>

## JOB
<one short statement>

### Material invariants
| Invariant | Source pointer / basis |
|---|---|
| <invariant> | <pointer or `UNAVAILABLE`> |

## REQUIREMENT REGISTER
| ID | Requirement | Source pointer | Basis | Force | Current authority | Kind |
|---|---|---|---|---|---|---|
| R-01 | <text> | <pointer> | EXPLICIT/INFERRED/EXTERNAL/UNAVAILABLE | MUST/MUST_NOT/SHOULD/SHOULD_NOT/MAY/UNSPECIFIED | <authority or UNKNOWN> | OUTCOME/CONSTRAINT/IMPLEMENTATION_CHOICE/ASSUMPTION/MIXED/UNKNOWN |

## CONTRACT SURFACE / CONSUMER CLOSURE
| Requirement ID | Surface kind | Consumers | Consumer-closure status | Closure basis |
|---|---|---|---|---|
| <R-ID or `none`> | HUMAN_POLICY/MACHINE_CONSUMED/UNKNOWN | <consumers or `none`> | ESTABLISHED/INCOMPLETE/UNKNOWN | <basis or UNKNOWN/blocked> |

## DISPOSITIONS

### KEEP
| Requirement ID | Current authority | Concrete break if deleted | Proposed survivor | Basis | Source refs | Confidence boundary |
|---|---|---|---|---|---|---|

### DELETE
| Requirement ID | Current authority | Concrete break if deleted (counterfactual) | Proposed survivor | Basis | Source refs | Confidence boundary |
|---|---|---|---|---|---|---|

### RELAX
| Requirement ID | Current authority | Concrete break if deleted | Proposed survivor (weaker form) | Sufficiency witness | Basis | Source refs | Confidence boundary |
|---|---|---|---|---|---|---|---|

### REWRITE
| Requirement ID | Current authority | Concrete break if deleted | Proposed survivor (outcome/constraint) | Basis | Source refs | Confidence boundary |
|---|---|---|---|---|---|---|

### UNKNOWN
| Requirement ID | Current authority | Concrete break if deleted | Proposed survivor | Basis for uncertainty | Source refs | Confidence boundary |
|---|---|---|---|---|---|---|

## COUPLED REQUIREMENTS
| Cluster ID | Requirement IDs | Why individually load-bearing | Joint counterfactual | Recommendation | Basis | Source refs | Confidence boundary |
|---|---|---|---|---|---|---|---|

## PROPOSED SURVIVING REQUIREMENT SET
**Authority:** REVIEW PROPOSAL ONLY; not an approved source change.

| Requirement ID | Source pointer (join key) | Source text | Proposed text | Disposition | Force | Pending reason |
|---|---|---|---|---|---|---|

Omitted DELETE IDs: <R-IDs or `none`>
Set boundary: <what remains unresolved>

## TRUNCATION / DEFERRED TAIL
- Status: <FULL or TRUNCATED>
- Candidate cap: uncapped
- Material candidates: <count or `unknown`>
- Examined: <count>
- Deferred: <count>
- Deferred tail: <candidate IDs/pointers and reasons, or `none`>
- Continuation boundary: <what must be examined next, or `none`>

## FIRST MOVES
| Order | Move ID | Action (bounded/read-only) | Target IDs | Expected evidence | Dependency |
|---|---|---|---|---|---|
| 1 | M-01 | <single highest-leverage move> | <R-IDs or `none`> | <evidence> | <dependency or `none`> |

**FIRST MOVE (exactly one):** M-01 — <why this is first>.

## ANSWER TO OPERATOR
<direct answer bounded by evidence above>

## STATUS
- Mode: READ_ONLY_DIAGNOSIS
- Authority: ADVISORY_NON_AUTHORITATIVE
- Source mutation: NOT_PERFORMED
- Implementation started: NOT_PERFORMED
- Limitations: <material limitations>
```
