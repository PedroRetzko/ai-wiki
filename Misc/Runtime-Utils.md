# Runtime Utils

*static class in ExPresSXR.Misc*  

## Description

A class with utility functions that are executable during runtime making the usable in the final build of the project.

## Members

### Static Methods

- `Transform RecursiveFindChild(Transform parent, string childName)`: Finds and returns the (first) Transform of a child with the specified name.
- `bool TryFindExPresSXRRigReference(out ExPresSXRRig rig)`: Finds the first ExPresSXRRig in the scene (if exists). Returns true if the rig was found and set to the out parameter and false otherwise.  
*Be aware* that the rig must be tagged as "Player"!  
This operation is expensive, call it sparingly and rather use direct References to the rig whenever possible!!
- `int PosMod(int a, int b)`: Helper class to calculate the positive modulo for integers. It differs from the remainder function (%) as it will return only positive values including zero.
- `float GetValue01Stepped(float value, int numSteps)`: Steps a value on a range between [0.0f, 1.0f] to the closest of even <param name="numSteps"> intervals including the borders 0.0f and 1.0f.  
If <param name="numSteps"> is less than 1, the value will only be clamped between 0.0f and 1.0f.
- `int GetWeightedRandomIdx(float[] probabilities)`: Returns a random weighted index provided by an array of probabilities that should add up to 1.0f.
- `T GetRandomArrayElement<T>(T[] objects, float[] probabilities = null)`: Return a random element from the first array given the probabilities for each object. If probabilities is null, a linear distribution is used.
- `T GetRandomArrayElement<T>(T[] objects, bool useWeighted, float[] probabilities = null)`: Return a random element from the first array given the probabilities for each object. If a linear or weighted distribution should be used, is decided by the useWeighted value.
- `T GetRandomArrayElementUnweighted<T>(T[] objects)`: Returns a random element from an array using linear distribution.
- `T GetRandomArrayElementWeighted<T>(T[] objects, float[] probabilities)`: Returns a random element from an array using weighted distribution.
- `void ChangeSceneWithFade(ExPresSXRRig rig, int sceneIdx, bool keepRig, Action sceneLoadedCallback)`: Changes a scene whilst the current rig is faded out. Supports 'DontDestroyOnLoad' if enabled on the rig. If no rig is provided or it does does not have a fade Rect the Scene will change instant.
- `void SwitchSceneAsync(int sceneIdx, Action callback)`: Switches the scene to the given index (if possible) and invokes a callback after completion.
- `void PopulateDropDownWithEnum(Dropdown dropdown, Type enumType)`: Populates a **Dropdown** with the names of a given Enum.
- `void PopulateTMPDropDownWithEnum(Dropdown dropdown, Type enumType)`: Populates a **TMP_Dropdown** with the names of a given Enum.
- `void PopulateTMPDropDownWithFlags(TMP_Dropdown dropdown, Type enumType)`: Populates a TMP_Dropdown with the names of a given Enum. Be careful as this will produce an entry for every combination, meaning 2^{Enum.Length} entries.
- `void PopulateTMPDropDownWithCustomValues(TMP_Dropdown dropdown, string[] stringOptions)`: Populates a <see cref="TMP_Dropdown"/> with the names proved by stringOptions.
- `T DropdownToUnityFlagValue<T>(int value) where T : Enum`: Enforces Unity's Flags rules on an int from a Dropdown where 'Everything' = -1 and not only 1's.
- `int UnityToDropdownFlagValue<T>(T value) where T : Enum`: Changes a Unity's Flags value to an int from a Dropdown where 'Everything' is the last entry in the list.