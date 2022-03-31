## Usage

```csharp
Elementwise.___(uint n, Array<T> x, Array<T> y);
Elementwise.___(uint n, Array<T> x1, Array<T> x2, Array<T> y);
Elementwise.___(uint n, Array<T> x1, Array<T> x2, Array<T> x3, Array<T> y);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|processing count|||
|x*|Array|input|n||
|y|Array|output|n||

## Operations

|operation|type|formula|note|
|---|---|---|---|
|add|float, double|y=x1+x2||
|abs|float, double|y=abs(x)||
|copy|float, double|y=x||