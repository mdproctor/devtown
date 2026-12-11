# io.casehub.devtown.domain.trust.TrustGatePreferenceKeys

**Package:** `io.casehub.devtown.domain.trust`

**Kind:** `class`

## Fields

### `MIN_OBLIGOR_TRUST` (`PreferenceKey<io.casehub.devtown.domain.preferences.DoublePreference>`)

Global trust floor for non-bootstrap agents. 0.0 = gate disabled.
Consumers must null-check the resolved value — absent YAML keys return null, not this default.

## Constructors

### `private TrustGatePreferenceKeys()`
