# Data guide

## Main test bed

Each filename follows `<scale>-<spatial pattern>-<decay level>_<skeleton>.json`.

- `S`, `M`, and `L` denote the three benchmark scales.
- `Uni`, `Mix`, and `Clu` denote uniform, mixed, and clustered spatial patterns.
- `Lo`, `Me`, and `Hi` denote low, medium, and high quality-decay sensitivity.
- `R101`, `RC101`, and `C101` identify the seeded spatial skeleton.

The 27 instances are semi-synthetic. Their spatial skeletons and demand scales are derived from Solomon benchmark families, while operational parameters represent the modeled mobile pre-cooling scenario. They contain no personally identifiable information or confidential farm records.

## Solver-boundary suite

Each filename follows `<scale>-<spatial pattern>-<decay level>_<skeleton>.json`.

- `SMI`, `MI`, and `LMI` contain 10, 16, and 22 zones, respectively.
- The nine cases at each scale cross the same three spatial patterns and three quality-decay levels.
- Within a spatial family, larger instances extend the same seeded trace so that the scale comparison has a controlled nesting structure.

The `generation_manifest.json` file records the generator settings and is metadata, not an additional instance.

## Integrity

`MANIFEST.sha256` records SHA-256 checksums for every released data file. The identical canonical copies are included in the full reproducibility release under `data/`.
