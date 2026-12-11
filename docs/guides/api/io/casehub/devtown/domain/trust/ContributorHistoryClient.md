# io.casehub.devtown.domain.trust.ContributorHistoryClient

**Package:** `io.casehub.devtown.domain.trust`

**Kind:** `interface`

## Methods

### `public abstract io.casehub.devtown.domain.trust.ContributorHistorySnapshot fetchHistory(java.lang.String login, java.lang.String repo, java.time.Instant since)`

#### Parameters

- `login` (`java.lang.String`)
- `repo` (`java.lang.String`)
- `since` (`java.time.Instant`)

### `public abstract io.casehub.devtown.domain.trust.RepoMetadataSnapshot fetchRepoMetadata(java.lang.String owner, java.lang.String repo)`

#### Parameters

- `owner` (`java.lang.String`)
- `repo` (`java.lang.String`)
