# TargetAreaTriggerer

Class in [ExPresSXR.Minigames.TargetArea](./expressxr.minigames.targetarea.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Triggers a `TargetArea` that are set as target and tracks the progress of triggering all targets.
Should be attached to the GameObject holding the Collider that is used as a trigger.


```csharp
public class TargetAreaTriggerer : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[OnAllTargetsCompleted](./expressxr.minigames.targetarea.targetareatriggerer.onalltargetscompleted.md)|If a all TargetAreas were completed.|
|[OnSingleTargetCompleted](./expressxr.minigames.targetarea.targetareatriggerer.onsingletargetcompleted.md)|If a single TargetArea was completed but not all.|
|[OnTargetAreaActionPerformed](./expressxr.minigames.targetarea.targetareatriggerer.ontargetareaactionperformed.md)|If an action was performed on a valid TargetArea.|

## Methods

|Name|Description|
|:---|:---|
|[SetupTargets()](./expressxr.minigames.targetarea.targetareatriggerer.setuptargets.md)|Connects this to the TagetAreas in _targets.|

## Properties

|Name|Description|
|:---|:---|
|[NumTargets](./expressxr.minigames.targetarea.targetareatriggerer.numtargets.md)|How many targets are available/required for this TargetAreaTriggerer.|
|[Targets](./expressxr.minigames.targetarea.targetareatriggerer.targets.md)|The TargetAreas that are required to be completed.|

