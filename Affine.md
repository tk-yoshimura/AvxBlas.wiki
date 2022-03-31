## Usage

```csharp
Affine.Dotmul(uint na, uint nb, uint stride, Array<T> a, Array<T> b, Array<T> y);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|na|uint|processing count of a|||
|nb|uint|processing count of b|||
|stride|uint|stride of a,b|||
|a|Array|input|(na, stride)||
|b|Array|input|(nb, stride)||
|y|Array|output|(na, nb)|y &ne; a,b|

## Operations

|operation|type|formula|note|
|---|---|---|---|
|dotmul|float, double|y=&Sigma;_stride a_i b_i||