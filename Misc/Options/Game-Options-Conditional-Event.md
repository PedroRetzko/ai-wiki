# Audio Source Cancel Group

*class in ExPresSXR.Misc.Options / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Emits events based on values of the [GameOptions](Game-Options). Please refer to the there for more details.  
For debug purposes, the actual stored value can be overwritten. The debug value will not be used if the application is built.

## Members

### Public Properties

- `bool Condition`: Returns the used value for the condition.

### Editor Properties

- `GameOptions.GameOptionConditionals _conditional`: The GameOption referenced.
- `bool _emitOnStart`: If the value should be emitted on start.
- `bool _useDebugValue`: If the debug value below should be used in the editor instead of the actual value.
- `bool _debugValue`: Value used instead of the actual value if '_useDebugValue' is enabled.

### Public Methods

- `void InvokeConditionalEvent()`: Invokes the event based on the value stored in the GameOptions (or the debug value).

## Events

- `UnityEvent<bool> OnValueEvent`: Event invoked with the current condition.
- `UnityEvent<bool> OnNegatedValueEvent`: Event invoked with the current condition but negated.
- `UnityEvent OnTrueEvent`: Event invoked if the condition is true.
- `UnityEvent OnFalseEvent`: Event invoked if the condition is false.