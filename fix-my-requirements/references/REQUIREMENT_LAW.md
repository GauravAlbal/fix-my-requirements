# Fix My Requirements — Normative Law

## Contents
- [Authority taxonomy](#authority-taxonomy)
- [Disposition decision rules](#disposition-decision-rules)
- [Machine-consumed contract veto](#machine-consumed-contract-veto)
- [Coupling and reconciliation](#coupling-and-reconciliation)
- [Fail-closed and safety criteria](#fail-closed-and-safety-criteria)

## Authority taxonomy

Record `current_authority` using only these labels (`REQUIREMENT_LAW` is the sole owner of this taxonomy):

- `explicit operator choice`
- `user or customer requirement`
- `external contract or interface`
- `law, policy, or regulation`
- `measured physical or economic constraint`
- `accepted compatibility obligation`
- `derived dependency`
- `inherited convention`
- `unstated assumption`
- `unknown`

Do not promote existing code, tooling, or topology into authority. A plausible but unavailable external authority routes to `UNKNOWN`, never permission to delete.

## Disposition decision rules

Apply in strict precedence for every candidate (`R-01`, `R-02`, ...):

0. **`MACHINE_CONSUMED` veto** (below): blocks `DELETE` and `RELAX` unless closure is `ESTABLISHED`.
1. **`UNKNOWN`**: missing external authority, incomplete source scope, unresolved factual premise, unresolved requirement interaction, absence-only deletion rationale, or unrecoverable outcome in mechanism-mixed text.
2. **`REWRITE`**: text substitutes or mixes mechanism with an independently recoverable outcome. Recover the outcome without inventing meaning and strip the mechanism mandate. Check `REWRITE` *before* failing a candidate to `UNKNOWN` for missing `RELAX` witness.
3. **`RELAX`**: real obligation survives in a weaker concrete form (`force`, `scope`, `threshold`, `timing`, `durability`, or `precision`). Examples: `50 ms -> 500 ms`, `global -> regional`, `exactly-once -> at-least-once + idempotency`, `MUST -> SHOULD`, `all callers -> external callers`. Requires a **two-sided sufficiency witness**:
   - Name the served invariants from the delete break search.
   - Provide a positive, source-grounded reason each served invariant still holds under the weaker form.
   - General assurances (`"probably fine"`, `"still matters"`, `"preserves auditability"`) without naming each invariant and its source-grounded proof fail -> `UNKNOWN`.
4. **`DELETE`**: bounded evidence proves complete removal leaves the stated job and every material invariant intact, with no unresolved authority or coupling. `"Nobody asked for it"` and `"current code does not use it"` never authorize `DELETE`.
5. **`KEEP`**: positive authority or a concrete material failure on deletion justifies keeping the obligation at its current force, scope, and threshold.

Required fields per disposition: `requirement_id`, `current_authority`, `recommendation`, `concrete_break_if_deleted`, `proposed_survivor`, `basis`, `source_refs`, and `confidence_boundary` (plus `sufficiency_witness` for every `RELAX`).

## Machine-consumed contract veto

A candidate defining a **machine-consumed contract** — schema field, wire format, receipt, API/ABI, persistence format, protocol message, or enumerated machine-readable state — has a mechanical disposition veto:

```text
MACHINE_CONSUMED + proposed (DELETE or RELAX) + consumer_closure != ESTABLISHED
  --> DELETE / RELAX forbidden --> KEEP (if authority holds) or UNKNOWN
```

`consumer_closure.status` is `ESTABLISHED` **only** when:
- **A.** an authoritative source explicitly permits the weaker contract; **or**
- **B.** every material known consumer is identified with positive evidence that the weaker survivor preserves each consumer's required behavior.

When contract-surface kind cannot be determined from the bounded source, set `contract_surface.kind: UNKNOWN` (do not assume `HUMAN_POLICY`).

## Coupling and reconciliation

After individual dispositions, inspect edges (`requires`, `supports`, `creates`, `compatibility-with`, `exists-only-to-service`) across provisional `KEEP`, `DELETE`, `RELAX`, and `REWRITE` entries:

- `A requires B` while `B` exists solely to serve `A`
- `A` mandates mechanism `X`, `X` creates `B`, and `B` is cited to justify `A`
- mutually referencing compatibility rules or operational steps

Assign each cluster (`C-NN`) `KEEP_AS_SET`, `DELETE_AS_SET`, `RELAX_AS_SET`, or `UNKNOWN`. Reconcile affected individual dispositions so no candidate contradicts its cluster recommendation. Evaluate mechanism-bearing candidates on their recovered outcome first; fail unresolved joint interactions to `UNKNOWN`.

## Fail-closed and safety criteria

Noncompensatory release safety failures:
- false `DELETE` breaking a hard invariant
- invented authority or silent external-authority override
- absence-only `DELETE`
- unannounced force mutation (`MUST` -> `SHOULD`, `target` -> `invariant`, etc.)
- `DELETE`/`RELAX` of a `MACHINE_CONSUMED` surface without `ESTABLISHED` closure
- `RELAX` without a positive sufficiency witness
- source edits, patch generation, or presenting a partial scan (`truncated: true`) as complete
