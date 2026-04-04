# MapPoint

Class in [ExPresSXR.Movement](./expressxr.movement.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


A target for a MapPointManager-Setup().


```csharp
public class MapPoint : MonoBehaviour
```

## Methods

|Name|Description|
|:---|:---|
|[CreateNewTpOptionObject()](./expressxr.movement.mappoint.createnewtpoptionobject.md)|Creates the a new default TP-Option to teleport to at `Vector3.forward * _createdTpOptionRadius`. Make sure to configure it properly by setting a destination and rotating/moving it. Attention!: Only available in the editor.|
|[SetPlayerPresent(bool)](./expressxr.movement.mappoint.setplayerpresent.md)|(De-)activates the 'Player Present' GameObject.|
|[SetTeleportModeVisible(bool)](./expressxr.movement.mappoint.setteleportmodevisible.md)|Changes visibility of the 'Show In TP Mode' and 'Hide In TP Mode' GameObjects. Their state will be always inverse ('Show In TP Mode'.active = !'Hide In TP Mode'.active).|

