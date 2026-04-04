# ColorSwitcher

Class in [ExPresSXR.Misc.ColorSwitching](./expressxr.misc.colorswitching.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Provides the option to switch materials of a renderer.

It is highly recommended to use a ColorAnimationSwitcher for more complex scenarios.


```csharp
public class ColorSwitcher : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[alternativeMaterial](./expressxr.misc.colorswitching.colorswitcher.alternativematerial.md)|The material that is replacing the material applied to the GameObject via Editor.|
|[requireAlternativeMaterialMatch](./expressxr.misc.colorswitching.colorswitcher.requirealternativematerialmatch.md)|When changing to the Alternative Material, the object's material must be the Original Material.|
|[requireOriginalMaterialMatch](./expressxr.misc.colorswitching.colorswitcher.requireoriginalmaterialmatch.md)|When changing to the Original Material, the object's material must be the Alternative Material.|
|[switchDuration](./expressxr.misc.colorswitching.colorswitcher.switchduration.md)|The duration the material is switched when calling the '...ForSwitchDuration' functions.|

## Methods

|Name|Description|
|:---|:---|
|[ActivateAlternativeMaterial()](./expressxr.misc.colorswitching.colorswitcher.activatealternativematerial.md)|Activates the alternative material instantaneous.|
|[ActivateAlternativeMaterialForASecond()](./expressxr.misc.colorswitching.colorswitcher.activatealternativematerialforasecond.md)|Activates the alternative material for a second switching back to the original.|
|[ActivateAlternativeMaterialForSwitchDuration()](./expressxr.misc.colorswitching.colorswitcher.activatealternativematerialforswitchduration.md)|Activates the alternative material for a duration switching back to the original.|
|[ActivateOriginalMaterial()](./expressxr.misc.colorswitching.colorswitcher.activateoriginalmaterial.md)|Activates the original material instantaneous.|
|[ActivateOriginalMaterialForASecond()](./expressxr.misc.colorswitching.colorswitcher.activateoriginalmaterialforasecond.md)|Activates the original material for a second switching back to the alternative.|
|[ActivateOriginalMaterialForSwitchDuration()](./expressxr.misc.colorswitching.colorswitcher.activateoriginalmaterialforswitchduration.md)|Activates the original material for a duration switching back to the alternative.|
|[ToggleMaterial()](./expressxr.misc.colorswitching.colorswitcher.togglematerial.md)|Toggles the material instantaneous.|
|[ToggleMaterialForASecond()](./expressxr.misc.colorswitching.colorswitcher.togglematerialforasecond.md)|Toggles the material for a second and toggles back afterwards.|
|[ToggleMaterialForSwitchDuration()](./expressxr.misc.colorswitching.colorswitcher.togglematerialforswitchduration.md)|Toggles the material for a duration and toggles back afterwards.|

