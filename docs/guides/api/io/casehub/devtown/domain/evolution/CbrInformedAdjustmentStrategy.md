# io.casehub.devtown.domain.evolution.CbrInformedAdjustmentStrategy

**Package:** `io.casehub.devtown.domain.evolution`

**Kind:** `class`

## Fields

### `fallback` (`io.casehub.devtown.domain.evolution.ProportionalAdjustmentStrategy`)

### `healthGapTolerance` (`double`)

### `minPrecedents` (`int`)

### `outcomeQuery` (`io.casehub.devtown.domain.evolution.OutcomeQuery`)

## Constructors

### `public CbrInformedAdjustmentStrategy(io.casehub.devtown.domain.evolution.ProportionalAdjustmentStrategy fallback, io.casehub.devtown.domain.evolution.OutcomeQuery outcomeQuery, int minPrecedents, double healthGapTolerance)`

#### Parameters

- `fallback` (`io.casehub.devtown.domain.evolution.ProportionalAdjustmentStrategy`)
- `outcomeQuery` (`io.casehub.devtown.domain.evolution.OutcomeQuery`)
- `minPrecedents` (`int`)
- `healthGapTolerance` (`double`)

## Methods

### `public io.casehub.devtown.domain.evolution.AdjustmentResult compute(java.lang.String parameter, double currentValue, double healthScore, double targetHealth, io.casehub.devtown.domain.evolution.AdjustmentBounds bounds, java.lang.String category, java.util.UUID caseId)`

#### Parameters

- `parameter` (`java.lang.String`)
- `currentValue` (`double`)
- `healthScore` (`double`)
- `targetHealth` (`double`)
- `bounds` (`io.casehub.devtown.domain.evolution.AdjustmentBounds`)
- `category` (`java.lang.String`)
- `caseId` (`java.util.UUID`)
