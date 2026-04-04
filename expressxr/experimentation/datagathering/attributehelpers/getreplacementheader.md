# AttributeHelpers.GetReplacementHeader(MemberInfo,char)

Method in [AttributeHelpers](./expressxr.experimentation.datagathering.attributehelpers.md)

## Summary


Returns the header replacement of `memberInfo` if exist, separated by `sep`.


```csharp
public static string GetReplacementHeader(MemberInfo memberInfo, char sep = CsvUtility.DEFAULT_COLUMN_SEPARATOR)
```

## Parameters

|Name|Description|
|:---|:---|
|`System.Reflection.MemberInfo` memberInfo|MemeberInfo to retrieve the header replacement from.|
|`char` sep|Separator character to be used.|

## Returns

Returns the header replacement or an empty string.

