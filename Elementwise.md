## Usage

```csharp
Elementwise.___(uint n, Array<T> x, Array<T> y);
Elementwise.___(uint n, Array<T> x1, Array<T> x2, Array<T> y);
Elementwise.___(uint n, Array<T> x1, Array<T> x2, Array<T> x3, Array<T> y);
Elementwise.___(uint n, Array<T>[] xs, Array<T> y);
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
|copy|float, double|y=x||
|add|float, double|y=x1+x2||
|sub|float, double|y=x1-x2||
|mul|float, double|y=x1*x2||
|div|float, double|y=x1/x2||
|abs|float, double|y=abs(x)||
|sign|float, double|y=sign(x)||
|neg|float, double|y=-x||
|rcp|float, double|y=1/x||
|sin|float, double|y=sin(x)||
|cos|float, double|y=cos(x)||
|tan|float, double|y=tan(x)||
|sinh|float, double|y=sinh(x)||
|cosh|float, double|y=cosh(x)||
|tanh|float, double|y=tanh(x)||
|arcsin|float, double|y=arcsin(x)||
|arccos|float, double|y=arccos(x)||
|arctan|float, double|y=arctan(x)||
|arctan2|float, double|y=arctan2(x1, x2)||
|floor|float, double|y=floor(x)||
|ceil|float, double|y=ceil(x)||
|round|float, double|y=round(x)||
|exp|float, double|y=exp(x)||
|pow2|float, double|y=pow(2, x)||
|log|float, double|y=log(x)||
|log2|float, double|y=log2(x)||
|square|float, double|y=x^2||
|sqrt|float, double|y=x^(1/2)||
|signed sqrt|float, double|y=sign(x)*abs(x)^(1/2)||
|cube|float, double|y=x^3||
|cbrt|float, double|y=x^(1/3)||
|pow|float, double|y=pow(x1, x2)||
|signed pow|float, double|y=sign(x1)*pow(abs(x1), x2)||
|sigmoid|float, double|y=1/(1+exp(-x))||
|softplus|float, double|y=log(1+exp(x))||
|relu|float, double|y=max(0, x)||
|relu grad|float, double|y=if x2 > 0 then x1 else 0||
|minimum|float, double|y=min(x1, x2), y=min(x1, x2, ...)||
|maximum|float, double|y=max(x1, x2), y=max(x1, x2, ...)||
|clamp|float, double|y=min(max(x1, x2), x3)||
|lerp|float, double|y=x1*x3+x2*(1-x3)||
|sum|float, double|y=sum(x1, x2, ...)||
|prod|float, double|y=prod(x1, x2, ...)||
|nan as zero|float, double|y=if isnan(x) then 0 else x||