# RuntimeUtils.GetRandomArrayElement<T>(T[],float[])

Method in [RuntimeUtils](./expressxr.misc.runtimeutils.md)

## Summary


Return a random element from the first array given the probabilities for each object.
If probabilities is null, a linear distribution is used.


```csharp
public static T GetRandomArrayElement<T>(T[] objects, float[] probabilities = null)
```

## Parameters

|Name|Description|
|:---|:---|
|`T[]` objects|Objects to draw from.|
|`float[]` probabilities|Probabilities for each object.|

## Type Parameters

|Name|Description|
|:---|:---|
|T|Type of the object to draw.|

## Returns

A random object from the array.

