# AttributeHelpers.GetAttribute<T>(MemberInfo)

Method in [AttributeHelpers](./expressxr.experimentation.datagathering.attributehelpers.md)

## Summary


Retrieves an attribute from a MemberInfo if possible.


```csharp
public static T GetAttribute<T>(MemberInfo memberInfo)
    where T : Attribute
```

## Parameters

|Name|Description|
|:---|:---|
|`System.Reflection.MemberInfo` memberInfo|MemberInfo to retrieve the attribute from.|

## Type Parameters

|Name|Description|
|:---|:---|
|T|Attribute to be retrieved.|

## Returns

The attribute or null if not found.

