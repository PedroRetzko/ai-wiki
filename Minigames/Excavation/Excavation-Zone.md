# Excavation Zone

*helper class in ExPresSXR.Minigames.Excavation*  

## Description

Represents a completion target of the excavation game. Consisting of a set of positions that must be uncovered for at least `_completionValue` percent on average.

If associated with an excavation game the editor this class will display a grid similar game's granularity (if not too big). You can then check which positions are associated with the zone.
If not associated or it is too granular, you will have to enter the positions by hand.  
Coordinates start at the bottom left with (0, 0).

## Members

### Public Properties

- `int Granularity`: Used internally for displaying in the editor.

### Editor Properties

- `string _description`: No use, just a description.
- `ColorChannel.Channels _channel`: Color channel that gets checked.
- `float _completionValue`: (Average) value of the channel that needs to be reached for completion. Default: `0.6f`.
- `Vector2Int[] _positions`: Positions of the grid needed to be completed.
- `bool _completed`: Whether not the zone was completed.

### Public Methods

- `bool CheckCompletion(int gridWidth, Color32[] colors)`: Checks if all the sections have been completed to an average of at least `_completionValue` percent.

## Events

- `UnityEvent OnZoneCompleted`: Emitted when the zone gets completed.