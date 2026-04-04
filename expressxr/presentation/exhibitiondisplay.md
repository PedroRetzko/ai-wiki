# ExhibitionDisplay

Class in [ExPresSXR.Presentation](./expressxr.presentation.md)

Inherits from `UnityEngine.MonoBehaviour`

## Summary


Implements an exhibition display for VR, allowing displaying objects with additional information.
It supports interactables, spinning the objects and displaying information via text, image or video.


```csharp
public class ExhibitionDisplay : MonoBehaviour
```

## Methods

|Name|Description|
|:---|:---|
|[GetInfoActivationDuration()](./expressxr.presentation.exhibitiondisplay.getinfoactivationduration.md)|Duration that the info is shown:  - If 'toggleInfo' is false: The maximum of '_showInfoDuration' and the lengths of the Video and Audio Clips - If in 'toggleInfo' is true -1|
|[HideInfo()](./expressxr.presentation.exhibitiondisplay.hideinfo.md)|Hides the info of the exhibited object.|
|[SetObjectSpinnerPaused(bool)](./expressxr.presentation.exhibitiondisplay.setobjectspinnerpaused.md)|Allows pausing spinning of the socket holding the exhibited object, i.e. to not change the rotation of the object while being grabbed.|
|[ShowInfo()](./expressxr.presentation.exhibitiondisplay.showinfo.md)|Shows the info of the exhibited object.|

## Properties

|Name|Description|
|:---|:---|
|[AllowNonInteractables](./expressxr.presentation.exhibitiondisplay.allownoninteractables.md)|If true GameObjects will be added to the socket but won't be able to be picked up.|
|[DisplayedPrefab](./expressxr.presentation.exhibitiondisplay.displayedprefab.md)|Prefab of the object to be displayed.|
|[InfoActive](./expressxr.presentation.exhibitiondisplay.infoactive.md)|If any info is currently shown.|
|[InfoAudioClip](./expressxr.presentation.exhibitiondisplay.infoaudioclip.md)|Audio clip played when opening the description.|
|[InfoAudioSource](./expressxr.presentation.exhibitiondisplay.infoaudiosource.md)|Reference to the AudioSource playing when opening the description.|
|[InfoCanvas](./expressxr.presentation.exhibitiondisplay.infocanvas.md)|Reference to the Canvas displaying the description.|
|[InfoImage](./expressxr.presentation.exhibitiondisplay.infoimage.md)|Image displayed in the description.|
|[InfoImageGo](./expressxr.presentation.exhibitiondisplay.infoimagego.md)|Reference to the Image displayed in the description.|
|[InfoText](./expressxr.presentation.exhibitiondisplay.infotext.md)|Text displayed as the description.|
|[InfoTextGo](./expressxr.presentation.exhibitiondisplay.infotextgo.md)|Reference to the Text displaying the description.|
|[InfoVideoClip](./expressxr.presentation.exhibitiondisplay.infovideoclip.md)|Video clip played when opening the description.|
|[InfoVideoDisplayGo](./expressxr.presentation.exhibitiondisplay.infovideodisplaygo.md)|Reference to the Image used to play the video in when opening the description.|
|[InfoVideoPlayer](./expressxr.presentation.exhibitiondisplay.infovideoplayer.md)|Reference to the VideoPlayer playing when opening the description.|
|[LabelText](./expressxr.presentation.exhibitiondisplay.labeltext.md)|Text displayed as the label.|
|[LabelTextGo](./expressxr.presentation.exhibitiondisplay.labeltextgo.md)|Reference to the Text displaying the label.|
|[PutBackTime](./expressxr.presentation.exhibitiondisplay.putbacktime.md)|Time until the object is retrieved automatically while not being held.|
|[ShowInfoDuration](./expressxr.presentation.exhibitiondisplay.showinfoduration.md)|Duration of how long the info is shown. Audio and Videos will be played until finished even if it is longer than the duration.|
|[Socket](./expressxr.presentation.exhibitiondisplay.socket.md)|Socket holding the exhibited object.|
|[SpinObject](./expressxr.presentation.exhibitiondisplay.spinobject.md)|If the exhibited object should be spun.|
|[SpinObjectAxis](./expressxr.presentation.exhibitiondisplay.spinobjectaxis.md)|Axis of spinning the exhibited object.|
|[SpinObjectRandomizeRotationOffset](./expressxr.presentation.exhibitiondisplay.spinobjectrandomizerotationoffset.md)|If the spinning of the exhibited object should start with a random offset.|
|[SpinObjectSpeed](./expressxr.presentation.exhibitiondisplay.spinobjectspeed.md)|Speed of spinning the exhibited object.|
|[ToggleInfo](./expressxr.presentation.exhibitiondisplay.toggleinfo.md)|Whether or not the info automatically closes. When closing automatically Videos and Audio will be played until finished ignoring '_showInfoDuration'.|
|[UiShowInfoButton](./expressxr.presentation.exhibitiondisplay.uishowinfobutton.md)|Reference to the Ui Button for opening the description.|
|[UiShowInfoButtonCanvas](./expressxr.presentation.exhibitiondisplay.uishowinfobuttoncanvas.md)|Reference to the Canvas containing the Ui Button for opening the description.|
|[UsePhysicalInfoButton](./expressxr.presentation.exhibitiondisplay.usephysicalinfobutton.md)|If a physical of UI button should be used to open the description.|
|[WorldShowInfoButton](./expressxr.presentation.exhibitiondisplay.worldshowinfobutton.md)|Reference to the BaseButton for opening the description.|

