# CsvUtility.EmptyCSVColumns(int,char)

Method in [CsvUtility](./expressxr.experimentation.datagathering.csvutility.md)

## Summary


Returns an CSV having 'num' empty columns using 'sepChar' as separator, i.e. 'num'-1 contains 'sepChar's.


```csharp
public static string EmptyCSVColumns(int numCols, char sepChar = DEFAULT_COLUMN_SEPARATOR);
```

## Parameters

|Name|Description|
|:---|:---|
|`int` numCols|The number of columns|
|`char` sepChar|Separator used. Default: DEFAULT_COLUMN_SEPARATOR = ';'.|

