# io.casehub.devtown.domain.DeterministicUuid

**Package:** `io.casehub.devtown.domain`

**Kind:** `class`

## Fields

### `DNS_NAMESPACE` (`java.util.UUID`)

### `MERGE_DECISION_NS` (`java.util.UUID`)

## Constructors

### `private DeterministicUuid()`

## Methods

### `private static byte[] uuidToBytes(java.util.UUID uuid)`

#### Parameters

- `uuid` (`java.util.UUID`)

### `public static java.util.UUID v5(java.util.UUID namespace, java.lang.String name)`

#### Parameters

- `namespace` (`java.util.UUID`)
- `name` (`java.lang.String`)
