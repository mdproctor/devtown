# io.casehub.devtown.domain.RepoChangeEntry

**Package:** `io.casehub.devtown.domain`

**Kind:** `record`

## Fields

### `changedPaths` (`java.util.List<java.lang.String>`)

### `contributor` (`java.lang.String`)

### `headSha` (`java.lang.String`)

### `linesChanged` (`int`)

### `owner` (`java.lang.String`)

### `prNumber` (`int`)

### `repo` (`java.lang.String`)

### `targetBranch` (`java.lang.String`)

## Record Components

### `changedPaths` (`java.util.List<java.lang.String>`)

### `contributor` (`java.lang.String`)

### `headSha` (`java.lang.String`)

### `linesChanged` (`int`)

### `owner` (`java.lang.String`)

### `prNumber` (`int`)

### `repo` (`java.lang.String`)

### `targetBranch` (`java.lang.String`)

## Constructors

### `public RepoChangeEntry(java.lang.String owner, java.lang.String repo, int prNumber, java.lang.String headSha, java.lang.String targetBranch, java.lang.String contributor, java.util.List<java.lang.String> changedPaths, int linesChanged)`

#### Parameters

- `owner` (`java.lang.String`)
- `repo` (`java.lang.String`)
- `prNumber` (`int`)
- `headSha` (`java.lang.String`)
- `targetBranch` (`java.lang.String`)
- `contributor` (`java.lang.String`)
- `changedPaths` (`java.util.List<java.lang.String>`)
- `linesChanged` (`int`)

## Methods

### `public java.util.List<java.lang.String> changedPaths()`

### `public java.lang.String contributor()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public java.lang.String headSha()`

### `public int linesChanged()`

### `public java.lang.String owner()`

### `public int prNumber()`

### `public java.lang.String repo()`

### `public java.lang.String targetBranch()`

### `public final java.lang.String toString()`
