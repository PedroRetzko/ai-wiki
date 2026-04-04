# HeadGazeReticle

Class in [ExPresSXR.UI](./expressxr.ui.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


A visual indicator that is to hint interactions without controllers of the Head Gaze XR Rig.
The indicator is a circle with another lighter colored circle on top that fills up.
It get's disabled when no interaction opportunity was found.


```csharp
public class HeadGazeReticle : MonoBehaviour
```

## Methods

|Name|Description|
|:---|:---|
|[HideHint()](./expressxr.ui.headgazereticle.hidehint.md)|Hides the reticle by setting the `TrHide` trigger in the animator.|
|[ShowHint()](./expressxr.ui.headgazereticle.showhint.md)|Shows the reticle by setting the `TrShow` trigger in the animator.|

## Properties

|Name|Description|
|:---|:---|
|[HintDuration](./expressxr.ui.headgazereticle.hintduration.md)|Duration of the interaction hint, will be normalized using `_showHintAnimationDuration` to ensure the correct duration.|

