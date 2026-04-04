# GameOptionsConditionalElement

Class in [ExPresSXR.Misc.Options](./expressxr.misc.options.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


This component allows triggering events based on bool values stored in GameOptions.
In order to use the value, the value must be added to GameOptionConditionals and their value must be returned by GameOptions.GetValueOfConditional().


```csharp
public class GameOptionsConditionalElement : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[OnFalseEvent](./expressxr.misc.options.gameoptionsconditionalelement.onfalseevent.md)|Event invoked if the condition is false.|
|[OnNegatedValueEvent](./expressxr.misc.options.gameoptionsconditionalelement.onnegatedvalueevent.md)|Event invoked with the current condition but negated.|
|[OnTrueEvent](./expressxr.misc.options.gameoptionsconditionalelement.ontrueevent.md)|Event invoked if the condition is true.|
|[OnValueEvent](./expressxr.misc.options.gameoptionsconditionalelement.onvalueevent.md)|Event invoked with the current condition.|

## Methods

|Name|Description|
|:---|:---|
|[InvokeConditionalEvent()](./expressxr.misc.options.gameoptionsconditionalelement.invokeconditionalevent.md)|Invokes the event based on the value stored in the GameOptions (or the debug value).|

## Properties

|Name|Description|
|:---|:---|
|[Condition](./expressxr.misc.options.gameoptionsconditionalelement.condition.md)|Returns the used value for the condition.|

