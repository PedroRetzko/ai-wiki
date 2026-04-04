# DataGatheringBinding(Component,string,string)

Constructor in [DataGatheringBinding](./expressxr.experimentation.datagathering.datagatheringbinding.md)

## Summary


Creates a DataGatheringBinding that is already bound to the member specified by the component and name.
The later must be a pretty name (i.e. as displayed in the menu, including the annotation for methods).
If the name is invalid, it will be bound only to the GameObject but no value will be selected.


```csharp
public DataGatheringBinding(Component targetComponent, string valueName, string exportColumnName = "")
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.Component` targetComponent|Component(and Object) to be bound.|
|`string` valueName|Name of the member to bind to.|
|`string` exportColumnName|Name of the export column.|

