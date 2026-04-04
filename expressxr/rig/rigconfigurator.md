# RigConfigurator

Class in [ExPresSXR.Rig](./expressxr.rig.md)

Inherits from `System.Object`

## Summary


Acts as a central location from which the player can teleport to other locations. This is especially useful if the other locations are far away or there is no line of sight, as regular teleports would not be possible in this case.

It provides functionality to hide/show certain objects when teleporting or the player is not present.  
You will usually want to add a PlayerDetector control `SetPlayerPresent()` with its Events. Otherwise the visibility of `_playerPresentVisible`and its children will not be affected.

The default prefab also allows teleportation at the MapPoint itself, indicated by the white are on the floor. 


```csharp
public static class RigConfigurator
```

## Methods

|Name|Description|
|:---|:---|
|[ApplyConfigData(ConfigData)](./expressxr.rig.rigconfigurator.applyconfigdata.md)|Applies both the interaction options and the movement preset to the rig.|
|[ApplyInteractionsOptions(ConfigData)](./expressxr.rig.rigconfigurator.applyinteractionsoptions.md)|Applies only the interaction options to the rig.|
|[ApplyMovementOptions(ConfigData)](./expressxr.rig.rigconfigurator.applymovementoptions.md)|Applies only the movement options to the rig.|
|[ApplyMovementOptionsHands(MovementOptions,HandControllerManager)](./expressxr.rig.rigconfigurator.applymovementoptionshands.md)|Applies the movement options on hand controllers.|
|[ApplyMovementOptionsLocomotionMediator(MovementOptions,LocomotionMediator)](./expressxr.rig.rigconfigurator.applymovementoptionslocomotionmediator.md)|Applies the movement options on the LocomotionMediator.|
|[ApplyMovementPreset(ConfigData)](./expressxr.rig.rigconfigurator.applymovementpreset.md)|Applies only the movement preset to the rig.|
|[ApplyPresetHands(MovementPreset,HandControllerManager)](./expressxr.rig.rigconfigurator.applypresethands.md)|Applies the movement preset on the hand controllers.|
|[ShouldApplyMovementPreset(MovementPreset,InputMethod)](./expressxr.rig.rigconfigurator.shouldapplymovementpreset.md)|Checks if the movement preset should be applied, based on the input method and the movement preset itself.|

