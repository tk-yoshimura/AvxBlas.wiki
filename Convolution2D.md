## Usage

```csharp
Convolution2D.Forward(uint n, uint ic, uint oc, uint iw, uint ih, uint kw, uint kh, 
                      PadMode padmode, 
                      Array<T> x, Array<T> w, Array<T> y);
Convolution2D.BackwardData(uint n, uint ic, uint oc, uint iw, uint ih, uint kw, uint kh, 
                      PadMode padmode, 
                      Array<T> dy, Array<T> w, Array<T> dx);
Convolution2D.BackwardFilter(uint n, uint ic, uint oc, uint iw, uint ih, uint kw, uint kh, 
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
|ih|uint|in height|||
|kw|uint|kernel width||odd number|
|kh|uint|kernel height||odd number|
|padmode|PadMode|padding mode||None,Zero,Edge|
|x/dx|Array|input/output|(n, ih, iw, ic)||
|y/dy|Array|output/input|(n, oh, ow, oc)|padmode=None: <br/>oh = ih-kh+1, ow = iw-kw+1<br/>padmode=Zero,Edge: <br/>oh = ih, ow = iw|
|w/dw|Array|input/output|(oc, kh, kw, ic)|y &ne; x,w, dx &ne; dy,w, dw &ne; x,dy|