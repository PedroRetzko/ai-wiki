# Timer Ui

*class in ExPresSXR.UI / Extends UnityEngine.MonoBehaviour*  
*Component added via Component Menu / GameObject instantiable via ExPresSXR/Timer Ui*

## Description

Visualizes an ExPresS XR Timer as a filling circle.

## Members

### Editor Properties

- `Timer _timer`: Reference to the timer to visualize.
- `TextSettings _textSettings`: Object that holds the settings for the text.

### Pubic Methods

- `void ResetVisualization()`: Resets the visualization (i.e. the fill amount).

### Protected Methods

- `virtual void OnEnable()`: Tries connecting signals of the timer.
- `virtual void OnDisable()`: Tries disconnecting to signals of the timer.
- `override void UpdateUI(float remainingTime, float waitTime)`: Updates the visualization of the timer.

## Helper Classes

- `TextSettings`: Class that holds the settings for the text.