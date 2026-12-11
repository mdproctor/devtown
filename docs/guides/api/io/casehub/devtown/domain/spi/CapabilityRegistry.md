# io.casehub.devtown.domain.spi.CapabilityRegistry

**Package:** `io.casehub.devtown.domain.spi`

**Kind:** `interface`

## Methods

### `public abstract java.util.Set<java.lang.String> capabilities()`

### `public default boolean isKnown(java.lang.String capability)`

#### Parameters

- `capability` (`java.lang.String`)

### `public abstract java.util.Optional<io.casehub.devtown.domain.RoutingPolicy> policy(java.lang.String capability)`

#### Parameters

- `capability` (`java.lang.String`)
