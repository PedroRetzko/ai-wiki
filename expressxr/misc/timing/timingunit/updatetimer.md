# TimingUnit.UpdateTimer(float)

Method in [TimingUnit](./expressxr.misc.timing.timingunit.md)

## Summary


Updates the timer. Must be called in the (Fixed)Update function of your MonoBehavior to work.


```csharp
public void UpdateTimer(float deltaTime)
```

## Parameters

|Name|Description|
|:---|:---|
|`float` deltaTime|Delta to be used, allowing for custom delta values (i.e. different speed factors, ...) Use the Time.fixedDeltaTime in the FixedUpdate()-function for accurate measurements.|

