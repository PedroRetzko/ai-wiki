# RuntimeUtils

Class in [ExPresSXR.Misc](./expressxr.misc.md)

Inherits from `System.Object`

## Summary


A helper class to use at runtime.


```csharp
public static class RuntimeUtils
```

## Enums

|Name|Description|
|:---|:---|
|[RoundType](./expressxr.misc.runtimeutils.roundtype.md)|How the a value can be rounded.|

## Methods

|Name|Description|
|:---|:---|
|[ChangeSceneWithFade(ExPresSXRRig,int,bool,Action)](./expressxr.misc.runtimeutils.changescenewithfade.md)|Changes a scene whilst the current rig is faded out. Supports 'DontDestroyOnLoad' if enabled on the rig. If no rig is provided or it does does not have a fade Rect the Scene will change instant.|
|[DropdownToUnityFlagValue<T>(int)](./expressxr.misc.runtimeutils.dropdowntounityflagvalue.md)|Enforces Unity's Flags rules on an int from a Dropdown where 'Everything' = -1  and not only 1's.|
|[GetRandomArrayElement<T>(T[],bool,float[])](./expressxr.misc.runtimeutils.getrandomarrayelement-2.md)|Return a random element from the first array given the probabilities for each object. If a linear or weighted distribution should be used, is decided by the useWeighted value.|
|[GetRandomArrayElement<T>(T[],float[])](./expressxr.misc.runtimeutils.getrandomarrayelement-1.md)|Return a random element from the first array given the probabilities for each object. If probabilities is null, a linear distribution is used.|
|[GetRandomArrayElementUnweighted<T>(T[])](./expressxr.misc.runtimeutils.getrandomarrayelementunweighted.md)|Returns a random element from an array using linear distribution.|
|[GetRandomArrayElementWeighted<T>(T[],float[])](./expressxr.misc.runtimeutils.getrandomarrayelementweighted.md)|Returns a random element from an array using weighted distribution.|
|[GetValue01Stepped(float,int,RoundType)](./expressxr.misc.runtimeutils.getvalue01stepped.md)|Steps a value on a range between [0.0f, 1.0f] to the closest of even `numSteps` intervals  including the borders 0.0f and 1.0f. If `numSteps` is less than 1, the value will only be clamped between 0.0f and 1.0f.|
|[GetWeightedRandomIdx(float[])](./expressxr.misc.runtimeutils.getweightedrandomidx.md)|Returns a random weighted index provided by an array of probabilities that should add up to 1.0f.|
|[IsCloseUpHandInteractor(IXRInteractor,bool)](./expressxr.misc.runtimeutils.iscloseuphandinteractor.md)|Checks if an interactor is capable of close-up interactions usually done with a hand like grabbing or poking. Has an optional option for NearFarInteractors, checking if it is currently selecting 'near'. This does not work for hovering.|
|[PopulateDropDownWithEnum(Dropdown,Type)](./expressxr.misc.runtimeutils.populatedropdownwithenum.md)|Populates a  <code>UnityEngine.UI.Dropdown</code>  with the names of a given  <code>System.Enum</code> .|
|[PopulateTMPDropDownWithCustomValues(TMP_Dropdown,string[])](./expressxr.misc.runtimeutils.populatetmpdropdownwithcustomvalues.md)|Populates a  <code>TMPro.TMP_Dropdown</code>  with the names proved by stringOptions.|
|[PopulateTMPDropDownWithEnum(TMP_Dropdown,Type)](./expressxr.misc.runtimeutils.populatetmpdropdownwithenum.md)|Populates a  <code>TMPro.TMP_Dropdown</code>  with the names of a given  <code>System.Enum</code> .|
|[PopulateTMPDropDownWithFlags(TMP_Dropdown,Type)](./expressxr.misc.runtimeutils.populatetmpdropdownwithflags.md)|Populates a  <code>TMPro.TMP_Dropdown</code>  with the names of a given  <code>System.Enum</code> . Be careful as this will produce an entry for every combination, meaning 2^{Enum.Length} entries.|
|[PosMod(int,int)](./expressxr.misc.runtimeutils.posmod.md)|Helper class to calculate the positive modulo for integers. It differs from the remainder function (%) as it will return only positive values including zero.|
|[RecursiveFindChild(Transform,string)](./expressxr.misc.runtimeutils.recursivefindchild.md)|Finds and returns the (first)  <code>UnityEngine.Transform</code>  of a child with the specified name.|
|[RoundValue(float,RoundType)](./expressxr.misc.runtimeutils.roundvalue.md)|A single function to round a value to an full number in different ways.|
|[RoundValueInt(float,RoundType)](./expressxr.misc.runtimeutils.roundvalueint.md)|A single function to round a value to an full number as integer in different ways.|
|[SwitchSceneAsync(int,Action)](./expressxr.misc.runtimeutils.switchsceneasync.md)|Switches the scene to the given index (if possible) and invokes a callback after completion.|
|[TryFindExPresSXRRigReference(ExPresSXRRig)](./expressxr.misc.runtimeutils.tryfindexpressxrrigreference.md)|Finds the first ExPresSXRRig in the scene (if exists). Returns true if the rig was found and set to the out parameter and false otherwise.   Be aware that the rig must be tagged as "Player"! !!This operation is expensive, call it sparingly and rather use direct References to the rig whenever possible!!|
|[UnityToDropdownFlagValue<T>(T)](./expressxr.misc.runtimeutils.unitytodropdownflagvalue.md)|Changes a Unity's Flags value to an int from a Dropdown where 'Everything' is the last entry in the list.|

