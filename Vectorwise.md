## Usage

```csharp
Vectorwise.___(uint n, uint stride, Array<T> x, Array<T> y);
Vectorwise.___(uint n, uint stride, Array<T> v, Array<T> y);
Vectorwise.___(uint n, uint stride, Array<T> x, Array<T> v, Array<T> y);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|processing count|||
|stride|uint|stride of x,y|||
|x|Array|input|(n, stride)||
|v|Array|input|stride||
|y|Array|output|(n, stride)|y &ne; v|

## Operations

|operation|type|formula|note|
|---|---|---|---|
|add|float, double|y=x+v||
|fill|float, double|y=v||
|softmax|float, double|y=softmax(x)||