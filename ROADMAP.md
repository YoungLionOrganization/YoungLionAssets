# YoungLionAssets · roadmap

## Proposed delivery order

Use the linked checks to identify gaps first. If the current implementation already passes, record the evidence and skip the change. These proposals carry no release commitment.

1. Flag source geometry and stroke deviations before generation. [Checks 1.1 and 1.2](ARCHITECTURE.md#L15-L27)
2. Rebuild both raster palettes and inspect contrast at small sizes. [Checks 2.1 and 2.2](ARCHITECTURE.md#L29-L41)
3. Reconcile migration aliases with the catalog and both language guides. [Checks 3.1 and 3.2](ARCHITECTURE.md#L43-L55)

## Verification plan

Baseline `8ff8875625`. Read the [architecture preamble](ARCHITECTURE.md#system-boundary) and [agent rules](AGENTS.md). These proposed checks track evidence separately from feature delivery. Existing release plans and policies retain their priority.

Start with 1.1. Use its baseline for downstream comparisons. Within each group establish the normal case before the edge case. Record revision, environment, path, input and observed result beside each completed leaf. Keep partial work open and add child IDs without renumbering. Recheck parents after every change.

- [ ] 1.0 Vector sources — [contract](ARCHITECTURE.md#L15-L19)
  - [ ] 1.1 Render a representative icon with two inherited colors and compare geometry. [Evidence criteria](ARCHITECTURE.md#L21-L23)
  - [ ] 1.2 Inspect edge strokes at small sizes for clipping or joined paths. [Evidence criteria](ARCHITECTURE.md#L25-L27)

- [ ] 2.0 Raster variants — [contract](ARCHITECTURE.md#L29-L33)
  - [ ] 2.1 Check each vector has both 256×256 PNG variants. [Evidence criteria](ARCHITECTURE.md#L35-L37)
  - [ ] 2.2 Detect a missing counterpart or lost alpha channel in a temporary copy. [Evidence criteria](ARCHITECTURE.md#L39-L41)

- [ ] 3.0 Consumer identifiers — [contract](ARCHITECTURE.md#L43-L47)
  - [ ] 3.1 Resolve every legacy mapping and verify its referenced files exist. [Evidence criteria](ARCHITECTURE.md#L49-L51)
  - [ ] 3.2 Detect duplicate IDs and dangling catalog entries before distribution. [Evidence criteria](ARCHITECTURE.md#L53-L55)
