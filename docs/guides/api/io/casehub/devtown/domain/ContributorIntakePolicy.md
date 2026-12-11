# io.casehub.devtown.domain.ContributorIntakePolicy

**Package:** `io.casehub.devtown.domain`

**Kind:** `record`

## Fields

### `fastTrackMinObservations` (`int`)

### `fastTrackThreshold` (`double`)

### `rationale` (`java.lang.String`)

### `standardMinObservations` (`int`)

### `standardThreshold` (`double`)

## Record Components

### `fastTrackMinObservations` (`int`)

### `fastTrackThreshold` (`double`)

### `rationale` (`java.lang.String`)

### `standardMinObservations` (`int`)

### `standardThreshold` (`double`)

## Constructors

### `public ContributorIntakePolicy(double fastTrackThreshold, int fastTrackMinObservations, double standardThreshold, int standardMinObservations, java.lang.String rationale)`

#### Parameters

- `fastTrackThreshold` (`double`)
- `fastTrackMinObservations` (`int`)
- `standardThreshold` (`double`)
- `standardMinObservations` (`int`)
- `rationale` (`java.lang.String`)

## Methods

### `public io.casehub.devtown.domain.IntakeClassification classify(java.util.OptionalDouble score, int observations)`

#### Parameters

- `score` (`java.util.OptionalDouble`)
- `observations` (`int`)

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public int fastTrackMinObservations()`

### `public double fastTrackThreshold()`

### `public final int hashCode()`

### `public java.lang.String rationale()`

### `public int standardMinObservations()`

### `public double standardThreshold()`

### `public final java.lang.String toString()`
