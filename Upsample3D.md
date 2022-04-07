## Usage

```csharp
Upsample3D.NeighborX2(uint n, uint c, 
                    uint iw, uint ih, uint id, 
                    Array<T> x, Array<T> y);
Upsample3D.LinearX2(uint n, uint c, 
                    uint iw, uint ih, uint id, 
                    Array<T> x, Array<T> y);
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
|x|Array|input|(n, id, ih, iw, ic)||
|y|Array|output|(n, od, oh, ow, oc)|ow = iw * 2, oh = ih * 2,<br/>od = id * 2, x &ne; y|