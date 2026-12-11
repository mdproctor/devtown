# io.casehub.devtown.domain.ReviewFinding

**Package:** `io.casehub.devtown.domain`

**Kind:** `record`

## Fields

### `category` (`java.lang.String`)

### `confidence` (`double`)

### `filePath` (`java.lang.String`)

### `lineRange` (`io.casehub.devtown.domain.ReviewFinding.LineRange`)

### `message` (`java.lang.String`)

### `severity` (`io.casehub.devtown.domain.ReviewFinding.Severity`)

## Record Components

### `category` (`java.lang.String`)

### `confidence` (`double`)

### `filePath` (`java.lang.String`)

### `lineRange` (`io.casehub.devtown.domain.ReviewFinding.LineRange`)

### `message` (`java.lang.String`)

### `severity` (`io.casehub.devtown.domain.ReviewFinding.Severity`)

## Constructors

### `public ReviewFinding(io.casehub.devtown.domain.ReviewFinding.Severity severity, java.lang.String category, java.lang.String filePath, io.casehub.devtown.domain.ReviewFinding.LineRange lineRange, java.lang.String message, double confidence)`

#### Parameters

- `severity` (`io.casehub.devtown.domain.ReviewFinding.Severity`)
- `category` (`java.lang.String`)
- `filePath` (`java.lang.String`)
- `lineRange` (`io.casehub.devtown.domain.ReviewFinding.LineRange`)
- `message` (`java.lang.String`)
- `confidence` (`double`)

## Methods

### `public java.lang.String category()`

### `public double confidence()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public java.lang.String filePath()`

### `public final int hashCode()`

### `public io.casehub.devtown.domain.ReviewFinding.LineRange lineRange()`

### `public java.lang.String message()`

### `public io.casehub.devtown.domain.ReviewFinding.Severity severity()`

### `public final java.lang.String toString()`
