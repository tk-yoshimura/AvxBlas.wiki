## Usage

```csharp
PixelShuffle3D.SpaceToChannel(uint n, uint ic, uint iw, uint ih, uint id, uint s, Array<T> xs, Array<T> yc);
PixelShuffle3D.ChannelToSpace(uint n, uint ic, uint iw, uint ih, uint id, uint s, Array<T> xc, Array<T> ys);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|processing count|||
|ic|uint|in channels|||
|iw|uint|in width|||
|ih|uint|in height|||
|id|uint|in depth|||
|s|uint|scale factor|||
|xs|Array|input|(n, id, ih, iw, ic)||
|yc|Array|output|(n, od, oh, ow, oc)|oc=ic * s^3, ow=iw / s, <br/>oh=ih / s, od=id / s, yc &ne; xs|
|xc|Array|input|(n, id, ih, iw, ic)||
|ys|Array|output|(n, od, oh, ow, oc)|oc=ic / s^3, ow=iw * s, <br/>oh=ih * s, od=id * s, ys &ne; xc|