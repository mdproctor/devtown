# io.casehub.devtown.domain.IncidentFeedback

**Package:** `io.casehub.devtown.domain`

**Kind:** `record`

## Fields

### `caseId` (`java.util.UUID`)

### `description` (`java.lang.String`)

### `incidentId` (`java.lang.String`)

### `prNumber` (`int`)

### `repository` (`java.lang.String`)

### `reviewCapability` (`java.lang.String`)

### `severity` (`io.casehub.devtown.domain.IncidentSeverity`)

## Record Components

### `caseId` (`java.util.UUID`)

### `description` (`java.lang.String`)

### `incidentId` (`java.lang.String`)

### `prNumber` (`int`)

### `repository` (`java.lang.String`)

### `reviewCapability` (`java.lang.String`)

### `severity` (`io.casehub.devtown.domain.IncidentSeverity`)

## Constructors

### `public IncidentFeedback(java.lang.String repository, int prNumber, java.lang.String incidentId, io.casehub.devtown.domain.IncidentSeverity severity, java.lang.String description, java.lang.String reviewCapability, java.util.UUID caseId)`

#### Parameters

- `repository` (`java.lang.String`)
- `prNumber` (`int`)
- `incidentId` (`java.lang.String`)
- `severity` (`io.casehub.devtown.domain.IncidentSeverity`)
- `description` (`java.lang.String`)
- `reviewCapability` (`java.lang.String`)
- `caseId` (`java.util.UUID`)

## Methods

### `public java.util.UUID caseId()`

### `public java.lang.String description()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public java.lang.String incidentId()`

### `public int prNumber()`

### `public java.lang.String repository()`

### `public java.lang.String reviewCapability()`

### `public io.casehub.devtown.domain.IncidentSeverity severity()`

### `public final java.lang.String toString()`
