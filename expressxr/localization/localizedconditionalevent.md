# LocalizedConditionalEvent

Class in [ExPresSXR.Localization](./expressxr.localization.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Emits conditional events based on if the current locale matches the configured one or not.


```csharp
public class LocalizedConditionalEvent : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[OnLocaleCheckEvent](./expressxr.localization.localizedconditionalevent.onlocalecheckevent.md)|Event providing a bool representing if the locale matches.|
|[OnLocaleCheckNegatedEvent](./expressxr.localization.localizedconditionalevent.onlocalechecknegatedevent.md)|Event providing a bool representing if the locale DOES NOT match.|
|[OnLocaleMatchEvent](./expressxr.localization.localizedconditionalevent.onlocalematchevent.md)|Event emitted if the locale matches.|
|[OnLocaleMismatchEvent](./expressxr.localization.localizedconditionalevent.onlocalemismatchevent.md)|Event emitted if the locale DOES NOT match.|

## Methods

|Name|Description|
|:---|:---|
|[InvokeLocalizedEvent()](./expressxr.localization.localizedconditionalevent.invokelocalizedevent.md)|Checks if the locale matches and triggers the respective events.|

## Properties

|Name|Description|
|:---|:---|
|[Description](./expressxr.localization.localizedconditionalevent.description.md)|Description for the condition. No further use.|
|[Locale](./expressxr.localization.localizedconditionalevent.locale.md)|Locale identifier to match against. The identifiers can be found in the localization setting. Usually something like `en` or `en-GB`.|

