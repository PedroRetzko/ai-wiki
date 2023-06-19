# Target Area Triggerer

*class in ExPresSXR.Interaction / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Triggers [[Target Area]]s that are set as target and tracks the progress of triggering all targets.  
Should be attached to the GameObject holding the Collider that is used as a trigger.

## Members

### Editor Properties

- `TargetArea[] targets`: The TargetAreas that are required to be completed.

### Public Properties

- `bool completed`: (Readonly) The number of targets to be completed.

## Events

- `OnTargetAreaActionPerformed: If an action was performed on a valid TargetArea.
- `OnSingleTargetCompleted`: If a single TargetArea was completed but not all.
- `OnSingleTargetCompleted`: If a all TargetAreas were completed.