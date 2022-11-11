## Usage

```csharp
Permutate.SortWithKey(uint n, uint s, Array<T> k, Array<U> v, SortOrder order, SortNanMode nan_mode);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|key type|||
|U|int or long|value type||sizeof(T)=sizeof(U)|
|n|uint|batches|||
|s|uint|sorting counts|||
|k|Array|key input/output|(n, s)||
|v|Array|value input/output|(n, s)||
|order|SortOrder|||Ascending,Descending|
|nan_mode|SortNanMode|||MinimizeNaN,MaximizeNaN|