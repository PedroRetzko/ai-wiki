# AutoSetupUtils.AddPersistentTriggerCall(EventTrigger,EventTriggerType,UnityAction<float>,float,bool)

Method in [AutoSetupUtils](./expressxr.misc.autosetuputils.md)

## Summary


Helper function for creating a persistent trigger call with a float parameter. 


```csharp
public static void AddPersistentTriggerCall(EventTrigger trigger, EventTriggerType triggerType, UnityAction<float> callback, float argument, bool requireNoListeners = true)
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.EventSystems.EventTrigger` trigger|EventTrigger to modify.|
|`UnityEngine.EventSystems.EventTriggerType` triggerType|EventTriggerType to add the callback to.|
|`UnityEngine.Events.UnityAction<float>` callback|Float function call.|
|`float` argument|Float passed as argument.|
|`bool` requireNoListeners|Will fail if there are already persistent listeners.|

