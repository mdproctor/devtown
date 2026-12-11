# io.casehub.devtown.domain.trust.RepoConfidenceTier

**Package:** `io.casehub.devtown.domain.trust`

**Kind:** `enum`

## Fields

### `confidenceMultiplier` (`double`)

## Enum Constants

### `HIGH` (`io.casehub.devtown.domain.trust.RepoConfidenceTier`)

### `LOW` (`io.casehub.devtown.domain.trust.RepoConfidenceTier`)

### `MEDIUM` (`io.casehub.devtown.domain.trust.RepoConfidenceTier`)

## Constructors

### `private RepoConfidenceTier(double confidenceMultiplier)`

#### Parameters

- `confidenceMultiplier` (`double`)

## Methods

### `public static io.casehub.devtown.domain.trust.RepoConfidenceTier classify(int contributorCount, int pullRequestCount, java.time.Instant createdAt, java.time.Instant now)`

#### Parameters

- `contributorCount` (`int`)
- `pullRequestCount` (`int`)
- `createdAt` (`java.time.Instant`)
- `now` (`java.time.Instant`)

### `public double confidenceMultiplier()`

### `public static io.casehub.devtown.domain.trust.RepoConfidenceTier valueOf(java.lang.String name)`

#### Parameters

- `name` (`java.lang.String`)

### `public static io.casehub.devtown.domain.trust.RepoConfidenceTier[] values()`
