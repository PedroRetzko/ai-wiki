# BreakableModel

Class in [ExPresSXR.Minigames.TargetArea](./expressxr.minigames.targetarea.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Allows the visual destruction of an object by showing different models and/or using a material to change it's appearance.  
This system can be used for tearing down wall to reveal something or sculpting something from stone.  
Bear in mind that this is not about being physically accurate but rather about to revealing different versions of a model,
allowing you to break the model. This however requires you to make the model though.  

As a an example shader for breaking" the texture you can use the "Breakable Stone Shader" in ExPresS XR's shader folder.


```csharp
public class BreakableModel : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[OnDamage](./expressxr.minigames.targetarea.breakablemodel.ondamage.md)|Emitted with the current damage when damaged.|
|[OnFirstDamage](./expressxr.minigames.targetarea.breakablemodel.onfirstdamage.md)|Emitted when damaged the first time.|
|[OnLastDamage](./expressxr.minigames.targetarea.breakablemodel.onlastdamage.md)|Emitted when damaged the last time (i.e. destroyed).|

## Methods

|Name|Description|
|:---|:---|
|[DecreaseDamage()](./expressxr.minigames.targetarea.breakablemodel.decreasedamage.md)|Decreases the damage by one.|
|[DisableModelVisualsDelayed(float)](./expressxr.minigames.targetarea.breakablemodel.disablemodelvisualsdelayed.md)|Disables the visuals of all models after a given period of time.|
|[DisableVisuals()](./expressxr.minigames.targetarea.breakablemodel.disablevisuals.md)|Disables the visuals of all models.|
|[IncreaseDamage()](./expressxr.minigames.targetarea.breakablemodel.increasedamage.md)|Increases the damage by one.|
|[ResetDamage()](./expressxr.minigames.targetarea.breakablemodel.resetdamage.md)|Resets the damage.|

## Properties

|Name|Description|
|:---|:---|
|[CurrentDamage](./expressxr.minigames.targetarea.breakablemodel.currentdamage.md)|Current damage.|
|[MaxDamage](./expressxr.minigames.targetarea.breakablemodel.maxdamage.md)|Maximum possible damage. Make sure that the value can be reached with the your setup of TargetAreas.|

