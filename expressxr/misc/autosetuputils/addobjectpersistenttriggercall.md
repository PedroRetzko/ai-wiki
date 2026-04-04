# AutoSetupUtils.AddObjectPersistentTriggerCall<T>(EventTrigger,EventTriggerType,UnityAction<UnityEngine.Object>,UnityEngine.Object,bool)

Method in [AutoSetupUtils](./expressxr.misc.autosetuputils.md)

## Summary


Helper function for creating a persistent trigger call with an Unity.Object parameter. 


```csharp
public static void AddObjectPersistentTriggerCall<T>(EventTrigger trigger, EventTriggerType triggerType, UnityAction<UnityEngine.Object> callback, UnityEngine.Object argument, bool requireNoListeners = true)
    where T : UnityEngine.Object
```

## Parameters

|Name|Description|
|:---|:---|
|`UnityEngine.EventSystems.EventTrigger` trigger|EventTrigger to modify.|
|`UnityEngine.EventSystems.EventTriggerType` triggerType|EventTriggerType to add the callback to.|
|`UnityEngine.Events.UnityAction<UnityEngine.Object>` callback|Void function call.|
|`UnityEngine.Object` argument|UnityEngine.Object passed as argument.|
|`bool` requireNoListeners|Will fail if there are already persistent listeners.|

