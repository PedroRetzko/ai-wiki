# Building the Project

Building is the process of creating executeable files so that the game can be played without the Unity Editor.
In essence this process will create the *.exe*- and *.apk*-files of your app. These can then be distributed way more easy as the whole unity project.

## Preparation

<center><i>"Everything is fine until you hit build and hell breaks loose"</i></center>

Don't worry, it isn't that bad! But there are some things you need to be aware of, that may prevent your app from being built or cause other errors. This can be frustrating, especially when everything worked in the editor. 

### Add scenes

This first thing you want to check if all scenes have been added to the "Build Settings" (via *File > Build Settings...* or the shortcut Crtl + Shift + B). 
In this dialog you will fid a list of scenes and an their index next to them. You might be familiar with them if you have implemented a main menu.  
Only these scenes will be added in you final build, so add every scene you need. This can be done by opening the scene in the editor and pressing "Add Open Scenes" in the "Build Settings. This will add the scene to the build and assing a scene index, which can be used to switch to that scene.  
Keep in mind that the scene with index 0 will be the one that is loaded on startup.

### Check your scripts 

Make sure that you are not using any editor-only scripts or functionality in your app. This includes all script in any (sub-)folder named "Editor" but also any script using such scripts. Make sure to remove or exlude any usage of the classes/functions. It is however not neccessary to remove any `using`-statements to such classes.

To exclude you can exclude certain functionality and make it only available in the editor by surrounding it with the follwoing notation:

```C#
    public void MyFunction()
    {
#if UNITY_EDITOR
    // Your editor-only code here
# endif
    }
```

### Bake the Lighting

Before building a project with multiple scenes (e.g. a main menu and a exhibition/experiment scene) the lighting will be darker as in the editor. This is because the lighting of the skybox must be "baked" in the scene. Head to "Window > Rendering > Lighting" and select the "Baked Lightmap" Tab. Press the "Generate Lightmaps" Button at the bottom and wait for it's completion. Repeat this step for all the scenes that need to be exported.  

## Export

After completing all steps above, you are ready to build. This can be done via *File > Build Settings...*. 

Here you need to specify the platform you want to target, either "PC, Mac & Linux Standalone" or "Android" (for Quest). If the later is not available make sure to that you installed the Android Support when installing Unity. It can be installed now by going to the "Unity Hub", selecting the "Add Modules" by finding "Gear"-Icon of your Unity version in the section "Installs". Select "Android Build Support" and all submodules and install them. Then restart your Unity Editor.  

back in the editor, the current build platform is marked with a Unity-Symbol. It can be changed by selecting another platform, then hitting "Switch Platform" on the bottom right.

Go to "Edit > Project Settings..." and select either "Oculus" or "OpenXR"(for almost everything else) in the "PC"-Tab from the "XR Plug-ing Management"-Section depending on your VR-Headset.



















## Android/Quest Export

To test the application on a smartphone, the Developer Mode must be activated:

- Android: *This might be different for some devices. If it does not work google how to do it on your your device.*
    Go to *Settings > About this Phone* then tap seven times on the *Build Number* field. This will open a prompt to enter developer mode. To turn it off just toggle back the Developer Mode toggle.  
    Navigating to "Settings > System & Update > Developer Options" and enabled "USB-Debugging" and "Keep active".  
    *Be sure to disable these after finishing the debugging session!*  

