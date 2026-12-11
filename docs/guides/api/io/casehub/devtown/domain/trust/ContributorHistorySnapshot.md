# io.casehub.devtown.domain.trust.ContributorHistorySnapshot

**Package:** `io.casehub.devtown.domain.trust`

**Kind:** `record`

## Fields

### `closedCount` (`int`)

### `contributorNumericId` (`long`)

### `login` (`java.lang.String`)

### `mergedCount` (`int`)

### `newestPrAt` (`java.time.Instant`)

### `oldestPrAt` (`java.time.Instant`)

### `repo` (`java.lang.String`)

## Record Components

### `closedCount` (`int`)

### `contributorNumericId` (`long`)

### `login` (`java.lang.String`)

### `mergedCount` (`int`)

### `newestPrAt` (`java.time.Instant`)

### `oldestPrAt` (`java.time.Instant`)

### `repo` (`java.lang.String`)

## Constructors

### `public ContributorHistorySnapshot(java.lang.String login, long contributorNumericId, java.lang.String repo, int mergedCount, int closedCount, java.time.Instant oldestPrAt, java.time.Instant newestPrAt)`

#### Parameters

- `login` (`java.lang.String`)
- `contributorNumericId` (`long`)
- `repo` (`java.lang.String`)
- `mergedCount` (`int`)
- `closedCount` (`int`)
- `oldestPrAt` (`java.time.Instant`)
- `newestPrAt` (`java.time.Instant`)

## Methods

### `public int closedCount()`

### `public long contributorNumericId()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public java.lang.String login()`

### `public int mergedCount()`

### `public java.time.Instant newestPrAt()`

### `public java.time.Instant oldestPrAt()`

### `public java.lang.String repo()`

### `public final java.lang.String toString()`
