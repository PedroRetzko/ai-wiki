# AutoSetupUtils.AddIntPersistentTriggerCall(EventTrigger,EventTriggerType,UnityAction<int>,int,bool)

Method in [AutoSetupUtils](./expressxr.misc.autosetuputils.md)

## Summary


Helper function for creating a persistent trigger call with a int parameter. 


```csharp
public static void AddIntPersistentTriggerCall(EventTrigger trigger, EventTriggerType triggerType, UnityAction<int> callback, int argument, bool requireNoListeners = true)
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.EventSystems.EventTrigger` trigger|EventTrigger to modify.|
|`UnityEngine.EventSystems.EventTriggerType` triggerType|EventTriggerType to add the callback to.|
|`UnityEngine.Events.UnityAction<int>` callback|Int function call.|
|`int` argument|Int passed as argument.|
|`bool` requireNoListeners|Will fail if there are already persistent listeners.|

