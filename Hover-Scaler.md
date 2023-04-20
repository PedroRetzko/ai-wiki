# Hover Scaler


*class in ExPresSXR.Interaction / Extends MonoBehavior*  

## Description

**Deprecated: HoverScaler is deprecated as the behavior is implemented in the new Affordance System.**  


This Component scales an Interactable from it's initial scale when hovering over it. This gives a visual indication of which interactable is selected.


## Members

### Editor Properties
- `InteractorTypes reactsToInteractors`: Which interactor types trigger the scaling. Default Value: `InteractorTypes.Direct | InteractorTypes.Ray`.
- `InteractorTypes reactsToInteractors`: Factor that is applied when hovering, relative to the object's intial scale. Default Value: `1.0f`.
- `float scaleDuration`: How fast the scale changes in seconds. Default Value: `0.5f`.

## Enums
- `[Flags] InteractorTypes`: Flags for filtering which interactor types can trigger the scaling effect.
