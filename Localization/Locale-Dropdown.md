# Localize Dropdown

*class in ExPresSXR.Localization / Extends MonoBehavior*  
*Component added via Component Menu*

## Description

Allows localizing the individual options of a dropdown.
Credits: [exe2be](https://discussions.unity.com/t/localizing-ui-dropdown-options/792432/14)

## Members

### Public Properties

- `List<LocalizedString> _options`: Localizations for the options of the dropdown to be localized.
- `int _selectedOptionIndex `: Current dropdown option selected. Default: 0
- `Locale _currentLocale`: Current locale selected. Default: `null`
- `TMP_Dropdown _dropdown`: Dropdown to be localized. If empty, will try to find it in its GameObject.