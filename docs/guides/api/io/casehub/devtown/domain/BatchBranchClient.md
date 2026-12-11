# io.casehub.devtown.domain.BatchBranchClient

**Package:** `io.casehub.devtown.domain`

**Kind:** `interface`

## Methods

### `public abstract io.casehub.devtown.domain.BatchBranchOutcome createBatchBranch(java.lang.String owner, java.lang.String repo, java.lang.String targetBranch, java.lang.String batchId, java.util.List<io.casehub.devtown.domain.PrRef> prs)`

#### Parameters

- `owner` (`java.lang.String`)
- `repo` (`java.lang.String`)
- `targetBranch` (`java.lang.String`)
- `batchId` (`java.lang.String`)
- `prs` (`java.util.List<io.casehub.devtown.domain.PrRef>`)

### `public abstract io.casehub.devtown.domain.BranchDeleteOutcome deleteBatchBranch(java.lang.String owner, java.lang.String repo, java.lang.String branchName)`

#### Parameters

- `owner` (`java.lang.String`)
- `repo` (`java.lang.String`)
- `branchName` (`java.lang.String`)
