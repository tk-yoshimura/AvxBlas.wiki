## Usage

```csharp
Order.___(uint n, uint items, uint stride, Array<T> x, Array<T> y);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|processing count|||
|items|uint|reordering count|||
|stride|uint|stride of x,y|||
|x|Array|input|(n, items, stride)||
|y|Array|output|(n, items, stride)|y &ne; x|

## Operations

|operation|type|formula|note|
|---|---|---|---|