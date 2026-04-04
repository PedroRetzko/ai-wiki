# MovementMenuData

Class in [ChangeMovementMenu](./expressxr.misc.changemovementmenu.md)

Inherits from `System.Object`

## Summary


A helper class holding all references to ui elements of the `ChangeMovementMenu` and controlling their values.


```csharp
public class MovementMenuData
```

## Fields

|Name|Description|
|:---|:---|
|[CancelTeleportToggle](./expressxr.misc.changemovementmenu.movementmenudata.cancelteleporttoggle.md)|Toggle to enabled/disable cancelling teleports.|
|[ChooseTeleportForwardToggle](./expressxr.misc.changemovementmenu.movementmenudata.chooseteleportforwardtoggle.md)|Toggle to enabled/disable choosing the forward direction when teleport.|
|[ClimbTeleportToggle](./expressxr.misc.changemovementmenu.movementmenudata.climbteleporttoggle.md)|Toggle to enabled/disable teleport skipping during climbing.|
|[ClimbToggle](./expressxr.misc.changemovementmenu.movementmenudata.climbtoggle.md)|Toggle to enabled/disable climbing.|
|[FarAnchorControlToggle](./expressxr.misc.changemovementmenu.movementmenudata.faranchorcontroltoggle.md)|Toggle to enabled/disable far anchor control.|
|[FarInteractionToggle](./expressxr.misc.changemovementmenu.movementmenudata.farinteractiontoggle.md)|Toggle to enabled/disable far interaction.|
|[FarPullCloserToggle](./expressxr.misc.changemovementmenu.movementmenudata.farpullclosertoggle.md)|Toggle to enabled/disable far pull closer.|
|[FarUiToggle](./expressxr.misc.changemovementmenu.movementmenudata.faruitoggle.md)|Toggle to enabled/disable far ui interaction.|
|[GravityToggle](./expressxr.misc.changemovementmenu.movementmenudata.gravitytoggle.md)|Toggle to enabled/disable gravity.|
|[HandModelDropdown](./expressxr.misc.changemovementmenu.movementmenudata.handmodeldropdown.md)|Dropdowns to change the hand model mode.|
|[HeadCollisionIndicatorToggle](./expressxr.misc.changemovementmenu.movementmenudata.headcollisionindicatortoggle.md)|Toggle to enabled/disable the head collision indicator.|
|[HeadCollisionPushbackToggle](./expressxr.misc.changemovementmenu.movementmenudata.headcollisionpushbacktoggle.md)|Toggle to enabled/disable head collision pushback.|
|[InputMethodDropdown](./expressxr.misc.changemovementmenu.movementmenudata.inputmethoddropdown.md)|Dropdowns to change the input method.|
|[JumpToggle](./expressxr.misc.changemovementmenu.movementmenudata.jumptoggle.md)|Toggle to enabled/disable jumping.|
|[MovementPresetDropdown](./expressxr.misc.changemovementmenu.movementmenudata.movementpresetdropdown.md)|Dropdowns to change the movement preset.|
|[NearInteractionToggle](./expressxr.misc.changemovementmenu.movementmenudata.nearinteractiontoggle.md)|Toggle to enabled/disable near interaction.|
|[PokeInteractionToggle](./expressxr.misc.changemovementmenu.movementmenudata.pokeinteractiontoggle.md)|Toggle to enabled/disable poke interaction.|
|[PokePointOnHoverToggle](./expressxr.misc.changemovementmenu.movementmenudata.pokepointonhovertoggle.md)|Toggle to enabled/disable poke hand pose pointing on hover.|
|[PokeUiToggle](./expressxr.misc.changemovementmenu.movementmenudata.pokeuitoggle.md)|Toggle to enabled/disable poke ui interaction.|
|[TeleportWhileGrabbingToggle](./expressxr.misc.changemovementmenu.movementmenudata.teleportwhilegrabbingtoggle.md)|Toggle to enabled/disable teleporting while grabbing objects with the same hand.|
|[UiScrollingToggle](./expressxr.misc.changemovementmenu.movementmenudata.uiscrollingtoggle.md)|Toggle to enabled/disable turn prevention during ui scrolling.|

## Methods

|Name|Description|
|:---|:---|
|[AddRigListeners(ExPresSXRRig)](./expressxr.misc.changemovementmenu.movementmenudata.addriglisteners.md)|Connects change value events with the rig.|
|[FindMissing(Transform)](./expressxr.misc.changemovementmenu.movementmenudata.findmissing.md)|Tries to find missing ui references based on the given transform.|
|[LoadValuesFromRig(ExPresSXRRig)](./expressxr.misc.changemovementmenu.movementmenudata.loadvaluesfromrig.md)|Loads the config of the given rig and sets the values in the ui.|
|[PopulateDropdowns()](./expressxr.misc.changemovementmenu.movementmenudata.populatedropdowns.md)|Populates the dropdowns with the values of the enums.|
|[SetupMenu(Transform,ExPresSXRRig,bool)](./expressxr.misc.changemovementmenu.movementmenudata.setupmenu.md)|Completely sets up the references and connects them to the rig.|

