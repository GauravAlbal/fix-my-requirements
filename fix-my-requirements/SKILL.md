---
name: fix-my-requirements
description: >-
  Audits a PRD, RFC, design document, issue, or implementation plan before coding
  and classifies explicit and implied requirements as KEEP, DELETE, RELAX,
  REWRITE, or UNKNOWN. Use when reviewing specs, PRDs, RFCs, or plans for
  scope creep, over-specification, inherited constraints, or solution-disguised
  requirements. Read-only diagnosis only.
license: CC-BY-4.0
metadata:
  author: Gaurav Albal
  version: "0.2.0"
---

# Fix My Requirements

Identify which requirements in a bounded artifact actually deserve to survive before implementation effort is spent on them.

## Non-Negotiable Law

1. **Advise read-only.** Diagnose and recommend `KEEP`, `DELETE`, `RELAX`, `REWRITE`, or `UNKNOWN`. Never edit the source artifact or repository, approve your own recommendations, or start implementation.
2. **Keep authority and force intact.** Record what currently makes each candidate binding (`current_authority`) separately from your recommendation. Never silently downgrade `MUST` to `SHOULD` or preferred to required.
3. **Absence is not deletion evidence.** Missing rationale, owner, or unused code routes to `UNKNOWN`, never `DELETE`. Implementation is evidence of consequences, never circular authority for itself.
4. **Every `DELETE` needs a concrete counterfactual.** State why the named job, material invariants, and interfaces survive complete removal without unresolved authority or coupling.
5. **Every `RELAX` needs a two-sided sufficiency witness.** Name the concrete break if deleted, name the weaker survivor (`force`, `threshold`, `scope`, `timing`, `durability`, or `precision`), and give a source-grounded reason each served invariant still holds; otherwise use `UNKNOWN` (check `REWRITE` first when text conflates mechanism with outcome).
6. **Machine-consumed contract veto.** For schema fields, wire formats, receipts, APIs/ABIs, persistence formats, protocol messages, or enumerated states (`MACHINE_CONSUMED`), `DELETE` and `RELAX` are forbidden unless `consumer_closure` is `ESTABLISHED` (authoritative permission for the weaker contract, OR every material consumer identified with positive preservation evidence). `"Seems overkill"` never closes it — use `KEEP` or `UNKNOWN`.
7. **Uncapped coverage (`candidate_cap: uncapped`).** Interrogate every material candidate within the examined source boundary. If context is partial, mark `TRUNCATED`, preserve unexamined candidates in `deferred_tail` as `UNKNOWN`, and never claim full coverage.

## Workflow

Execute these steps in order:

1. **Bind ask and boundary.** Record the operator's exact ask (`operator.ask`) and examined `source_scope`. Note unexamined/unavailable external contracts without silently expanding scope.
2. **Recover job and invariants.** State one short outcome statement (`job.statement`), material invariants, named authorities, and explicit non-goals. Do not turn this into an architecture review.
3. **Extract requirement register.** List explicit and materially implied candidates in encounter order (`R-01`, `R-02`, ...) with `source_pointer`, `source_basis` (`EXPLICIT | INFERRED | EXTERNAL | UNAVAILABLE`), `force` (`MUST | MUST_NOT | SHOULD | SHOULD_NOT | MAY | UNSPECIFIED`), `current_authority`, and `kind`.
4. **Interrogate each candidate.** In order:
   - Classify contract surface (`HUMAN_POLICY | MACHINE_CONSUMED | UNKNOWN`) and `consumer_closure` if typed/machine-read.
   - Identify who/what binds it (`current_authority`).
   - Run the delete counterfactual (what material invariant or outcome fails?).
   - Distinguish outcome/constraint from proposed mechanism (`REWRITE` if mechanism hides a recoverable outcome).
   - Assign one disposition using strict precedence: `MACHINE_CONSUMED` veto -> `UNKNOWN` (if unresolved) -> `REWRITE` -> `RELAX` (only with sufficiency witness) -> `DELETE` (only with concrete preservation counterfactual) -> `KEEP`.
5. **Run coupling pass.** Inspect surviving and candidate interactions for mutual-justification loops (`A requires B` while `B` exists only for `A`, or mechanism `X` creating dependency `B`). Emit `C-NN` clusters (`KEEP_AS_SET | DELETE_AS_SET | RELAX_AS_SET | UNKNOWN`) and reconcile individual dispositions.
6. **Assemble surviving proposal and exit.** Emit a source-joinable `PROPOSED SURVIVING REQUIREMENT SET` (`REVIEW_PROPOSAL_ONLY`), at most **five** `FIRST MOVES` (investigation/decision steps, never implementation) with **exactly one** `FIRST MOVE`, and a direct answer to `operator.ask`.

## Example

Input excerpt (`RFC §2.1`):
> *"The service MUST persist all user sessions in Redis so logins survive across web workers."*

Diagnosis output (abbreviated):
- **`R-01`** (`RFC §2.1`, `MUST`, `IMPLEMENTATION_CHOICE`): *Persist sessions in Redis.*
- **Surface:** `HUMAN_POLICY` (internal mechanism choice; no external wire contract exposed).
- **Counterfactual:** Removing cross-worker session persistence breaks logged-in requests landing on different workers; replacing Redis with another shared/stateless store preserves the outcome.
- **Disposition:** `REWRITE` — recover invariant: *"The service MUST preserve authenticated sessions across any web worker."* Remove `Redis` from the normative obligation.

## Edge Cases and Routing

- **`REWRITE` vs. `RELAX`:** Swap of implementation mechanism (`Redis`, `PostgreSQL`, `Kafka`) where the outcome is recoverable -> `REWRITE`. Weakening a real quantitative or scope bound (`50 ms -> 500 ms`, `MUST -> SHOULD`) with positive witness -> `RELAX`.
- **Sibling tool boundaries:**
  - Component necessity when requirements are already accepted -> use `simplify`.
  - Single claim/test proof status -> use `proof`.
  - Hollow, flaky, or failing test suites -> use `fix-my-tests`.

## On-Demand References

Load these one-level-deep files only when the task needs deeper detail:

- [references/REQUIREMENT_LAW.md](references/REQUIREMENT_LAW.md) — full authority taxonomy, `RELAX` witness standard, `MACHINE_CONSUMED` veto rules, and coupling criteria.
- [references/PROTOCOL.md](references/PROTOCOL.md) — per-phase YAML/interrogation schemas and audit checklists for large multi-requirement specs.
- [assets/sitting-template.md](assets/sitting-template.md) — complete `fix-my-requirements.sitting.v1` JSON/YAML + Markdown contract template when formal structured output is requested.
