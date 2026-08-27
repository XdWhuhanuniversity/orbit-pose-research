# Orbit Pose Research Reproduction

Research-only reproduction materials for the snapshot-local orbital pose
baseline developed in SDT2. The method estimates:

- orbital-plane direction (the pole normal);
- snapshot-local orbital state and radial position;
- rotation-equivalent in-plane phase order.

This repository is not a production package. It does not authorize production
qualification, topology consumption, confidence claims, covariance claims, or
real-world plane-accuracy claims. `HIGH`, `RECOVERED`, and `UNRESOLVED` remain
research evidence states.

## Current baseline

The source evidence was produced from the SDT2 research worktree at commit
`dbcb691dcb4fddd34d75bfd4eedc8264168eaeae`. The source worktree was dirty at
the time of generation, so this revision is an archival snapshot and not yet
the final clean paper baseline.

The frozen operational implementation is `indexed direct`. Its clustering
rules, fixed compactness scale, phase semantics, and production interface are
outside the scope of this repository. The production interface remains only
`orbit_id` and `orbit_within_id`.

## Repository contents

- `protocols/`: research and qualification boundaries;
- `results/`: compact result index and status summaries;
- `provenance/`: source/runtime/input hash metadata;
- `research/`: notes about using the validator and source checkout.

Large snapshot JSON files and raw TLE inputs are intentionally not committed.
Their hashes and dataset identities are recorded in `results/index.json`.
Redistribution of raw TLE files must follow their source terms.

## Reproduction boundary

The research scripts currently live with the frozen SDT2 source tree because
they use the `orbit_analysis` package layout. Reproduction therefore requires:

1. a checkout of the source repository at the recorded clean baseline commit;
2. the raw TLE inputs identified by the recorded SHA-256 values;
3. the research scripts and validator from that checkout;
4. a clean runtime with the versions recorded in `provenance/source_snapshot.json`.

Before paper experiments, create a new clean source commit, regenerate every
artifact, and update this repository's index. Do not treat the current dirty
snapshot as the final scientific baseline.

## Scientific status

The included results establish engineering reproducibility and internal
consistency for the declared datasets. Walker truth is evaluation-only. Real
TLE results do not establish independent plane truth, accuracy, probability,
or covariance.
