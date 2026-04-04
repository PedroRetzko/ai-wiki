# Mirror

Class in [ExPresSXR.Presentation](./expressxr.presentation.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Represents a mirror. Be careful as the reflection angles to not exactly line up.
For accurate and performant mirrors use a separate package.


```csharp
public class Mirror : MonoBehaviour
```

## Properties

|Name|Description|
|:---|:---|
|[ActiveRenderTexture](./expressxr.presentation.mirror.activerendertexture.md)|The RenderTexture currently used for the mirror.|
|[ActualPixelResultion](./expressxr.presentation.mirror.actualpixelresultion.md)|The pixel size of the currently used RenderTexture. Returns (0,0) if no texture is set.|
|[BrighteningFactor](./expressxr.presentation.mirror.brighteningfactor.md)|Factor that shifts the bightness the displayed image.|
|[CustomRenderTexture](./expressxr.presentation.mirror.customrendertexture.md)|The RenderTexture that is used when 'provideCustomRenderTexture' is enabled.|
|[MirrorMaterial](./expressxr.presentation.mirror.mirrormaterial.md)|The material used to display the RenderTexture.|
|[MirrorPlane](./expressxr.presentation.mirror.mirrorplane.md)|Reference to the Mirror's Plane.|
|[OverlayStrength](./expressxr.presentation.mirror.overlaystrength.md)|Strength of the effect applied by the overlayTexture.|
|[OverlayTexture](./expressxr.presentation.mirror.overlaytexture.md)|Texture that is laid over the mirror to make it look more realistic (e.g. dirt, fingerprints, ...). Some example textures can be found at 'ExPresS XR/Sprites/Mirror/'.|
|[PixelRatio](./expressxr.presentation.mirror.pixelratio.md)|Aspect ratio of the mirror plane in px.|
|[ProvideCustomRenderTexture](./expressxr.presentation.mirror.providecustomrendertexture.md)|If enabled require providing a custom RenderTexture. Else it will be generated automatically.|
|[ResolutionPct](./expressxr.presentation.mirror.resolutionpct.md)|Resolution of the mirror in percentage. Scales the amount of pixels of the aspect ratio, higher values might impact performance.|
|[TintColor](./expressxr.presentation.mirror.tintcolor.md)|Color that is mixed with the displayed image to change it's color. Use white for no tinting.|

