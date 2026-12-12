# YoungLionAssets · architecture

Inspected [8ff8875625](https://github.com/YoungLionOrganization/YoungLionAssets/commit/8ff8875625c950a05cf23601381dcc878619a43c) on main. Read [agent rules](AGENTS.md) before editing. Use the IDs in the [roadmap](ROADMAP.md#verification-plan) to select the relevant section.

## System boundary

Design sources feed a Python and Cairo generator. The outputs include vectors, raster variants, the manifest, catalog and previews. Legacy consumers use a separate migration index.

**Local references** — [README.tr.md](README.tr.md), [CATALOG.md](CATALOG.md), [migration.json](migration.json), [scripts/build.py](scripts/build.py).

**Verification entry point** — Run python3 scripts/build.py in a disposable checkout and compare generated outputs and catalog counts.

Each section identifies the implementation or distribution surface and the behavior to preserve. The two checks are acceptance criteria. They do not certify the baseline.

## 1. Vector sources

[designs](designs) · [scripts/build.py](scripts/build.py)

Outline geometry uses a consistent 64×64 canvas and inherited currentColor.

### 1.1 Baseline

Render a representative icon with two inherited colors and compare geometry.

### 1.2 Boundary case

Inspect edge strokes at small sizes for clipping or joined paths.

## 2. Raster variants

[assets/png](assets/png) · [assets/png-light](assets/png-light)

Light and dark backgrounds use different transparent exports with matching IDs.

### 2.1 Baseline

Check each vector has both 256×256 PNG variants.

### 2.2 Boundary case

Detect a missing counterpart or lost alpha channel in a temporary copy.

## 3. Consumer identifiers

[manifest.json](manifest.json) · [migration.json](migration.json)

Legacy filenames resolve to current IDs. Brand files remain outside the icon count.

### 3.1 Baseline

Resolve every legacy mapping and verify its referenced files exist.

### 3.2 Boundary case

Detect duplicate IDs and dangling catalog entries before distribution.
