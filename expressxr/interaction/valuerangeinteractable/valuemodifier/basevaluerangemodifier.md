# BaseValueRangeModifier<U, V>

Class in [ExPresSXR.Interaction.ValueRangeInteractable.ValueModifier](./expressxr.interaction.valuerangeinteractable.valuemodifier.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Implements the basic behavior of modifying a ValueRange and emitting a new event with this value.
All you need to do is to implement the `GetModifiedValue()` function and it connect the 
'ValueChanged(Single, Single)'-event of your interactable.


```csharp
public abstract class BaseValueRangeModifier<U, V> : MonoBehaviour
```

## Type Parameters

|Name|Description|
|:---|:---|
|U|Original value type of the ValueRangeInteractable.|
|V|Type to be returned.|

## Fields

|Name|Description|
|:---|:---|
|[OnNewValue](./expressxr.interaction.valuerangeinteractable.valuemodifier.basevaluerangemodifier.onnewvalue.md)|Event emitted with the modified value.|

## Methods

|Name|Description|
|:---|:---|
|[EmitModifiedValue(U,U)](./expressxr.interaction.valuerangeinteractable.valuemodifier.basevaluerangemodifier.emitmodifiedvalue.md)|Callback for the interactor events like OnValueChanged.|

