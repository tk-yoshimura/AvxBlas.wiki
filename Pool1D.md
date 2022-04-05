## Usage

```csharp
Pool1D.MaxPooling(uint n, uint c, uint iw, 
                  uint sx, uint kw,
                  Array<T> x, Array<T> y);
Pool1D.MaxUnpooling(uint n, uint c, uint iw, 
                  uint sx, uint kw,
                  Array<T> x, Array<T> y, Array<T> dy, Array<T> dx);
Pool1D.AveragePooling(uint n, uint c, uint iw, 
                  uint sx, uint kw,
                  Array<T> x, Array<T> y);
Pool1D.AverageUnpooling(uint n, uint c, uint iw, 
                  uint sx, uint kw,
                  Array<T> dy, Array<T> dx);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|batches|||
|c|uint|channels|||
|iw|uint|in width|||
|sx|uint|stride x coord|||
|kw|uint|kernel width|||
|x/dx|Array|input/output|(n, iw, ic)|x &ne; y, dx &ne; dy|
|y/dy|Array|output/input|(n, ow, oc)|ow = floor((iw - 1) / sx) + 1|

## Indexing

![PoolIndexing](https://github.com/tk-yoshimura/AvxBlas/wiki/figures/pool_indexing.svg)