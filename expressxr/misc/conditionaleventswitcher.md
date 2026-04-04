# ConditionalEventSwitcher

Class in [ExPresSXR.Misc](./expressxr.misc.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Allows switching between two events based on a condition.


```csharp
public class ConditionalEventSwitcher : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[OnConditionChanged](./expressxr.misc.conditionaleventswitcher.onconditionchanged.md)|Emitted always with the value of `Condition`.|
|[OnConditionChangedNegated](./expressxr.misc.conditionaleventswitcher.onconditionchangednegated.md)|Emitted always with the NEGATED value of `Condition`.|
|[OnFalseEvent](./expressxr.misc.conditionaleventswitcher.onfalseevent.md)|Emitted if `Condition` is false.|
|[OnTrueEvent](./expressxr.misc.conditionaleventswitcher.ontrueevent.md)|Emitted if `Condition` is true.|

## Methods

|Name|Description|
|:---|:---|
|[InvokeConditionalEvent()](./expressxr.misc.conditionaleventswitcher.invokeconditionalevent.md)|Invokes the conditional events manually.|
|[ToggleConditional()](./expressxr.misc.conditionaleventswitcher.toggleconditional.md)|Toggles `Condition`.|

## Properties

|Name|Description|
|:---|:---|
|[AutoEmitWhenChanged](./expressxr.misc.conditionaleventswitcher.autoemitwhenchanged.md)|If enabled will automatically invoke the respective events when changing `Condition`.|
|[Condition](./expressxr.misc.conditionaleventswitcher.condition.md)|Condition to switch.|
|[Description](./expressxr.misc.conditionaleventswitcher.description.md)|A description of the condition. No further use.|

