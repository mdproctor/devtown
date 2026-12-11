# io.casehub.devtown.domain.FailurePolicy

**Package:** `io.casehub.devtown.domain`

**Kind:** `record`

## Fields

### `humanEscalationSla` (`java.time.Duration`)

### `reducedInputSchema` (`java.lang.String`)

### `scopeReductionAllowed` (`boolean`)

## Record Components

### `humanEscalationSla` (`java.time.Duration`)

### `reducedInputSchema` (`java.lang.String`)

### `scopeReductionAllowed` (`boolean`)

## Constructors

### `public FailurePolicy(boolean scopeReductionAllowed, java.lang.String reducedInputSchema, java.time.Duration humanEscalationSla)`

#### Parameters

- `scopeReductionAllowed` (`boolean`)
- `reducedInputSchema` (`java.lang.String`)
- `humanEscalationSla` (`java.time.Duration`)

## Methods

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public java.time.Duration humanEscalationSla()`

### `public java.lang.String reducedInputSchema()`

### `public boolean scopeReductionAllowed()`

### `public final java.lang.String toString()`
