# Scale State

*class in ExPresSXR.Minigames.CoinScale*  
*Component added via Component Menu*

## Description

Represents the state of a scale (one side heavier or both equal).

## Members

### Public Properties

- `BowlPosition leftBowlPosition`: *(Readonly)* The elevation state of the left bowl.
- `BowlPosition rightBowlPosition`: *(Readonly)* The elevation state of the right bowl.

### Public Static Methods

- `ScaleState CreateFromWeights(int leftWeight, int rightWeight)`: Creates a new `ScaleState`-Instance using the weights of two bowls.

## Enums

- `BowlPosition`: Position/Elevation state of a bowl, either `Down`, `Center` or `Up`.