# DataGatheringHelpers.ExtractComponentNumber(string,int)

Method in [DataGatheringHelpers](./expressxr.experimentation.datagathering.datagatheringhelpers.md)

## Summary


Separates the component number from the provided component name.
Returns the name without the number and returns the component number to the out parameter.


```csharp
public static string ExtractComponentNumber(string compFullName, out int compNumber)
```

## Parameters

|Name|Description|
|:---|:---|
|`string` compFullName|Component name to extract the component number from.|
|`int` compNumber|Value that will be filled with hte component number or 0 if not found.|

## Returns

Component name without the component number.

