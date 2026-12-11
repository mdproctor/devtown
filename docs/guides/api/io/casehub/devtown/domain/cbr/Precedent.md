# io.casehub.devtown.domain.cbr.Precedent

**Package:** `io.casehub.devtown.domain.cbr`

**Kind:** `record`

## Fields

### `capabilityOutcomes` (`java.util.Map<java.lang.String,io.casehub.devtown.domain.cbr.CapabilityOutcome>`)

### `caseId` (`java.util.UUID`)

### `completionTime` (`java.time.Duration`)

### `outcome` (`java.lang.String`)

### `similarity` (`io.casehub.devtown.domain.cbr.SimilarityScore`)

### `vector` (`io.casehub.devtown.domain.cbr.PrFeatureVector`)

## Record Components

### `capabilityOutcomes` (`java.util.Map<java.lang.String,io.casehub.devtown.domain.cbr.CapabilityOutcome>`)

### `caseId` (`java.util.UUID`)

### `completionTime` (`java.time.Duration`)

### `outcome` (`java.lang.String`)

### `similarity` (`io.casehub.devtown.domain.cbr.SimilarityScore`)

### `vector` (`io.casehub.devtown.domain.cbr.PrFeatureVector`)

## Constructors

### `public Precedent(java.util.UUID caseId, io.casehub.devtown.domain.cbr.SimilarityScore similarity, io.casehub.devtown.domain.cbr.PrFeatureVector vector, java.lang.String outcome, java.util.Map<java.lang.String,io.casehub.devtown.domain.cbr.CapabilityOutcome> capabilityOutcomes, java.time.Duration completionTime)`

#### Parameters

- `caseId` (`java.util.UUID`)
- `similarity` (`io.casehub.devtown.domain.cbr.SimilarityScore`)
- `vector` (`io.casehub.devtown.domain.cbr.PrFeatureVector`)
- `outcome` (`java.lang.String`)
- `capabilityOutcomes` (`java.util.Map<java.lang.String,io.casehub.devtown.domain.cbr.CapabilityOutcome>`)
- `completionTime` (`java.time.Duration`)

## Methods

### `public java.util.Map<java.lang.String,io.casehub.devtown.domain.cbr.CapabilityOutcome> capabilityOutcomes()`

### `public java.util.UUID caseId()`

### `public java.time.Duration completionTime()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public java.lang.String outcome()`

### `public io.casehub.devtown.domain.cbr.SimilarityScore similarity()`

### `public final java.lang.String toString()`

### `public io.casehub.devtown.domain.cbr.PrFeatureVector vector()`
