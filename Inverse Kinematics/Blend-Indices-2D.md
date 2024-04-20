# Blend Indices 2D

*helper class in ExPresSXR.Experimentation.EyeTracking.IKEyeDirections*  

## Description

Serializable class for controlling four blend shape indices form the directions in a 2D coordinate system (x, -x, y, -y).  

A BlendShape index < 0 will be ignored.

## Members

### Public Properties

- `int up = -1`: BlendShape index for the up eye direction. Right-click on the BlendShape and copy it's property-path to get it's idx.
- `int down = -1`: BlendShape index for the down eye direction. Right-click on the BlendShape and copy it's property-path to get it's idx.
- `int left = -1`: BlendShape index for the left eye direction. Right-click on the BlendShape and copy it's property-path to get it's idx.
- `int right= -1`: BlendShape index for the right eye direction. Right-click on the BlendShape and copy it's property-path to get it's idx.

### Public Methods

- `void SetWeightsWithVector(Vector3 weights, SkinnedMeshRenderer meshRenderer)`: Sets the BlendShape indices of the given SkinnedMeshRenderer according to the axis values of the weights vector (z axis will be ignored).
- `void SetBlendShapeWeightHorizontal(float axisValue, SkinnedMeshRenderer meshRenderer)`: Sets the horizonal BlendShape indices of the given SkinnedMeshRenderer according given weight.
- `void SetBlendShapeWeightHorizontal(float axisValue, SkinnedMeshRenderer meshRenderer)`: Sets the vertical BlendShape indices of the given SkinnedMeshRenderer according given weight.
- `SetBlendShapeWeightWithAxis(int posIdx, int negIdx, float axisValue, SkinnedMeshRenderer meshRenderer)`: Sets the weight of two blend shapes of a shared axis to given an axis value of a given SkinnedMeshRenderer. The axisValue is clamped be between `-1.0f` and `+1.0f` (which is then scaled between `0.0f - 100.0f` in their respective BlendShape). The absolute value of positive weight will be applied to the posIdx, negative to negIdx as their weights wile the other one is set to `0.0f`.