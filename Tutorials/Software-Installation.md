# Software Installation

Here you will find recommendations for software to use and instructions on how to install it.

*Don't worry; it is mostly installing Unity. Installing a code editor and Git is optional.*

You will find a YouTube video explaining the steps [here](https://www.youtube.com/watch?v=2FfDcpnoEDs).

### Unity (Hub)

Go to the [download section of Unity](https://unity3d.com/get-unity/download) and download Unity Hub.
Choosing Unity Hub and not an extra version allows you to switch between Unity versions and download additional modules more easily.
In case you are asked to choose a payment plan, go to "Individual" and choose either "Personal"- or "Student"-Plan - whichever fits best.

In Unity Hub, download the Version recommended for this project (Currently: **2022.3.24f1**), which can be found at the main README file of `ExPresS XR`.
Choosing a different version than the recommended version might cause some components to not work.

### (Recommended) Visual Studio Code

Visual Studio Code (Short: VS Code) is a source-code editor that can be used for editing code for Unity (and much, much more).
It is not to be confused with Visual Studio, a full IDE, which has lots of features that are not required for our purposes.
Using extensions, we can customize VS Code to fit our preferences much better than Visual Studio.

These instructions roughly follow [VS Code](https://code.visualstudio.com/docs/other/unity)'s guide for development with Unity.
Mac users should definitely check it out to get the correct .NET download files.

1. Install the [.NET Framework 4.7.1 Developer Pack](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net471) and [.NET 6.0 APK x64](https://dotnet.microsoft.com/en-us/download) then **log in and out or restart your PC.**

2. Then download and install [VS Code](https://dotnet.microsoft.com/en-us/download) or any code editor of your choice.

3. Go to "File > Settings > Settings" (or press Ctrl + ,) and search for 'omnisharp.useModernNet' and disable "Omnisharp: Use Modern Net".

4. Install the following extensions ("Four Squares"-Symbol in the left sidebar):

    - (Required) C# (from Microsoft)
    - Code Spell Checker (from Street Side Software)
    - Unity Tools (from Tobiah Zarlez)
    - Unity Code Snippets (from Ycleptic Studios)
    - Unity Snippets (from Ram)
    - (Optional) German - Code Spell Checker (from Street Side Software)
    - (Optional) German Language Pack for Visual Studio Code (from Microsoft)
    - (Optional) Rainbow CSV (from machatroner)
    - (Optional) Edit csv (from janisdd)

5. Open the root folder of your project in VS Code by going to "File > Open Folder..." (or Ctrl + K, then Ctrl + O) and selecting the folder. Not doing so will not enable IntelliSense, e.g. the Code Completion for VS Code.

6. In Unity, go to "Window > Package Manager" and make sure that all packages are up-to-date and the "Visual Studio Code Editor"-Package is installed. You will also need to set VS Code as Unity's default editor. Go to "Edit > Preferences ... > External Tools" where you have to select VS Code as "External Script Editor". Also, click "Regenerate Project Files" and you are good to go!

<!--
7. (Optional) Add file exclusions of Unity's metadata to VS Code by going to the Workspace Settings to clean up your workspace. To do so, open the `settings.json` by pressing Ctrl + Shift + P, type `settings.json` in the search bar, and select `Preferences: Open Settings(JSON)`. Then add the following [lines](https://code.visualstudio.com/docs/other/unity#_how-can-i-change-the-file-exclusions) at the end of the JSON (or to "files.exclude", if it already exists):

    ``` json
    // Configure glob patterns for excluding files and folders.
    "files.exclude": {
        "**/.git": true,
        "**/.DS_Store": true,
        "**/*.meta": true,
        "**/*.*.meta": true,
        "**/*.unity": true,
        "**/*.unityproj": true,
        "**/*.mat": true,
        "**/*.fbx": true,
        "**/*.FBX": true,
        "**/*.tga": true,
        "**/*.cubemap": true,
        "**/*.prefab": true,
        "**/Library": true,
        "**/ProjectSettings": true,
        "**/Temp": true
    }
    ```
-->

*Note*: The project is already setup for custom Unity warnings as described in the [VS Code Guide](https://code.visualstudio.com/docs/other/unity#_enabling-unity-warnings).


### (Recommended) GitHub Desktop

Git is the version control system for your project and allows you to collaborate with multiple users.
A short introduction series can be found [here](https://dev.to/milu_franz/git-explained-the-basics-igc) and a [Guides to GitHub Desktop](https://docs.github.com/en/desktop) if you are new to Git.
While not necessary, using Git is recommended, as it provides features to back up the code, revert or merge changes in the code by different people.

For simplicity, GitHub Desktop can be used, as it displays the most frequently used features of git with an easy UI.

Getting GitHub Desktop is as easy as creating an [GitHub Account](https://github.com/signup?ref_cta=Sign+up&ref_loc=header+logged+out&ref_page=%2F&source=header-home) and downloading and installing [GitHub Desktop](https://desktop.github.com/).

### (Optional) Git LFS

Depending on your project size and the quality of your models, the maximum file size of your repo might be exceeded. To push larger files, [Git LFS](https://git-lfs.github.com/) must be used. GitHub provides a small amount of additional storage for free and larger amounts for subscriptions. You can also host your own git on your server, circumventing the problem of having to buy additional storage.

### Steam VR (if using Valve Index)

If you are developing or planning in using the `Valve Index` headset, you will need SteamVR as well as a Steam account.

1. Create a [Steam account](https://store.steampowered.com/login).

2. Download and install the [Steam Client](https://store.steampowered.com/about/), then log in using your account.

3. Locate [SteamVR](https://store.steampowered.com/app/250820/SteamVR/) in the store and download it (for free).

4. After the installation, SteamVR can be started and stopped by pressing the **VR**-Symbol in the top right of the Steam Client.

5. After starting, you will be greeted with a guide on how to connect and configure your Index. Once completed, you are ready to go.

When entering PlayMode in Unity and the Steam Client running in the background, SteamVR will be started automatically.

### Oculus and Android, iOS (if used)

1. Install the additional modules in Unity Hub, by clicking "Installs", selecting the gear icon of your version of Unity, and clicking "Add modules". The required modules are "Android Build Support", "Android SDK & NDK Tools" and "OpenJDK" for Android; "iOS Build Support" if using iOS.

2. Further steps for the Oculus can be found [here](https://developer.oculus.com/documentation/unity/unity-enable-device/). You might also want to install the [Oculus Developer Hub](https://developer.oculus.com/documentation/unity/ts-odh/#set-up) when developing with an Oculus device.

### (Optional) Blender

If you are planning on creating your own models or [Converting Real-World Objects to 3D Models](Converting-Real-World-Objects-to-3D-Models.md), you might want to download and install [Blender](https://www.blender.org/download/).