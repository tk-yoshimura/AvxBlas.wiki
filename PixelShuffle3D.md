## Usage

```csharp
PixelShuffle3D.SpaceToChannel(uint n, uint c, uint iw, uint ih, uint id, uint s, Array<T> xs, Array<T> yc);
PixelShuffle3D.ChannelToSpace(uint n, uint c, uint iw, uint ih, uint id, uint s, Array<T> xc, Array<T> ys);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|processing count|||
|c|uint|channels|||
|iw|uint|in width|||
|ih|uint|in height|||
|id|uint|in depth|||
|s|uint|scale factor|||
|xs|Array|input|(n, id, ih, iw, c)||
|yc|Array|output|(n, id / s, ih / s, iw / s, c * s^3)|y &ne; x|
|xc|Array|input|(n, ih, iw, c)||
|ys|Array|output|(n, id * s, ih * s, iw * s, c / s^3)|y &ne; x|