## Usage

```csharp
Dense.Forward(uint n, uint inch, uint outch, Array<T> x, Array<T> w, Array<T> y);
Dense.BackwardData(uint n, uint inch, uint outch, Array<T> dy, Array<T> w, Array<T> dx);
Dense.BackwardFilter(uint n, uint inch, uint outch, Array<T> x, Array<T> dy, Array<T> dw);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|batches|||
|inch|uint|in channels|||
|outch|uint|out channels|||
|x/dx|Array|input/output|(n, inch)||
|y/dy|Array|output/input|(n, outch)||
|w/dw|Array|input/output|(outch, inch)||