# io.casehub.devtown.domain.cbr.WeightedJaccardSimilarity

**Package:** `io.casehub.devtown.domain.cbr`

**Kind:** `class`

## Fields

### `weightChangeSize` (`double`)

### `weightContributor` (`double`)

### `weightFilePaths` (`double`)

### `weightLanguages` (`double`)

### `weightModules` (`double`)

## Constructors

### `public WeightedJaccardSimilarity(double weightFilePaths, double weightModules, double weightLanguages, double weightChangeSize, double weightContributor)`

#### Parameters

- `weightFilePaths` (`double`)
- `weightModules` (`double`)
- `weightLanguages` (`double`)
- `weightChangeSize` (`double`)
- `weightContributor` (`double`)

## Methods

### `private static double accumulate(double weight, double dimensionScore)`

#### Parameters

- `weight` (`double`)
- `dimensionScore` (`double`)

### `private static double activeWeight(double weight)`

#### Parameters

- `weight` (`double`)

### `static double changeSizeRatio(int a, int b)`

#### Parameters

- `a` (`int`)
- `b` (`int`)

### `public io.casehub.devtown.domain.cbr.SimilarityScore compute(io.casehub.devtown.domain.cbr.PrFeatureVector a, io.casehub.devtown.domain.cbr.PrFeatureVector b)`

#### Parameters

- `a` (`io.casehub.devtown.domain.cbr.PrFeatureVector`)
- `b` (`io.casehub.devtown.domain.cbr.PrFeatureVector`)

### `static double jaccard(java.util.Set<?> a, java.util.Set<?> b)`

#### Parameters

- `a` (`java.util.Set<?>`)
- `b` (`java.util.Set<?>`)
