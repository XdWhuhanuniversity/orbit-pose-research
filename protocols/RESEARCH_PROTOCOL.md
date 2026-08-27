# Research Protocol

## Scope

The research track evaluates a fixed `indexed direct` implementation for
snapshot-local orbital plane candidates and phase order. It does not modify
inference rules during evaluation.

## Primary status

Each input key receives exactly one primary status:

- `HIGH`;
- `RECOVERED`;
- `UNRESOLVED`;
- `EXPLICIT_REJECTION`.

Diagnostic reasons are stored separately. One input key may have multiple
diagnostic reasons, but it is counted once in primary status totals.

## Evidence sources

The following sources remain separate and are never collapsed into one
uncertainty value:

- `same_tle_sample_count`;
- `same_tle_common_epoch_t0_perturbation`;
- `different_tle_common_epoch`;
- `cross_date_common_epoch_repeatability`.

These measurements are descriptive stability evidence. They do not generate a
dynamic threshold, selector, fallback, or coverage-based policy.

## Walker holdout

Walker truth is evaluation-only. Holdout parameters, random seeds, case roles,
and metrics must be fixed before execution. Report false merge, false split,
abstention, phase status, deletion stability, input-order stability, runtime,
and peak memory. Coverage cannot select a method.

## Production separation

Research artifacts do not update production qualification. Production remains
fail-closed until an independent qualification protocol is approved and its
Gate passes.
