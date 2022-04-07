## Usage

```csharp
Downsample2D.InterAreaX2(uint n, uint c, 
                         uint iw, uint ih, 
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
|x|Array|input|(n, ih, iw, ic)||
|y|Array|output|(n, oh, ow, oc)|ow = iw / 2, oh = ih / 2, x &ne; y|