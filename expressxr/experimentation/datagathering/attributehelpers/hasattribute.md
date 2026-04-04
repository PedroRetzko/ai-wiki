# AttributeHelpers.HasAttribute<T>(MemberInfo)

Method in [AttributeHelpers](./expressxr.experimentation.datagathering.attributehelpers.md)

## Summary


Checks if a MemberInfo is annotated with the given Attribute.


```csharp
public static bool HasAttribute<T>(MemberInfo memberInfo)
    where T : Attribute;
```

## Parameters

|Name|Description|
|:---|:---|
|`System.Reflection.MemberInfo` memberInfo|MemberInfo to be checked.|

## Type Parameters

|Name|Description|
|:---|:---|
|T|Attribute to be checked.|

## Returns

If the member has the Attribute.

