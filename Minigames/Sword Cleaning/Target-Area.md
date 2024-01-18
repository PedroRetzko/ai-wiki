# Target Area

*class in ExPresSXR.Interaction / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

An area that need to registers [[Components/TargetAreaTrigger]]s.

## Members

### Editor Properties

- `int _actionsToComplete`: How many times the triggerer must enter and exit for the target to be completed. Default = 1.
- `Collider targetCollider`: The collider used to detect collisions.

### Public Properties

- `bool completed`: If the number of actions were performed and the target is completed, not registering any more actions.

## Events

- `OnActionPerformed: If an action was performed (whilst the target has not been completed).
- `OnCompleted`: If an action completes the target.