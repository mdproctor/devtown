# io.casehub.devtown.domain.trust.RepoConfidenceProfile

**Package:** `io.casehub.devtown.domain.trust`

**Kind:** `record`

## Fields

### `adminOverride` (`boolean`)

### `contributorCount` (`int`)

### `createdAt` (`java.time.Instant`)

### `lastPushedAt` (`java.time.Instant`)

### `lastRefreshAt` (`java.time.Instant`)

### `pullRequestCount` (`int`)

### `repo` (`java.lang.String`)

### `starCount` (`int`)

### `tier` (`io.casehub.devtown.domain.trust.RepoConfidenceTier`)

## Record Components

### `adminOverride` (`boolean`)

### `contributorCount` (`int`)

### `createdAt` (`java.time.Instant`)

### `lastPushedAt` (`java.time.Instant`)

### `lastRefreshAt` (`java.time.Instant`)

### `pullRequestCount` (`int`)

### `repo` (`java.lang.String`)

### `starCount` (`int`)

### `tier` (`io.casehub.devtown.domain.trust.RepoConfidenceTier`)

## Constructors

### `public RepoConfidenceProfile(java.lang.String repo, int starCount, int contributorCount, int pullRequestCount, java.time.Instant createdAt, java.time.Instant lastPushedAt, io.casehub.devtown.domain.trust.RepoConfidenceTier tier, boolean adminOverride, java.time.Instant lastRefreshAt)`

#### Parameters

- `repo` (`java.lang.String`)
- `starCount` (`int`)
- `contributorCount` (`int`)
- `pullRequestCount` (`int`)
- `createdAt` (`java.time.Instant`)
- `lastPushedAt` (`java.time.Instant`)
- `tier` (`io.casehub.devtown.domain.trust.RepoConfidenceTier`)
- `adminOverride` (`boolean`)
- `lastRefreshAt` (`java.time.Instant`)

## Methods

### `public boolean adminOverride()`

### `public int contributorCount()`

### `public java.time.Instant createdAt()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public java.time.Instant lastPushedAt()`

### `public java.time.Instant lastRefreshAt()`

### `public int pullRequestCount()`

### `public java.lang.String repo()`

### `public int starCount()`

### `public io.casehub.devtown.domain.trust.RepoConfidenceTier tier()`

### `public final java.lang.String toString()`
