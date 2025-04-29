# Game Options

*class in ExPresSXR.Misc.Options / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

An *example* implementation of options for the game stored via Unity's PlayerPrefs.  
This system is a very basic saving system rather used for configuration than saving the actual game.  
The values in this class are just for demonstration purposes that can be changed!  
The options consist of a static backend which can be manipulated using a component.  


If you want to add new options, you should:
- Add a new unique key to be stored (-> `Key Names & Constants`).
- Add a defaultValue to be able to reset the value via the components inspector (-> `Default Values`).
- Create a *static* getter and setter. (-> `Getters and Setters`).
- Expand the functions in `Basic Functionality`.

If you want to perform conditional events based on the value stored add them to to `GameOptionConditionals` enum and expand the function `bool GetValueOfConditional(GameOptionConditionals conditional)` with that enum entry.  
If you value is not a boolean you can of course convert either the variable or perform the conversion in the `GetValueOfConditional` function.  

If you want to use enum values, you'll need to convert the enum to int in order to save it (there is an example for this). For conditional events, you'll need to create your own component with an event per enum value.
