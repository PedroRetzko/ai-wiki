# Data Gathering

`ExPresS XR` provides an easy system for collecting and exporting data.

The Data Gatherer is a component to extract and save data in a Unity Scene.
All values that are specified in the Data Gatherer will be stored in a CSV-selicolon-formatted file which will be saved at the path and/or be send via http POST to a server.

The values are **separated by semicolosns(;)** because of the heavy use of commas in the `ToString()`-methods. It can be changed using the `Column Separator` property.

You will find a YouTube-video at regarding this topic [here](https://www.youtube.com/watch?v=IHNjMLe5WTA).

## Exporting Options

The Data Gatherer supports exports to the local filesystem and HTTP Posts.
Depending on the selection input field for the local and/or http path will be shown, allowing the input of the paths.

If the local filepath does not end with one of the following file extensions `.txt`, `.log` or `.csv`, the extension `.csv` will be added as per default. When used in editor the file will be saved at the specified path relative to the project location. Using the built version, the values will usually be stored in a subfolder of the AppData-Folder to ensure writing privilege. To open it hit Windows-Key + R, then enter %APPDATA%. And locate the folder named after like the application.

To test the print or export(only at runtime) values the corresponding button in the editor can be pressed.

## Triggers

The export can either be performed periodically, during fixed update and/or when an InputAction is performed.

Periodic exports will be performed when enabled and the export time is greater than zero.

The InputActions can added to the InputActionTrigger-Array similar to the InputActions to export but one with `ActionType.Button` must be selected.

## Exporting Values

The `DataGatherer` provides the possibility to export public variables(members) of any component, as return values of functions and the values of InputActions.

If `includeTimestamp` is checked an UNIX timestamp will be added as one of the first columns of the CSV.
If `includeUnityTime` is checked an the Unity Time (miliseconds since the app was started) will be added as one of the first columns of the CSV.
If `includeDeltaTime` is checked an Delta Time (miliseconds since the last update) will be added as one of the first columns of the CSV.

### Export Variables and Function Return Values

Adding new columns to be exported is handled via Drag&Drop similar to Unity's Event System:
When **+**-Button in the editor for the `dataBindings`-array is pressed, a new entry is generated where a column name and a GameObject can be specified.
Once a GameObject is given a public non-void method or public member can be be set. This value will be read or the method will be called every time a new CSV-line is exported.

Some special values of the `TutorialButtonQuiz` return multiple values. Selecting these values will automatically add all the correct column names.

Please note that only primitive, positional values (Position, Rotation) and Strings can be exported here.
Should other values be exported a function converting a value into a string can be created for that purpose.
This also applies for value from static fields that do not have a GameObject associated with them (e.g. `Application.version`).

Be careful when changing the components of your target objects as this might mess up the bindings. If you export the wrong values, simply remove and add the binding again.

```C#
class ExportWrapperComponent
{
	class MyObject myObject;
	
	public string getApplicationVersion() => Application.version;
	
	// the class "MyObject" exists and has a function "getExportValue()"
	public string getMyObjectExportValue() => myObject.getExportValue();
}
```

### Export Input Action Values

To export [InputActions](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/api/UnityEngine.InputSystem.InputAction.html) values the separate InputActionBinding-Property can be used, searching for the correct InputAction via the ObjectPicker(Circle with a dot).
Usually there two are separate values for an action (e.g. `Select` and `Select Value`). The non-value action will return a simple Boolean (true/false) if that action is performed while the second one will return a value (e.g. the grip strength).
All InputActions can be inspected at `Assets/Settings/Input Mappings/XRI Default Input Actions.inputactions`.
