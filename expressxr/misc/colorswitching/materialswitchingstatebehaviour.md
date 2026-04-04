# MaterialSwitchingStateBehaviour

Class in [ExPresSXR.Misc.ColorSwitching](./expressxr.misc.colorswitching.md)

Inherits from `UnityEngine.StateMachineBehaviour`

## Summary


Represents a state behavior that can be added to s state in an animator to allow color switching.


```csharp
public class MaterialSwitchingStateBehaviour : StateMachineBehaviour
```

## Methods

|Name|Description|
|:---|:---|
|[OnStateEnter(Animator,AnimatorStateInfo,int)](./expressxr.misc.colorswitching.materialswitchingstatebehaviour.onstateenter.md)|Called when the state is entered. Tries to retrieve the `ColorAnimationSwitcher`-Component from the Animators GameObject and use it to change the material.|

## Properties

|Name|Description|
|:---|:---|
|[SwitchMaterial](./expressxr.misc.colorswitching.materialswitchingstatebehaviour.switchmaterial.md)|Material to switch to.|

