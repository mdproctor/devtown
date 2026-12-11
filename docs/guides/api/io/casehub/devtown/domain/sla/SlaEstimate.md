# io.casehub.devtown.domain.sla.SlaEstimate

**Package:** `io.casehub.devtown.domain.sla`

**Kind:** `record`

Per-capability `sampleCount` values may exceed the overall `sampleCount`.
Overall counts precedents with valid positive `completionTime` (end-to-end case duration).
Per-capability counts outcomes with valid non-negative `duration` (per-capability timing).
A precedent can have valid per-capability durations but null total completion time, or vice versa.

## Fields

### `capabilityBreakdown` (`java.util.Map<java.lang.String,io.casehub.devtown.domain.sla.DurationStats>`)

### `overall` (`io.casehub.devtown.domain.sla.DurationStats`)

## Record Components

### `capabilityBreakdown` (`java.util.Map<java.lang.String,io.casehub.devtown.domain.sla.DurationStats>`)

### `overall` (`io.casehub.devtown.domain.sla.DurationStats`)

## Constructors

### `public SlaEstimate(io.casehub.devtown.domain.sla.DurationStats overall, java.util.Map<java.lang.String,io.casehub.devtown.domain.sla.DurationStats> capabilityBreakdown)`

#### Parameters

- `overall` (`io.casehub.devtown.domain.sla.DurationStats`)
- `capabilityBreakdown` (`java.util.Map<java.lang.String,io.casehub.devtown.domain.sla.DurationStats>`)

## Methods

### `public java.util.Map<java.lang.String,io.casehub.devtown.domain.sla.DurationStats> capabilityBreakdown()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public io.casehub.devtown.domain.sla.DurationStats overall()`

### `public java.util.Map<java.lang.String,java.lang.Object> toContextMap()`

### `public final java.lang.String toString()`
