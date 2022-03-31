## Usage

```csharp
Initialize.Zeroset(uint n, Array<T> y);
Initialize.Zeroset(uint index, uint n, Array<T> y);
Initialize.Clear(uint n, T c, Array<T> y);
Initialize.Clear(uint index, uint n, T c, Array<T> y);
```

## Parameter

|parameter|type|note|shape|condition|
|---|---|---|---|---|
|T|float or double|type|||
|index|uint|processing offset, default=0|||
|n|uint|processing count|||
|c|float or double|filling value|||
|y|Array|output|index + n||

## Operations

|operation|type|formula|note|
|---|---|---|---|
|zeroset|float, double|y=0||
|clear|float, double|y=c||