# DataGatherer.AddNewBinding(DataGatheringBinding)

Method in [DataGatherer](./expressxr.experimentation.datagathering.datagatherer.md)

## Summary


Adds a DataGatheringBinding to the end of the exported Data Bindings.
Use this function carefully as this rather expensive and it will not add a new column the header, if the file is already open.


```csharp
public void AddNewBinding(DataGatheringBinding binding)
```

## Parameters

|Name|Description|
|:---|:---|
|[ExPresSXR.Experimentation.DataGathering.DataGatheringBinding](./expressxr.experimentation.datagathering.datagatheringbinding.md) binding|The binding to add.|

