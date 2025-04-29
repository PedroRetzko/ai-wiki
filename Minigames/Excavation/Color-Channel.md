# Color Channel

*helper class in ExPresSXR.Minigames.Excavation*  

## Description

Represents a utility to work with individual RGBA color channels. All values work are normalize (i.e. in the range of 0.0f to 1.0f).

## Members

### Public Methods

- `static Color GetColorWithChannelValue(Channels channel, float channelValue, float opacity = 1.0f)`: Returns a color with only the activated color channel with the desired value and optional opacity. All other channels will be 0.0f with exception of the alpha channel which will be 1.0f to represent full opacity.
- `static float GetColorChannelValue(Channels channel, Color color)`: Retrieves the value of the color channel of the color.

## Enum

- `Channels`: Represents the for channels in a RGBA color. Either R, G, B or A.