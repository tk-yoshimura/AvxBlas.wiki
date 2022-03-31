## Usage

```csharp
Convolution3D.Forward(uint n, uint ic, uint oc, uint iw, uint ih, uint id, uint kw, uint kh, uint kd, 
                      PadMode padmode, 
                      Array<T> x, Array<T> w, Array<T> y);
Convolution3D.BackwardData(uint n, uint ic, uint oc, uint iw, uint ih, uint id, uint kw, uint kh, uint kd, 
                      PadMode padmode, 
                      Array<T> dy, Array<T> w, Array<T> dx);
Convolution3D.BackwardFilter(uint n, uint ic, uint oc, uint iw, uint ih, uint id, uint kw, uint kh, uint kd, 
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
|id|uint|in depth|||
|kw|uint|kernel width||odd number|
|kh|uint|kernel height||odd number|
|kd|uint|kernel depth||odd number|
|padmode|PadMode|padding mode||None,Zero,Edge|
|x/dx|Array|input/output|(n, id, ih, iw, ic)||
|y/dy|Array|output/input|(n, od, oh, ow, oc)|padmode=None: <br/>o_ = i_-k_+1<br/>padmode=Zero,Edge:<br/>o_ = i_|
|w/dw|Array|input/output|(oc, kd, kh, kw, ic)|y &ne; x,w, dx &ne; dy,w,  <br/>dw &ne; x,dy|