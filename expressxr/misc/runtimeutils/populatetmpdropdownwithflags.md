# RuntimeUtils.PopulateTMPDropDownWithFlags(TMP_Dropdown,Type)

Method in [RuntimeUtils](./expressxr.misc.runtimeutils.md)

## Summary


Populates a  <code>TMPro.TMP_Dropdown</code>  with the names of a given  <code>System.Enum</code> .
Be careful as this will produce an entry for every combination, meaning 2^{Enum.Length} entries.


```csharp
public static void PopulateTMPDropDownWithFlags(TMP_Dropdown dropdown, Type enumType)
```

## Parameters

|Name|Description|
|:---|:---|
|`TMPro.TMP_Dropdown` dropdown|The Dropdown to be populated.|
|`System.Type` enumType|The Type of the Enum the Dropdown should be populated with.|

