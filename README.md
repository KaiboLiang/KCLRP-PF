# KCLRP-PF data release

This repository contains the public instance data for the Kinematic Continuous Location-Routing Problem for Perishable Fronts (KCLRP-PF).

It is the submission-stage data release. It contains no solver code, algorithm implementations, raw experimental outputs, manuscript files, or unpublished intermediate materials.

## Contents

- `data/main_testbed/`: 27 S/M/L instances used for the main 27-instance benchmark.
- `data/solver_boundary/`: 27 SMI/MI/LMI nested instances used for the finite-stage solver-boundary experiment.
- `data/README.md`: instance structure, naming convention, provenance, and release scope.
- `MANIFEST.sha256`: file-level SHA-256 checksums.

The main test bed crosses three scales, three spatial patterns, and three quality-decay levels. The solver-boundary suite uses 10-, 16-, and 22-zone nested cases, with nine cases at each scale.

The JSON files are machine-readable inputs. Please retain their names when using the released code package, because case identifiers are part of the reported-result provenance.

## Release status

This release is provided for editorial assessment and reproducibility during manuscript review. A full code-and-results release will accompany acceptance. No open-source license is asserted until the authors select one.
