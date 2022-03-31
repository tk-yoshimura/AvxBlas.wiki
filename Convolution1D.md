## Usage

```csharp
Convolution1D.Forward(uint n, uint ic, uint oc, uint iw, uint kw, 
                      PadMode padmode, 
                      Array<T> x, Array<T> w, Array<T> y);
Convolution1D.BackwardData(uint n, uint ic, uint oc, uint iw, uint kw, 
                      PadMode padmode, 
                      Array<T> dy, Array<T> w, Array<T> dx);
Convolution1D.BackwardFilter(uint n, uint ic, uint oc, uint iw, uint kw, 
                      PadMode padmode, 
                      Array<T> x, Array<T> dy, Array<T> dw);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|batches|||
|ic|uint|in channels|||
|oc|uint|out channels|||
|iw|uint|in width|||
|kw|uint|kernel width||odd number|
|padmode|PadMode|padding mode||None,Zero,Edge|
|x/dx|Array|input/output|(n, iw, ic)||
|y/dy|Array|output/input|(n, ow, oc)|padmode=None: ow = iw-kw+1 <br/> padmode=Zero,Edge: ow = iw|
|w/dw|Array|input/output|(oc, kw, ic)|y &ne; x,w, dx &ne; dy,w, dw &ne; x,dy|