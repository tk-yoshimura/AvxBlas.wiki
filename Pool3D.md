## Usage

```csharp
Pool3D.MaxPooling(uint n, uint c, uint iw, uint ih, uint id, 
                  uint sx, uint sy, uint sz, uint kw, uint kh, uint kd,
                  Array<T> x, Array<T> y);
Pool3D.MaxUnpooling(uint n, uint c, uint iw, uint ih, uint id, 
                  uint sx, uint sy, uint sz, uint kw, uint kh, uint kd,
                  Array<T> x, Array<T> y, Array<T> dy, Array<T> dx);
Pool3D.AveragePooling(uint n, uint c, uint iw, uint ih, uint id, 
                  uint sx, uint sy, uint sz, uint kw, uint kh, uint kd,
                  Array<T> x, Array<T> y);
Pool3D.AverageUnpooling(uint n, uint c, uint iw, uint ih, uint id, 
                  uint sx, uint sy, uint sz, uint kw, uint kh, uint kd,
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
|id|uint|in depth|||
|sx|uint|stride x coord|||
|sy|uint|stride y coord|||
|sz|uint|stride z coord|||
|kw|uint|kernel width|||
|kh|uint|kernel height|||
|kd|uint|kernel depth|||
|x/dx|Array|input/output|(n, id, ih, iw, ic)|x &ne; y, dx &ne; dy|
|y/dy|Array|output/input|(n, od, oh, ow, oc)|o_ = floor((i_ - 1) / s_) + 1|

## Indexing

![PoolIndexing](https://github.com/tk-yoshimura/AvxBlas/wiki/figures/pool_indexing.svg)