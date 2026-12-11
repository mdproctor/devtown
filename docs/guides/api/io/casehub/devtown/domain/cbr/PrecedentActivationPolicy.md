# io.casehub.devtown.domain.cbr.PrecedentActivationPolicy

**Package:** `io.casehub.devtown.domain.cbr`

**Kind:** `class`

## Constructors

### `private PrecedentActivationPolicy()`

## Methods

### `public static java.util.Set<java.lang.String> evaluate(java.util.List<io.casehub.devtown.domain.cbr.Precedent> precedents, java.util.function.Function<java.lang.String,io.casehub.devtown.domain.cbr.ActivationThreshold> thresholds)`

#### Parameters

- `precedents` (`java.util.List<io.casehub.devtown.domain.cbr.Precedent>`)
- `thresholds` (`java.util.function.Function<java.lang.String,io.casehub.devtown.domain.cbr.ActivationThreshold>`)

### `private static java.util.Map<java.lang.String,java.lang.Double> weightedFindings(java.util.List<io.casehub.devtown.domain.cbr.Precedent> precedents)`

#### Parameters

- `precedents` (`java.util.List<io.casehub.devtown.domain.cbr.Precedent>`)
