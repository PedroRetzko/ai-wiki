# HeadGazeState.headGazeSelect

Field in [HeadGazeState](./expressxr.rig.headgazeinputdevice.headgazestate.md)

## Summary


InputControlAttributes on fields tell the Input System to create Controls
for the public fields found in the struct.

Assume a 16bit field of buttons. Create one button that is tied to
bit #3 (zero-based). Note that buttons don't need to be stored as bits.
They can also be stored as floats or shorts, for example. The
InputControlAttribute.format property determines which format the
data is stored in. If omitted, the system generally infers it from the value
type of the field.


```csharp
public ushort headGazeSelect;
```

