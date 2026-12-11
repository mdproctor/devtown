# io.casehub.devtown.domain.cbr.PrFeatureVector

**Package:** `io.casehub.devtown.domain.cbr`

**Kind:** `record`

## Fields

### `CONFIG_FILENAMES` (`java.util.Set<java.lang.String>`)

### `CONFIG_PATH_PATTERN` (`java.util.regex.Pattern`)

### `EXTENSION_TO_LANGUAGE` (`java.util.Map<java.lang.String,java.lang.String>`)

### `TEST_PATH_PATTERN` (`java.util.regex.Pattern`)

### `changedPaths` (`java.util.Set<java.lang.String>`)

### `contributor` (`java.lang.String`)

### `hasTests` (`boolean`)

### `languages` (`java.util.Set<java.lang.String>`)

### `linesChanged` (`int`)

### `modules` (`java.util.Set<java.lang.String>`)

### `prNumber` (`int`)

### `repo` (`java.lang.String`)

### `touchedConfigs` (`boolean`)

## Record Components

### `changedPaths` (`java.util.Set<java.lang.String>`)

### `contributor` (`java.lang.String`)

### `hasTests` (`boolean`)

### `languages` (`java.util.Set<java.lang.String>`)

### `linesChanged` (`int`)

### `modules` (`java.util.Set<java.lang.String>`)

### `prNumber` (`int`)

### `repo` (`java.lang.String`)

### `touchedConfigs` (`boolean`)

## Constructors

### `public PrFeatureVector(java.lang.String repo, int prNumber, java.lang.String contributor, int linesChanged, java.util.Set<java.lang.String> changedPaths, java.util.Set<java.lang.String> modules, java.util.Set<java.lang.String> languages, boolean hasTests, boolean touchedConfigs)`

#### Parameters

- `repo` (`java.lang.String`)
- `prNumber` (`int`)
- `contributor` (`java.lang.String`)
- `linesChanged` (`int`)
- `changedPaths` (`java.util.Set<java.lang.String>`)
- `modules` (`java.util.Set<java.lang.String>`)
- `languages` (`java.util.Set<java.lang.String>`)
- `hasTests` (`boolean`)
- `touchedConfigs` (`boolean`)

## Methods

### `public java.util.Set<java.lang.String> changedPaths()`

### `public java.lang.String contributor()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `private static java.lang.String extractExtension(java.lang.String path)`

#### Parameters

- `path` (`java.lang.String`)

### `private static java.util.Set<java.lang.String> extractLanguages(java.util.List<java.lang.String> paths)`

#### Parameters

- `paths` (`java.util.List<java.lang.String>`)

### `public static io.casehub.devtown.domain.cbr.PrFeatureVector from(java.lang.String repo, int prNumber, java.lang.String contributor, int linesChanged, java.util.List<java.lang.String> changedPaths)`

#### Parameters

- `repo` (`java.lang.String`)
- `prNumber` (`int`)
- `contributor` (`java.lang.String`)
- `linesChanged` (`int`)
- `changedPaths` (`java.util.List<java.lang.String>`)

### `public static io.casehub.devtown.domain.cbr.PrFeatureVector fromAttributes(java.util.Map<java.lang.String,java.lang.String> attrs)`

#### Parameters

- `attrs` (`java.util.Map<java.lang.String,java.lang.String>`)

### `private static java.util.Set<java.lang.String> fromJsonArray(java.lang.String json)`

#### Parameters

- `json` (`java.lang.String`)

### `public boolean hasTests()`

### `public final int hashCode()`

### `private static boolean isConfig(java.lang.String path)`

#### Parameters

- `path` (`java.lang.String`)

### `public java.util.Set<java.lang.String> languages()`

### `public int linesChanged()`

### `public java.util.Set<java.lang.String> modules()`

### `public int prNumber()`

### `public java.lang.String repo()`

### `public java.util.Map<java.lang.String,java.lang.String> toAttributes()`

### `private static java.lang.String toJsonArray(java.util.Set<java.lang.String> values)`

#### Parameters

- `values` (`java.util.Set<java.lang.String>`)

### `public final java.lang.String toString()`

### `public boolean touchedConfigs()`
