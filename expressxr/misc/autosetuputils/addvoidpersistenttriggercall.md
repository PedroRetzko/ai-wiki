# AutoSetupUtils.AddVoidPersistentTriggerCall(EventTrigger,EventTriggerType,UnityAction,bool)

Method in [AutoSetupUtils](./expressxr.misc.autosetuputils.md)

## Summary


Helper function for creating a persistent trigger call without parameters. 


```csharp
public static void AddVoidPersistentTriggerCall(EventTrigger trigger, EventTriggerType triggerType, UnityAction callback, bool requireNoListeners = true)
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.EventSystems.EventTrigger` trigger|EventTrigger to modify.|
|`UnityEngine.EventSystems.EventTriggerType` triggerType|EventTriggerType to add the callback to.|
|`UnityEngine.Events.UnityAction` callback|Void function call.|
|`bool` requireNoListeners|Will fail if there are already persistent listeners.|

