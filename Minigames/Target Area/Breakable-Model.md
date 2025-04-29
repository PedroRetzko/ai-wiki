# Breakable Model

*class in ExPresSXR.Minigames.TargetArea / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Allows the visual destruction of an object by showing different models and/or using a material to change it's appearance.  
This system can be used for tearing down wall to reveal something or sculpting something from stone.  
Bear in mind that this is not about being physically accurate but rather about to revealing different versions of a model, allowing you to break the model. This however requires you to make the model though.  

As a an example shader for breaking" the texture you can use the "Breakable Stone Shader" in ExPresS XR's shader folder.

## Members

### Editor Properties

- `bool _deactivateOnMaxDamage`: Automatically deactivates the GameObject upon reaching max damage. Default: `true`
- `GameObject[] _damageModels`: Models displayed for different stage of damaging (including fully in tact). Model damaging will be ignored if empty.
- `Renderer _damageRenderer`: Renderer providing the damage material. If none is set, texture damaging will be ignored.
- `string _shaderVariableName`: Variable name of the shader to be manipulated. Default: `DEFAULT_SHADER_VARIABLE_NAME`
- `float[] _shaderVariableValues`: Values to be shown per damage. If empty or values are missing, the values will be linear spaced on an interval between zero and one. If the last value is greater than one, all following values will be set to this value instead.

### Public Properties

- `int MaxDamage`: Maximum possible damage. Make sure that the value can be reached with the your setup of TargetAreas. Default: `3`
- `int CurrentDamage`: Current damage.

### Public Methods

- `void IncreaseDamage()`: Increases the damage by one.
- `void DecreaseDamage()`: DEcreases the damage by one.
- `void DisableModelVisualsDelayed(float delay)`: Disables the visuals of all models after a given period of time.
- `void void DisableVisuals()`: Disables the visuals of all models.

## Events

- `UnityEvent OnFirstDamage`: Emitted when damaged the first time.
- `UnityEvent OnLastDamage`: Emitted when damaged the last time (i.e. destroyed).
- `UnityEvent<int> OnDamage`: Emitted with the current damage when damaged.

## Constants

- `string DEFAULT_SHADER_VARIABLE_NAME = "_DamagePct"`: Assumed default variable name of the damage shader.