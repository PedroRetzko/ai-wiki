# AutoSetupUtils.AddPersistentTriggerCall(EventTrigger,EventTriggerType,UnityAction<bool>,bool,bool)

Method in [AutoSetupUtils](./expressxr.misc.autosetuputils.md)

## Summary


Helper function for creating a persistent trigger call with a bool parameter. 


```csharp
public static void AddPersistentTriggerCall(EventTrigger trigger, EventTriggerType triggerType, UnityAction<bool> callback, bool argument, bool requireNoListeners = true)
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.EventSystems.EventTrigger` trigger|EventTrigger to modify.|
|`UnityEngine.EventSystems.EventTriggerType` triggerType|EventTriggerType to add the callback to.|
|`UnityEngine.Events.UnityAction<bool>` callback|Bool function call.|
|`bool` argument|Bool passed as argument.|
|`bool` requireNoListeners|Will fail if there are already persistent listeners.|