- Meta: Can be enabled via the Meta Quest Smartphone App. Developing Apps also requires to [create an organization and verify your account](https://developer.oculus.com/documentation/native/android/mobile-device-setup/#joining-or-creating-an-organization).

- iOS: Go to *Settings > Privacy & Security > Developer Mode* and enable the Developer Mode toggle. After that a message will pop up that this action requires a restart. Do so and after the restart Developer Mode is activated. To turn it off just toggle back the Developer Mode toggle.

With the Developer Mode activated connect your device to the PC via USB and allow data transmission.
Now your device should show up as possible "Run Device" in the Build-Menu (via *File > Build Settings...*), having iOS or Android (also for the Quest) as platform selected. 
Then proceed as normal with the export to build your .apk/.ips.

### Meta Quest Distribution

There are five options for running an app on an Meta Quest (2):
- The "regular" Meta Quest-Store inside the Headset
- [AppLab](https://sidequestvr.com/apps/applab/0/rating), a hidden "sub-store" in the Meta Quest-Store. Apps in this are only accessible by searching for their exact name or special links.
- Sideloading by publishing on [SideQuest](https://sidequestvr.com/)
- Run and Build the App through Unity with an USB-connection to the headset
- Sideloading using the [Meta Quest Developer Hub](https://developer.oculus.com/downloads/package/oculus-developer-hub-win/


The first three options have special requirements like [signing](https://developer.oculus.com/resources/publish-mobile-app-signing/) the app (same as Android) as well as providing a special [manifest-file](https://developer.oculus.com/resources/publish-mobile-manifest/).  

The easiest way next to running it is using the Meta Quest Developer Hub:

- Put your headset in [Developer Mode](https://developer.oculus.com/documentation/native/android/mobile-device-setup/)
- Download and install the [Meta Quest Developer Hub](https://developer.oculus.com/downloads/package/oculus-developer-hub-win/) and the [Android Debug Bridge(ADB)](https://developer.oculus.com/documentation/native/android/mobile-device-setup/).
- Connect the Quest to the PC via USB and allow a connection and file access inside VR
- Select your HMD from in the "Device Manager"-Tab of your Meta Quest Developer Hub
- Click the "Upload"-Button at the top-left and select your .apk
- Once the upload was completed the USB-cable can be unplugged. The app will be accessible in the HMDs App-Library under the category "Unknown Sources"


A picture Guide of this process can be found [here](https://va.tech.purdue.edu/CryoVR_download_file/Instruction_how_to_upload_app_to_oculus.pdf)

### Smartphone Distribution

[**Possible Future Feature. Google Cardboard Support Not Implemented!**]

If the app should be published it will need to be signed with a key.
It can be created via Unity's [Keystore Manager](https://docs.unity3d.com/2020.2/Documentation/Manual/android-keystore-manager.html).

While applications for Android can be distributed without the Play Store by just downloading the .apk, iOS does not provide a comfortable way to do so. Releasing the app via the App Store or Play Store is an safer and more comfortable option. It requires a payed developer account (Play Store: ~20€ once; App Store: ~99€ per year). In the store the apps must undergo a security check which can take up to a week and might be rejected. After being accepted the apps will be publicly available.



## Build Error Handling

If the export fails it is usually because the code contains references to some UnityEditor-exclusive code like `UnityEditor.EditorApplication.isPlaying = false;`.
This can easily prevented by adding a notation that the code should be excluded when building:

``` C#
#if UNITY_EDITOR
    UnityEditor.EditorApplication.isPlaying = false;
#endif
```

Another reason might be that your are trying the target device is a smartphone and it is not reachable because the developer mode is not enabled or data transfer between the pc and smartphone was not permitted on the smartphone.

If the smartphones you are planning to run the applications is old the export might not succeed as the Android version is too old. In this case go in Unity to *Edit > Project Settings > Player > Android Settings (Android Symbol)* and scroll down to *Minimum API Level* and set it accordingly. To find API level for your phone go *Settings > About this Phone > Android Version* and find the API level matching your phone's version in Unity.

## Android/Quest Build Errors

- If the app will not build for Quest be sure to check if the XR-Plugin-Management was setup correctly to "Oculus" as described in [[General Export]].
Crashes during compiling usually stem from having changed the XR-Plugin-Management in the "Android"-Tab from "OpenXR" to "Oculus" instead of using the "PC"-Tab.
- When the build completes but the app crashes immediately, XR-Plugin-Management in the "Windows"-Tab is still set to "OpenXR" instead of "Oculus".
- If the app can be built and can be started but only within a window in the Quest, be sure that in the "Project Settings" under "XR Plug-in Management > OpenXR" the option "Meta Quest Support" is enabled and all error have been fixed. (If there is a red circle next to it, double-click it and hit "Fix")
- If the app builds but only runs very laggy it might be because of VSync being enabled. This issue seems to be occur in Unity 2021+ builds. Turning VSync off should fix it.