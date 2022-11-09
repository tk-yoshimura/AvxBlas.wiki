## Usage

```csharp
Aggregate.___(uint n, uint samples, uint stride, Array<T> x, Array<T> y);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|n|uint|processing count|||
|samples|uint|sampling count|||
|stride|uint|stride of x,y|||
|x|Array|input|(n, samples, stride)||
|y|Array|output|(n, stride)||

## Operations

|operation|type|formula|note|
|---|---|---|---|
|sum|float, double|y=&Sigma;_stride x||
|average|float, double|y=(&Sigma;_stride x)/samples||
|max|float, double|y=Max_stride x||
|min|float, double|y=Min_stride x||
|argmax|float,double/int|y=argmax_stride x||
|argmin|float,double/int|y=argmin_stride x||