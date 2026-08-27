# Research scripts

The executable research scripts are maintained in the SDT2 source checkout so
they can use the frozen `orbit_analysis` package layout. This repository stores
the protocol and result index that identify the required source revision.

Use the SDT2 scripts only after checking their recorded source hashes and
running the independent `validate_pose_snapshot_artifact.py` validator with
both `--source-root` and `--input-root` where the input layout is available.
