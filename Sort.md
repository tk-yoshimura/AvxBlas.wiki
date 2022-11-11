## Usage

```csharp
Permutate.Sort(uint n, uint s, Array<T> y, SortOrder order, SortNanMode nan_mode);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|batches|||
|s|uint|sorting counts|||
|y|Array|input/output|(n, s)||
|order|SortOrder|||Ascending,Descending|
|nan_mode|SortNanMode|||MinimizeNaN,MaximizeNaN|