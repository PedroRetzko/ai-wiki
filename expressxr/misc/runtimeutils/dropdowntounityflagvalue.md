# RuntimeUtils.DropdownToUnityFlagValue<T>(int)

Method in [RuntimeUtils](./expressxr.misc.runtimeutils.md)

## Summary


Enforces Unity's Flags rules on an int from a Dropdown where 'Everything' = -1 
and not only 1's.


```csharp
public static T DropdownToUnityFlagValue<T>(int value)
    where T : Enum
```

## Parameters

|Name|Description|
|:---|:---|
|`int` value|The value to be converted to type T.|

## Returns

Returns the with a corrected value.

