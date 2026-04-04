# ExPresSXR.Minigames.CoinScale Namespace

## Summary

Classes for a minigame for weighing coins.


## Classes

|Name|Description|
|:---|:---|
|[Bowl](./expressxr.minigames.coinscale.bowl.md)|This script represents a bowl of a scale, detecting coins and calculates a weight (1 for real, 0 for fake coins) from all coins in the bowl.|
|[CoinInitializer](./expressxr.minigames.coinscale.coininitializer.md)|(Re-)Sets the positions of coins and optionally randomizes the fake coin.|
|[CoinWeight](./expressxr.minigames.coinscale.coinweight.md)|Assigns a binary "weight" (fake/real) to a GameObject.|
|[ElevationChanger](./expressxr.minigames.coinscale.elevationchanger.md)|This script represents one side of a scale, changing it's position as a delegate of a scale.  Make sure to add a Rigidbody (as a child) and lock it's movement/rotation. This guarantees that objects are pushed correctly. (See the "Push Bases" of the Scale for reference).|
|[Scale](./expressxr.minigames.coinscale.scale.md)|Compares the checkt in both bowls.|
|[ScaleState](./expressxr.minigames.coinscale.scalestate.md)|Represents the state of a scale (one side heavier or both equal).|
|[SolutionBowl](./expressxr.minigames.coinscale.solutionbowl.md)|Represents the solution bowl which checks if the coin is fake. Prevents multiple coins from being submitted.|

