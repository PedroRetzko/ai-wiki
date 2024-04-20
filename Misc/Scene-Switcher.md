# Menu Manager

*class in ExPresSXR.Misc / Extends MonoBehavior*  
*Component added via Component Menu*

## Description

Allows to switch the scene in both the built version of the game and the Unity Editor. The switch can be done with and without fade. The later requires a reference to the ExPresS XR rig to perform the fade.

## Members

### Public Properties

- `bool _useFade`: (Readonly) If the scene should be switched with fade. A rig is required if switching with fade.

### Editor Properties

- `int _sceneIndex`: "The scene index to switch to. Must be added via the Build Settings. Default: 0
- `ExPresSXRRig _rig`: A reference to the rig. Will prevent interactions after exiting and required for fading out.
- `bool _findRigIfMissing`: If enabled will try to find the current ExPresSXRRig. As this operation is rather expensive, it is best to directly set the reference directly.

## Public Methods

- `void SwitchScene()`: Switch the scene as configured.