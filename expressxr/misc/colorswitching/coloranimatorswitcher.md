# ColorAnimatorSwitcher

Class in [ExPresSXR.Misc.ColorSwitching](./expressxr.misc.colorswitching.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Uses an Animator to switch between colors.
The logic for switching is implemented inside the AnimationController of the assigned Animator.
For this each state must have a `MaterialSwitchingStateBehaviour` assigned with the desired material.


```csharp
public class ColorAnimatorSwitcher : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[TRIGGER_PREFIX](./expressxr.misc.colorswitching.coloranimatorswitcher.trigger_prefix.md)|Prefix assumed when changing colors via indices.|

## Methods

|Name|Description|
|:---|:---|
|[ChangeColorWithBool(string,bool)](./expressxr.misc.colorswitching.coloranimatorswitcher.changecolorwithbool.md)|Sets a bool to change the color.|
|[ChangeColorWithFloat(string,float)](./expressxr.misc.colorswitching.coloranimatorswitcher.changecolorwithfloat.md)|Sets a float to change the color.|
|[ChangeColorWithTrigger(int)](./expressxr.misc.colorswitching.coloranimatorswitcher.changecolorwithtrigger-1.md)|Sets a trigger to change the color, adding the prefix `TRIGGER_PREFIX`.|
|[ChangeColorWithTrigger(string)](./expressxr.misc.colorswitching.coloranimatorswitcher.changecolorwithtrigger-2.md)|Sets a trigger to change the color.|
|[ChangeToMaterial(Material)](./expressxr.misc.colorswitching.coloranimatorswitcher.changetomaterial.md)|Changes to the specified material.|

