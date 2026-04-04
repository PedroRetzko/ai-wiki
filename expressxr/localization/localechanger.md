# LocaleChanger

Class in [ExPresSXR.Localization](./expressxr.localization.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Allows switching between locales.
Initializes the LocalizationSystem if necessary.


```csharp
public class LocaleChanger : MonoBehaviour
```

## Fields

|Name|Description|
|:---|:---|
|[OnInitialized](./expressxr.localization.localechanger.oninitialized.md)|Emitted once the LocalizationSettings is initialized. The parameter is true if there were was more than one locale configured.|
|[OnLocaleChanged](./expressxr.localization.localechanger.onlocalechanged.md)|Event emitted when the locale changes. The parameters are: locale_idx, locale_name, locale_code|
|[OnLocaleNameChanged](./expressxr.localization.localechanger.onlocalenamechanged.md)|Event emitted when the locale changes. The parameters are: locale_name|

## Methods

|Name|Description|
|:---|:---|
|[CircleLocale(bool)](./expressxr.localization.localechanger.circlelocale.md)|Circles the locale by 1 either forward or backwards by increasing the locale index. The function handles rotation over the bounds of the array by starting at the other site. The order is determined by the order of enabled locales.|
|[FindLocaleIndex(string)](./expressxr.localization.localechanger.findlocaleindex-2.md)|Finds the index of the desired locale in the LocalizationSettings using its language code.|
|[FindLocaleIndex(Locale)](./expressxr.localization.localechanger.findlocaleindex-1.md)|Finds the index of the desired locale in the LocalizationSettings.|
|[SetLocale(int)](./expressxr.localization.localechanger.setlocale-3.md)|Sets the current locale using its index from the Localization Settings.|
|[SetLocale(string)](./expressxr.localization.localechanger.setlocale-2.md)|Sets the locale using its identifierCode, if it is available.|
|[SetLocale(Locale)](./expressxr.localization.localechanger.setlocale-1.md)|Sets the locale using a Locale object, if it is available.|

## Properties

|Name|Description|
|:---|:---|
|[CurrentLocaleIdx](./expressxr.localization.localechanger.currentlocaleidx.md)|Returns the index of the current selected locale or -1 if not initialized.|
|[Initialized](./expressxr.localization.localechanger.initialized.md)|If the language server was initialized, meaning locales are replaced and can be switched.|
|[NumLocales](./expressxr.localization.localechanger.numlocales.md)|Returns the number of available locale or -1 if not initialized.|

