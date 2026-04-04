# DataGatheringHelpers.GetMethodParameterValues(MethodInfo,char)

Method in [DataGatheringHelpers](./expressxr.experimentation.datagathering.datagatheringhelpers.md)

## Summary


Generates an array with the default values for all parameters
but inserts the separator character if possible.


```csharp
public static object[] GetMethodParameterValues(MethodInfo methodInfo, char sep)
```

## Parameters

|Name|Description|
|:---|:---|
|`System.Reflection.MethodInfo` methodInfo|MethodInfo for which the array should be generated.|
|`char` sep|Separator char that may be inserted in first place.|

## Returns

An array with the default values of the functions parameters.

