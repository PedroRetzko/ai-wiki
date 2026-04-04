# ExcavationArea.GetAvgColors(int,Action<AsyncGPUReadbackRequest>)

Method in [ExcavationArea](./expressxr.minigames.excavation.excavationarea.md)

## Summary


Returns the average color of the splatMap.
THIS IS INSANELY EXPENSIVE AS THE GPU AND CPU NEED TO SYNC! CALL SPARINGLY!!!


```csharp
public void GetAvgColors(int granularity, Action<AsyncGPUReadbackRequest> callback)
```

## Parameters

|Name|Description|
|:---|:---|
|`int` granularity|Granularity of the mipmap to be retrieved.|
|`System.Action<UnityEngine.Rendering.AsyncGPUReadbackRequest>` callback|Callback executed after retrieving the texture.|

## Returns

Average Color.

