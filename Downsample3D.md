## Usage

```csharp
Downsample3D.InterAreaX2(uint n, uint c, 
                         uint iw, uint ih, uint id, 
                         Array<T> x, Array<T> y);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|batches|||
|c|uint|channels|||
|iw|uint|in width||even number|
|ih|uint|in height||even number|
|id|uint|in depth||even number|
|x|Array|input|(n, id, ih, iw, ic)||
|y|Array|output|(n, od, oh, ow, oc)|ow = iw / 2, oh = ih / 2,<br/>od = id / 2, x &ne; y|