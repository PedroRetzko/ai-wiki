# RuntimeUtils.RecursiveFindChild(Transform,string)

Method in [RuntimeUtils](./expressxr.misc.runtimeutils.md)

## Summary


Finds and returns the (first)  <code>UnityEngine.Transform</code>  of a child with the specified name.


```csharp
public static Transform RecursiveFindChild(Transform parent, string childName)
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.Transform` parent|The transform to find the child in.|
|`string` childName|The name of the GameObject to find.|

## Returns

Returns the first Transform of a GameObject having the specified name,
or  <code>null</code>  if there is none.

