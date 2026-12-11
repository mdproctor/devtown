# io.casehub.devtown.domain.IntakeClassification

**Package:** `io.casehub.devtown.domain`

**Kind:** `record`

## Fields

### `classificationReason` (`java.lang.String`)

### `lane` (`io.casehub.devtown.domain.IntakeLane`)

### `observationCount` (`int`)

### `trustScore` (`double`)

## Record Components

### `classificationReason` (`java.lang.String`)

### `lane` (`io.casehub.devtown.domain.IntakeLane`)

### `observationCount` (`int`)

### `trustScore` (`double`)

## Constructors

### `public IntakeClassification(io.casehub.devtown.domain.IntakeLane lane, double trustScore, int observationCount, java.lang.String classificationReason)`

#### Parameters

- `lane` (`io.casehub.devtown.domain.IntakeLane`)
- `trustScore` (`double`)
- `observationCount` (`int`)
- `classificationReason` (`java.lang.String`)

## Methods

### `public java.lang.String classificationReason()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public io.casehub.devtown.domain.IntakeLane lane()`

### `public int observationCount()`

### `public final java.lang.String toString()`

### `public double trustScore()`
