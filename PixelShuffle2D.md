## Usage

```csharp
PixelShuffle2D.SpaceToChannel(uint n, uint ic, uint iw, uint ih, uint s, Array<T> xs, Array<T> yc);
PixelShuffle2D.ChannelToSpace(uint n, uint ic, uint iw, uint ih, uint s, Array<T> xc, Array<T> ys);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|processing count|||
|ic|uint|in channels|||
|iw|uint|in width|||
|ih|uint|in height|||
|s|uint|scale factor|||
|xs|Array|input|(n, ih, iw, ic)||
|yc|Array|output|(n, oh, ow, oc)|oc=ic * s^2, ow=iw / s, <br/>oh=ih / s, yc &ne; xs|
|xc|Array|input|(n, ih, iw, ic)||
|ys|Array|output|(n, oh, ow, oc)|oc=ic / s^2, ow=iw * s, <br/>oh=ih * s, ys &ne; xc|