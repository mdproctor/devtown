# io.casehub.devtown.domain.trust.RepoMetadataSnapshot

**Package:** `io.casehub.devtown.domain.trust`

**Kind:** `record`

## Fields

### `contributorCount` (`int`)

### `createdAt` (`java.time.Instant`)

### `lastPushedAt` (`java.time.Instant`)

### `pullRequestCount` (`int`)

### `repo` (`java.lang.String`)

### `starCount` (`int`)

## Record Components

### `contributorCount` (`int`)

### `createdAt` (`java.time.Instant`)

### `lastPushedAt` (`java.time.Instant`)

### `pullRequestCount` (`int`)

### `repo` (`java.lang.String`)

### `starCount` (`int`)

## Constructors

### `public RepoMetadataSnapshot(java.lang.String repo, int starCount, int contributorCount, int pullRequestCount, java.time.Instant createdAt, java.time.Instant lastPushedAt)`

#### Parameters

- `repo` (`java.lang.String`)
- `starCount` (`int`)
- `contributorCount` (`int`)
- `pullRequestCount` (`int`)
- `createdAt` (`java.time.Instant`)
- `lastPushedAt` (`java.time.Instant`)

## Methods

### `public int contributorCount()`

### `public java.time.Instant createdAt()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public java.time.Instant lastPushedAt()`

### `public int pullRequestCount()`

### `public java.lang.String repo()`

### `public int starCount()`

### `public final java.lang.String toString()`
