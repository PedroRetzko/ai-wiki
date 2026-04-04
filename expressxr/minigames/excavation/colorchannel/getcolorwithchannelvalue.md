# ColorChannel.GetColorWithChannelValue(Channels,float,float)

Method in [ColorChannel](./expressxr.minigames.excavation.colorchannel.md)

## Summary


Returns a color with only the activated color channel with the desired value and optional opacity.
All other channels will be 0.0f with exception of the alpha channel which will be 1.0f to represent full opacity.


```csharp
public static Color GetColorWithChannelValue(Channels channel, float channelValue, float opacity = 1.0f)
```

## Parameters

|Name|Description|
|:---|:---|
|[ExPresSXR.Minigames.Excavation.ColorChannel.Channels](./expressxr.minigames.excavation.colorchannel.channels.md) channel|Channel to be manipulated.|
|`float` channelValue|Value of the channel.|
|`float` opacity|Opacity of the color. Will be ignored if the alpha channel is chosen.|

