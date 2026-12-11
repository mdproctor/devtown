# io.casehub.devtown.domain.sla.SlaEstimator

**Package:** `io.casehub.devtown.domain.sla`

**Kind:** `class`

## Constructors

### `private SlaEstimator()`

## Methods

### `public static java.util.Optional<io.casehub.devtown.domain.sla.SlaEstimate> estimate(java.util.List<io.casehub.devtown.domain.cbr.Precedent> precedents)`

#### Parameters

- `precedents` (`java.util.List<io.casehub.devtown.domain.cbr.Precedent>`)

### `private static io.casehub.devtown.domain.sla.DurationStats statsFrom(java.util.List<java.time.Duration> sorted)`

#### Parameters

- `sorted` (`java.util.List<java.time.Duration>`)
