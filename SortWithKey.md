## Usage

```csharp
Permutate.SortWithKey(uint n, uint s, Array<T> k, Array<U> v, SortOrder order, SortNaNMode nan_mode);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|key type|||
|U|int or long|value type|||
|n|uint|batches|||
|s|uint|sorting counts|||
|y|Array|output|(n, s)||
|order|SortOrder|||Ascending,Descending|
|nan_mode|SortNaNMode|||MinimizeNaN,MaximizeNaN|