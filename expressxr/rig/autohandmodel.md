# AutoHandModel

Class in [ExPresSXR.Rig](./expressxr.rig.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


The Auto Hand Model detects and displays the currently used controller as well as providing an optional animated hand model.
It is used to represent the hand/controller of the XR Rig.  

There are in total four versions, two for for the for each hand, one having collisions and one doesn't.


```csharp
public class AutoHandModel : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[_controllerCharacteristics](./expressxr.rig.autohandmodel._controllercharacteristics.md)|Characteristics of the controller to search for, which is used to get the correct controller for the correct hand.|
|[_controllerModels](./expressxr.rig.autohandmodel._controllermodels.md)|A list of models from which the correct model for the used controller when is chosen `HandModelMode` is set to `Controller` or `Both`.  If no model was found for the controller a generic model will be shown.|
|[_handModel](./expressxr.rig.autohandmodel._handmodel.md)|The model that is displayed and animated when `HandModelMode` is set to `Hand` or `Both`.|
|[customModel](./expressxr.rig.autohandmodel.custommodel.md)|A custom model that is shown when `HandModelMode` is set to `Custom`.|
|[OnModelsLoaded](./expressxr.rig.autohandmodel.onmodelsloaded.md)|Emitted when the auto hand models were loaded, meaning a controller was detected.|

## Methods

|Name|Description|
|:---|:---|
|[SetHandPointing(bool)](./expressxr.rig.autohandmodel.sethandpointing.md)|Sets the hand pointing pose enabled/disabled, if possible.|

## Properties

|Name|Description|
|:---|:---|
|[CollisionsCurrentlyEnabled](./expressxr.rig.autohandmodel.collisionscurrentlyenabled.md)|Temporary en-/disables collisions if `_modelCollisionsEnabled` is true. Will be controlled by the HandController. To disable collisions completely use `_modelCollisionsEnabled` instead.|
|[CurrentAttach](./expressxr.rig.autohandmodel.currentattach.md)|The current attach transform provided by the current model.|
|[HandModelMode](./expressxr.rig.autohandmodel.handmodelmode.md)|Determines which model is displayed.|
|[ModelCollisionsEnabled](./expressxr.rig.autohandmodel.modelcollisionsenabled.md)|Completely disables collisions with the hand/controller models during runtime. Overwrites the functionality of `_collisionsEnabled`.|

