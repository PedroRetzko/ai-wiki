# HandControllerManager

Class in [ExPresSXR.Rig](./expressxr.rig.md)

Inherits from [`ControllerInputActionManagerBase`](./expressxr.rig.controllerinputactionmanagerbase.md)

## Summary


A manager for the different interaction components a hand.
This includes managing teleport, hand visuals and poke interaction.


```csharp
public class HandControllerManager : ControllerInputActionManagerBase
```

## Properties

|Name|Description|
|:---|:---|
|[AfterGrabCollisionsDisabled](./expressxr.rig.handcontrollermanager.aftergrabcollisionsdisabled.md)|Duration in seconds for which the hand collisions are disabled after grabbing an object to allow it to be thrown. If set to `0.0f` hand model collisions will be turned on immediately.|
|[ChooseTeleportForwardEnabled](./expressxr.rig.handcontrollermanager.chooseteleportforwardenabled.md)|Whether or not the forwards direction after teleporting can be chosen when rotating the joystick. The TeleportationAreas must have `matchDirectionalInput` enabled for it to work.|
|[ExternallyControlled](./expressxr.rig.handcontrollermanager.externallycontrolled.md)|Used to disable certain fields in the editor when controlled by a rig. Hidden in the editor!|
|[FarAnchorControlEnabled](./expressxr.rig.handcontrollermanager.faranchorcontrolenabled.md)|Whether or not ray anchor control (i.e. using the joystick to rotate/move the grabbed objects) is enabled.|
|[FarInteractionEnabled](./expressxr.rig.handcontrollermanager.farinteractionenabled.md)|Whether or not far (and/or ray) interaction is enabled.|
|[FarPullCloserEnabled](./expressxr.rig.handcontrollermanager.farpullcloserenabled.md)|Whether pulling (and pushing) an object closer during far interaction is enabled.|
|[FarUiInteractionEnabled](./expressxr.rig.handcontrollermanager.faruiinteractionenabled.md)|Whether or not the ray can also interact with UI.|
|[HandModelCollisions](./expressxr.rig.handcontrollermanager.handmodelcollisions.md)|Whether or not the hand models have collisions to push objects. They are disabled when hovering an object. Does not affect collisions when teleporting, these are always disabled. Change the TeleportInteractors AutoHandModel to the one with collision to enable them.|
|[NearInteractionEnabled](./expressxr.rig.handcontrollermanager.nearinteractionenabled.md)|Whether or not near interaction is enabled.|
|[PokeInteractionEnabled](./expressxr.rig.handcontrollermanager.pokeinteractionenabled.md)|Whether or not poke interaction is enabled.|
|[PokePointOnHover](./expressxr.rig.handcontrollermanager.pokepointonhover.md)|If the auto hand should automatically switch to a pointing pose when hovering interactables.|
|[PokeShowReticle](./expressxr.rig.handcontrollermanager.pokeshowreticle.md)|Whether or not the poke reticle (i.e. all Renderer-Components in the children of the PokeInteractor) is shown.|
|[PokeUiInteractionEnabled](./expressxr.rig.handcontrollermanager.pokeuiinteractionenabled.md)|Whether or not poking can be used with UI.|
|[TeleportCancelEnabled](./expressxr.rig.handcontrollermanager.teleportcancelenabled.md)|Whether or not teleportation can be canceled with the configured InputAction (usually the Grab-Input).|
|[TeleportInvalidReticle](./expressxr.rig.handcontrollermanager.teleportinvalidreticle.md)|Reticle for invalid teleports.|
|[TeleportValidReticle](./expressxr.rig.handcontrollermanager.teleportvalidreticle.md)|Reticle for valid teleports.|

