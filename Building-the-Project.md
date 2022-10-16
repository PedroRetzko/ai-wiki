# Building the Project

**Please note: This section is a bit scuffed and will be reworked soon**

In order distribute the project as standalone application outside Unity (.exe for PC and .apk/.ips for smartphone) must be built.

## General Export

This can be done via *File > Build Settings...*. The target platform can be chosen "PC, Mac & Linux Standalone" or "Android" (for Oculus).

The current target built platform is marked with a Unity-Symbol and can be changed by selecting another platform, then hitting "Switch Platform" on the bottom right.

At the top the scenes that should be exported can be added via the "Add Open Scenes"-Button.

For Smartphones and Oculus there are a few extra steps, described in [Smartphone/Oculus Export](#Smartphone/Oculus-Export) or a [more general Tutorial](https://www.youtube.com/watch?v=pNYY1JsS7tY&ab_channel=JustinPBarnett).

Go to "Edit > Project Settings..." and select either "Oculus" or "OpenXR"(for almost everything else) from the "XR Plug-ing Management"-Section depending on your VR-Headset. 

After that the project can be built to an application. It is recommended to save the application in the `/bin/`-folder at the root of the project files. 

With the built application you can distribute it using GitHub's Realeases as described [here](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository).



## Smartphone/Oculus Export

To test the application on a smartphone, the Developer Mode must be activated.

- Android: *This might be different for some devices. If it does not work google how to do it on your your device.*
    Go to *Settings > About this Phone* then tap seven times on the *Build Number* field. This will open a prompt to enter developer mode. To turn it off just toggle back the Developer Mode toggle.  
    Navigating to "Settings > System & Update > Developer Options" and enabled "USB-Debugging" and "Keep active".  
    *Be sure to disable these after finishing the debugging session!*  

- Oculus: Similar to Android, further information can be found [here](https://developer.oculus.com/documentation/unity/unity-enable-device/).

- iOS: Go to *Settings > Privacy & Security > Developer Mode* and enable the Developer Mode toggle. After that a message will pop up that this action requires a restart. Do so and after the restart Developer Mode is activated. To turn it off just toggle back the Developer Mode toggle.

With the Developer Mode activated connect your device to the Pc via USB and allow data transmission.
Now your device should show up as possible "Run Device" in the Build-Menu (via *File > Build Settings...*), having iOS or Android (also for Oculus) as platform selected.  
Then proceed as normal with the export.  

### Smartphone Distribution

If the app should be published it will need to be signed with a key.
It can be created via Unity's [Keystore Manager](https://docs.unity3d.com/2020.2/Documentation/Manual/android-keystore-manager.html).

While applications for Android can be distributed without the Play Store by just downloading the .apk, iOS does not provide a comfortable way to do so. Releasing the app via the App Store or Play Store is an safer and more comfortable option. It requires a payed developer account (Play Store: ~20€ once; App Store: ~99€ per year). In the store the apps must undergo a security check which can take up to a week and might be rejected. After being accepted the apps will be publicly available.

## Web Export

[**Possible Future Feature. Not Implemented!**]It is possible to host the application on an own web server using the [WebVR Standard](https://blog.mozilla.org/press-de/2018/02/19/virtual-reality-fuers-web-entwickeln-mit-unity3d/) in [Unity](https://www.maibornwolff.de/blog/webxr-und-unity-mixed-reality-im-browser-teil-2) possibly streamlining it's distribution on different stores.
Depending on the development of the OpenXR and WebVr an integration via `ExPresS XR` might be possible.
Running an application via WebXR does require low poly asses as WebGL is not as powerful of a renderer.

## Build Error Handling

If the export fails it is usually because the code contains references to some UnityEditor-exclusive code like `UnityEditor.EditorApplication.isPlaying = false;`.
This can easily prevented by adding a notation that the code should be excluded when building:

``` C#
#if UNITY_EDITOR
    UnityEditor.EditorApplication.isPlaying = false;
#endif
```

Another reason might be that the target device is a smartphone and it is not reachable because the developer mode is not enabled or data transfer between the pc and smartphone was not permitted on the smartphone.

If the smartphones you are planning to run the applications is old the export might not succeed as the Android version is too old. In this case go in Unity to *Edit > Project Settings > Player > Android Settings (Android Symbol)* and scroll down to *Minimum API Level* and set it accordingly. To find API level for your phone go *Settings > About this Phone > Android Version* and find the API level matching your phone's version in Unity.