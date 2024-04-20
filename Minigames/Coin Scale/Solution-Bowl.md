# Solution Bowl

*class in ExPresSXR.Minigames.CoinScale / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu*

## Description

Represents the solution bowl which checks if the coin is fake. Prevents multiple coins from being submitted.

## Members

### Editor Properties

- `Bowl _leftBowl`: Reference to the left Bowl.
- `Bowl _rightBowl`: Reference to the right Bowl.

### Public Methods

- `void CheckBowls`: Checks and calculates the current state of the scale (which side is lower), emits the result via the Event `OnScaleCheck`.
- `void ResetSolutionBowl()`: Resets the solution by resetting the selected solution.

## Events

- `OnCorrectSolving`: Emitted when `CheckSolution()` is called and the solution is correct.
- `OnFalseSolving`: Emitted when `CheckSolution()` is called and the solution is incorrect.