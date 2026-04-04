# DataGatheringBinding

Class in [ExPresSXR.Experimentation.DataGathering](./expressxr.experimentation.datagathering.md)

Inherits from `System.Object`

## Summary


A class to represent a binding of a value from some GameObject's Component to be used by DataGatherer.

The values can be either return values of public functions or public members.
Using reflections these values will automatically be read when data is required to be exported.


```csharp
public class DataGatheringBinding
```

## Constructors

|Name|Description|
|:---|:---|
|[DataGatheringBinding()](./expressxr.experimentation.datagathering.datagatheringbinding..ctor-1.md)|Default Constructor. Sets the defaults, i.e. an empty binding.|
|[DataGatheringBinding(Component,string,string)](./expressxr.experimentation.datagathering.datagatheringbinding..ctor-2.md)|Creates a DataGatheringBinding that is already bound to the member specified by the component and name. The later must be a pretty name (i.e. as displayed in the menu, including the annotation for methods). If the name is invalid, it will be bound only to the GameObject but no value will be selected.|

## Methods

|Name|Description|
|:---|:---|
|[GetBindingDescription()](./expressxr.experimentation.datagathering.datagatheringbinding.getbindingdescription.md)|Returns a description of the binding, listing all important values.|
|[GetBindingValue()](./expressxr.experimentation.datagathering.datagatheringbinding.getbindingvalue.md)|Returns the value specified by the binding, creating and invoking the MemberInfo.|
|[GetBoundObjectDescription()](./expressxr.experimentation.datagathering.datagatheringbinding.getboundobjectdescription.md)|Returns a description of the bound object.|
|[IsBoundToMultiColumnValue()](./expressxr.experimentation.datagathering.datagatheringbinding.isboundtomulticolumnvalue.md)|Checks whether the current binding is bound to a multi-column member.|
|[ResetToDefaults()](./expressxr.experimentation.datagathering.datagatheringbinding.resettodefaults.md)|Resets the values of the binding (for internal purposes).|
|[UpdateMemberList()](./expressxr.experimentation.datagathering.datagatheringbinding.updatememberlist.md)|Updates the list of available members shown in the dropdown for the binding in the inspector.|
|[ValidateBinding()](./expressxr.experimentation.datagathering.datagatheringbinding.validatebinding.md)|Checks if the current binding is valid, meaning the class, component and MemberInfo are valid.|

## Properties

|Name|Description|
|:---|:---|
|[ExportColumnName](./expressxr.experimentation.datagathering.datagatheringbinding.exportcolumnname.md)|The header value for the column storing values of this binding.|
|[HeaderSeparator](./expressxr.experimentation.datagathering.datagatheringbinding.headerseparator.md)|Separator used for the header, will be controlled by the DataGatherer controlling this binding.|

