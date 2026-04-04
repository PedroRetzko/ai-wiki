# AutoSetupUtils.AddStringPersistentTriggerCall(EventTrigger,EventTriggerType,UnityAction<string>,string,bool)

Method in [AutoSetupUtils](./expressxr.misc.autosetuputils.md)

## Summary


Helper function for creating a persistent trigger call with a string parameter. 


```csharp
public static void AddStringPersistentTriggerCall(EventTrigger trigger, EventTriggerType triggerType, UnityAction<string> callback, string argument, bool requireNoListeners = true)
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.EventSystems.EventTrigger` trigger|EventTrigger to modify.|
|`UnityEngine.EventSystems.EventTriggerType` triggerType|EventTriggerType to add the callback to.|
|`UnityEngine.Events.UnityAction<string>` callback|String function call.|
|`string` argument|String passed as argument.|
|`bool` requireNoListeners|Will fail if there are already persistent listeners.|

