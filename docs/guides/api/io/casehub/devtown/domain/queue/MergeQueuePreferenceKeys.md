# io.casehub.devtown.domain.queue.MergeQueuePreferenceKeys

**Package:** `io.casehub.devtown.domain.queue`

**Kind:** `class`

## Fields

### `BATCH_RETENTION_DAYS` (`PreferenceKey<io.casehub.devtown.domain.preferences.IntPreference>`)

### `BISECTION_STRATEGY` (`PreferenceKey<io.casehub.devtown.domain.sla.StringPreference>`)

### `DECAY_RATE_PER_HOUR` (`PreferenceKey<io.casehub.devtown.domain.preferences.IntPreference>`)

### `DEFAULT_ADMISSION_TRUST_SCORE` (`PreferenceKey<io.casehub.devtown.domain.preferences.DoublePreference>`)

### `DEQUEUE_ON_UNLABEL` (`PreferenceKey<io.casehub.devtown.domain.preferences.BooleanPreference>`)

### `ENABLED` (`PreferenceKey<io.casehub.devtown.domain.preferences.BooleanPreference>`)

### `FAILURE_RATE_ALERT_MIN_BATCHES` (`PreferenceKey<io.casehub.devtown.domain.preferences.IntPreference>`)

### `FAILURE_RATE_ALERT_THRESHOLD` (`PreferenceKey<io.casehub.devtown.domain.preferences.DoublePreference>`)

### `FAILURE_RATE_WINDOW` (`PreferenceKey<io.casehub.devtown.domain.preferences.IntPreference>`)

### `MAX_BATCH_SIZE` (`PreferenceKey<io.casehub.devtown.domain.preferences.IntPreference>`)

### `MERGE_READY_LABEL` (`PreferenceKey<io.casehub.devtown.domain.sla.StringPreference>`)

### `MIN_BATCH_SIZE` (`PreferenceKey<io.casehub.devtown.domain.preferences.IntPreference>`)

### `SLA_CRITICAL` (`PreferenceKey<io.casehub.devtown.domain.sla.StringPreference>`)

### `SLA_HIGH` (`PreferenceKey<io.casehub.devtown.domain.sla.StringPreference>`)

### `SLA_NORMAL` (`PreferenceKey<io.casehub.devtown.domain.sla.StringPreference>`)

### `TARGET_BRANCH` (`PreferenceKey<io.casehub.devtown.domain.sla.StringPreference>`)

## Constructors

### `private MergeQueuePreferenceKeys()`

## Methods

### `public static PreferenceKey<io.casehub.devtown.domain.sla.StringPreference> slaKeyFor(io.casehub.devtown.domain.queue.PriorityLane lane)`

#### Parameters

- `lane` (`io.casehub.devtown.domain.queue.PriorityLane`)
