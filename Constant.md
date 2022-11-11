## Usage

```csharp
Constant.___(uint n, Array<T> x, T c, Array<T> y);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|processing count|||
|x|Array|input|n||
|c|float or double|input value|||
|y|Array|output|n||

## Operations

|operation|type|formula|note|
|---|---|---|---|
|add|float, double|y=x+c||
|mul|float, double|y=x*c||
|lsub|float, double|y=x-c||
|rsub|float, double|y=c-x||
|ldiv|float, double|y=x/c||
|rdiv|float, double|y=c/x||
|pow|float, double|y=x^c||
|signed pow|float, double|y=sign(x)*abs(x)^c||
|minimum|float, double|y=minimum(x, c)||
|maximum|float, double|y=maximum(x, c)||
|clamp|float, double|y=clamp(x, cmin, cmax)||