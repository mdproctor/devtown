# io.casehub.devtown.domain.trust.ContributorGitHubProfile

**Package:** `io.casehub.devtown.domain.trust`

**Kind:** `record`

## Fields

### `actorId` (`java.lang.String`)

### `closedCount` (`int`)

### `contributorNumericId` (`long`)

### `lastRefreshAt` (`java.time.Instant`)

### `login` (`java.lang.String`)

### `maturity` (`io.casehub.devtown.domain.trust.CacheMaturity`)

### `mergedCount` (`int`)

### `observationCount` (`int`)

### `repo` (`java.lang.String`)

## Record Components

### `actorId` (`java.lang.String`)

### `closedCount` (`int`)

### `contributorNumericId` (`long`)

### `lastRefreshAt` (`java.time.Instant`)

### `login` (`java.lang.String`)

### `maturity` (`io.casehub.devtown.domain.trust.CacheMaturity`)

### `mergedCount` (`int`)

### `observationCount` (`int`)

### `repo` (`java.lang.String`)

## Constructors

### `public ContributorGitHubProfile(java.lang.String login, long contributorNumericId, java.lang.String repo, java.lang.String actorId, int mergedCount, int closedCount, int observationCount, java.time.Instant lastRefreshAt, io.casehub.devtown.domain.trust.CacheMaturity maturity)`

#### Parameters

- `login` (`java.lang.String`)
- `contributorNumericId` (`long`)
- `repo` (`java.lang.String`)
- `actorId` (`java.lang.String`)
- `mergedCount` (`int`)
- `closedCount` (`int`)
- `observationCount` (`int`)
- `lastRefreshAt` (`java.time.Instant`)
- `maturity` (`io.casehub.devtown.domain.trust.CacheMaturity`)

## Methods

### `public java.lang.String actorId()`

### `public static java.lang.String actorIdFromGitHubNumericId(long numericId)`

#### Parameters

- `numericId` (`long`)

### `public int closedCount()`

### `public long contributorNumericId()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public java.time.Instant lastRefreshAt()`

### `public java.lang.String login()`

### `public io.casehub.devtown.domain.trust.CacheMaturity maturity()`

### `public int mergedCount()`

### `public int observationCount()`

### `public java.lang.String repo()`

### `public final java.lang.String toString()`
