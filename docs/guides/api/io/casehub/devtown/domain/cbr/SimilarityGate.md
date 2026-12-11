# io.casehub.devtown.domain.cbr.SimilarityGate

**Package:** `io.casehub.devtown.domain.cbr`

**Kind:** `record`

## Fields

### `DISABLED` (`io.casehub.devtown.domain.cbr.SimilarityGate`)

### `minChangeSizeRatio` (`double`)

### `minModuleOverlap` (`int`)

### `requireSameRepo` (`boolean`)

## Record Components

### `minChangeSizeRatio` (`double`)

### `minModuleOverlap` (`int`)

### `requireSameRepo` (`boolean`)

## Constructors

### `public SimilarityGate(int minModuleOverlap, double minChangeSizeRatio, boolean requireSameRepo)`

#### Parameters

- `minModuleOverlap` (`int`)
- `minChangeSizeRatio` (`double`)
- `requireSameRepo` (`boolean`)

## Methods

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public double minChangeSizeRatio()`

### `public int minModuleOverlap()`

### `public boolean passes(io.casehub.devtown.domain.cbr.PrFeatureVector query, io.casehub.devtown.domain.cbr.PrFeatureVector candidate)`

#### Parameters

- `query` (`io.casehub.devtown.domain.cbr.PrFeatureVector`)
- `candidate` (`io.casehub.devtown.domain.cbr.PrFeatureVector`)

### `public boolean requireSameRepo()`

### `public final java.lang.String toString()`
