## Usage

```csharp
Pool2D.MaxPooling(uint n, uint c, uint iw, uint ih, 
                  uint sx, uint sy, uint kw, uint kh,
                  Array<T> x, Array<T> y);
Pool2D.MaxUnpooling(uint n, uint c, uint iw, uint ih, 
                  uint sx, uint sy, uint kw, uint kh,
                  Array<T> x, Array<T> y, Array<T> dy, Array<T> dx);
Pool2D.AveragePooling(uint n, uint c, uint iw, uint ih, 
                  uint sx, uint sy, uint kw, uint kh,
                  Array<T> x, Array<T> y);
Pool2D.AverageUnpooling(uint n, uint c, uint iw, uint ih, 
                  uint sx, uint sy, uint kw, uint kh,
                  Array<T> dy, Array<T> dx);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|batches|||
|c|uint|channels|||
|iw|uint|in width|||
|ih|uint|in height|||
|sx|uint|stride x coord|||
|sy|uint|stride y coord|||
|kw|uint|kernel width|||
|kh|uint|kernel height|||
|x/dx|Array|input/output|(n, ih, iw, ic)|x &ne; y, dx &ne; dy|
|y/dy|Array|output/input|(n, oh, ow, oc)|ow = floor((iw - 1) / sx) + 1 <br/> oh = floor((ih - 1) / sy) + 1|

## Indexing

![PoolIndexing](https://github.com/tk-yoshimura/AvxBlas/wiki/figures/pool_indexing.svg)