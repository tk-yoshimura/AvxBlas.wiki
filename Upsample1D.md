## Usage

```csharp
Upsample1D.NeighborX2(uint n, uint c, 
                    uint iw, 
                    Array<T> x, Array<T> y);
Upsample1D.LinearX2(uint n, uint c, 
                    uint iw, 
                    Array<T> x, Array<T> y);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|batches|||
|c|uint|channels|||
|iw|uint|in width|||
|x|Array|input|(n, iw, ic)||
|y|Array|output|(n, ow, oc)|ow = iw * 2, x &ne; y|