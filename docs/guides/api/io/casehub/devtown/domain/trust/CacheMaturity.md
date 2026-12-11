# io.casehub.devtown.domain.trust.CacheMaturity

**Package:** `io.casehub.devtown.domain.trust`

**Kind:** `enum`

## Fields

### `maxObservations` (`int`)

### `minObservations` (`int`)

### `staleDuration` (`java.time.Duration`)

## Enum Constants

### `COLD` (`io.casehub.devtown.domain.trust.CacheMaturity`)

### `HOT` (`io.casehub.devtown.domain.trust.CacheMaturity`)

### `MATURE` (`io.casehub.devtown.domain.trust.CacheMaturity`)

### `WARM` (`io.casehub.devtown.domain.trust.CacheMaturity`)

## Constructors

### `private CacheMaturity(int minObservations, int maxObservations, java.time.Duration staleDuration)`

#### Parameters

- `minObservations` (`int`)
- `maxObservations` (`int`)
- `staleDuration` (`java.time.Duration`)

## Methods

### `public static io.casehub.devtown.domain.trust.CacheMaturity forObservationCount(int count)`

#### Parameters

- `count` (`int`)

### `public boolean isStale(java.time.Instant lastRefresh, java.time.Instant now)`

#### Parameters

- `lastRefresh` (`java.time.Instant`)
- `now` (`java.time.Instant`)

### `public static io.casehub.devtown.domain.trust.CacheMaturity valueOf(java.lang.String name)`

#### Parameters

- `name` (`java.lang.String`)

### `public static io.casehub.devtown.domain.trust.CacheMaturity[] values()`
