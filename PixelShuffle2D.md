## Usage

```csharp
PixelShuffle2D.SpaceToChannel(uint n, uint c, uint iw, uint ih, uint s, Array<T> xs, Array<T> yc);
PixelShuffle2D.ChannelToSpace(uint n, uint c, uint iw, uint ih, uint s, Array<T> xc, Array<T> ys);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|processing count|||
|c|uint|channels|||
|iw|uint|in width|||
|ih|uint|in height|||
|s|uint|scale factor|||
|xs|Array|input|(n, ih, iw, c)||
|yc|Array|output|(n, ih / s, iw / s, c * s^2)|y &ne; x|
|xc|Array|input|(n, ih, iw, c)||
|ys|Array|output|(n, ih * s, iw * s, c / s^2)|y &ne; x|