# Getting Started

This document should be the first document to read when creating a new Project using `ExPresS XR`.
Here you will find:

- A list required software and how to install it
- An introduction on how to setup your project
- An explanation of the project's structure
- A guide for the next steps after the setup

## Software Setup

Here you will find recommendations of software to use. For most of these it is also okay to use equivalent software.

### Unity (Hub)

Go to the [download section of Unity](https://unity3d.com/get-unity/download) and download Unity Hub.
Choosing Unity Hub and not an extra version allows you to switch between Unity versions and download additional modules more easily.
In case you will be asked to choose a payment play, go to "Individual" and choose either "Personal"- or "Student"-Plan - whichever fits best.

In Unity Hub download the Version recommended for this project (Currently: **2021.3.20f1**), which can be found at the main readme-file of `ExPresS XR`.
Choosing a different version than the recommended version might cause some components to not work.

### Visual Studio Code

Visual Studio Code (Short: VS Code) is a source-code editor that can be used for editing code for Unity (and much, much more).
It is not to be confused with Visual Studio a full IDE, which has lots of features that are not required for our purposes.
Using Expansions we can customize VS Code to fit our preferences much better that Visual Studio.

These instructions roughly follow [VS Code](https://code.visualstudio.com/docs/other/unity)'s guide for development with Unity.
Mac users should definitely check it out to get the correct .NET download files.

1. Install the [.NET Framework 4.7.1 Developer Pack](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net471) and [.NET 6.0 APK x64](https://dotnet.microsoft.com/en-us/download) then **log in and out or restart your PC.**

2. Then Download and install [VS Code](https://dotnet.microsoft.com/en-us/download) or any code editor of your choice.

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

6. Make sure that in Unity go to "Window > Package Manager" all packages are up to date and the "Visual Studio Code Editor"-Package is installed. You will also need to set VSCode as Unity's default editor. In Unity go to "Edit > Preferences ... > External Tools" where you have to select VSCode as "External Script Editor". Also click "Regenerate Project Files" and you are good to go.

<!--
7. (Optional) Add file exclusions of Unity's metadata to VS Code by going to the Workspace Settings to clean up your workspace. To do so open the `settings.json` by pressing Ctrl + Shift + P, type `settings.json` in the search bar and select `Preferences: Open Settings(JSON)`. Then add the following [lines](https://code.visualstudio.com/docs/other/unity#_how-can-i-change-the-file-exclusions) at the end of the JSON (or to "files.exclude", if it already exists):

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

*Note*: The project is already setup for custom Unity warnings a as described in the [VS Code Guide](https://code.visualstudio.com/docs/other/unity#_enabling-unity-warnings).


### Github Desktop

Git is version control system of you project and allows to collaborate with multiple users.
A short introduction series can be found [here](https://dev.to/milu_franz/git-explained-the-basics-igc) and an [Guides to GitHub Desktop](https://docs.github.com/en/desktop) if you are new to Git.
While not necessary using Git is recommended, as it provides features to back up the code, revert or merge changes in the code by different people.

For simplicity Github Desktop can be used as it display the most frequently used features of git with an easy UI.

Getting GitHub Desktop is as easy as creating an [GitHub Account](https://github.com/signup?ref_cta=Sign+up&ref_loc=header+logged+out&ref_page=%2F&source=header-home) and download and install [Git Hub Desktop](https://desktop.github.com/).

### (Optional) Git LFS

Depending on your project size and the quality of your models the maximum file size of your repo might be exceeded. To push larger files, [Git LFS](https://git-lfs.github.com/) must be used. Provides GitHub has a small amount of additional storage for free and larger amounts for subscription. You can also host your own git on your server, circumventing the problem of having to buy additional storage.

### Steam VR (if using Valve Index)

If your are developing or planning in using the `Valve Index`-headset, you will need SteamVR and as well as a steam account.

1. Create a [Steam account](https://store.steampowered.com/login).

2. Download and install the [Steam Client](https://store.steampowered.com/about/), then log in using your account.

3. Locate [SteamVR](https://store.steampowered.com/app/250820/SteamVR/) in the store and download it (for free).

4. After the installation SteamVR can be started and stopped by pressing the **VR**-Symbol in the top right of the Steam Client.

5. After starting you will be greeted with a guide to connect and configure your Index. Once completed your are ready to go.

When entering PlayMode in Unity and the Steam Client running in the background, SteamVR will be started automatically.

### Oculus and Android, iOS (if used)

1. Install the additional modules in Unity Hub, by clicking "Installs", selecting the gear-icon of your version of Unity and clicking "Add modules". The required modules are "Android Build Support", "Android SDK & NDK Tools" and "OpenJDK" for Android; "iOS Build Support" if using iOS.

2. Further steps for the Oculus can be found [here](https://developer.oculus.com/documentation/unity/unity-enable-device/). You might also want to install the [Oculus Developer Hub](https://developer.oculus.com/documentation/unity/ts-odh/#set-up) when developing with an Oculus device.

### (Optional) Blender

If you are plan on creating your own models or [[Converting Real World Objects to 3D Models]], you might want to download and install [Blender](https://www.blender.org/download/).

## Project Setup

First the project files need to be downloaded and added to Unity. As the `ExPresS XR`-Repository is configured as a template, new repositories can easily be created:

1. Log in at the [Github Website](https://github.com/) and locate the [`ExPresS XR`-Repository](https://github.com/eisclimber/ExPresS-XR).

2. Click the green Button "Use this template", enter a "Repository Name", set it's visibility to "private" and press the green button "Create repository from template". This will create an new repository as an exact copy of the `main`-Branch of the `ExPresS XR`-Repository.

3. Then using your account log in at GitHub Desktop, go to "File > Clone repository ...", select your newly created repository from the list and press clone.

4. Press the "Fetch"-Button in the top bar and download the repository. This might take a while.

5. Then go to Unity Hub, press the "Open"-button and locate the root folder of your cloned repository. Import it by pressing the "Open"-button of the explorer. In case Unity warns about any errors don't worry, you are just missing some packages. Do **not** enter "Safe Mode" but hit "Ignore" and proceed with installing the packages.

If not already done: In Unity go to "Window > Package Manager" and install and update all installed packages if necessary. If using VS Code make sure that the "Visual Studio Code Editor"-Package is installed. If you were encounting any errors in the previous step be sure that all [[Required-Packages]] are installed.

*Note*: If you decide to not use Git (big mistake:D) you can simply download the files by pressing the "Code" button of the [`ExPresS XR`-Repository](https://github.com/eisclimber/ExPresS-XR) and then selecting "Download ZIP".

## Project Structure

Most GameObjects and Components of `ExPresS XR` can be created/added as normal via the GameObject-menu.

Some additional features and tutorials are provided via the "ExPresS XR"-menu, including [[Setup Dialogs]] for a new project and the `TutorialButtonQuiz`.

The template project comes with a few empty folders in the "/Asset/"-folder for structuring your files and the other files nicely tucked away.
All files of `ExPresS XR` are contained in "/Asset/ExPressXR/"-folder. In which you find a similar structure as in "/Asset/" itself. Order is key:D  

**Do not change or move files inside the "/Asset/ExPressXR/"-folder!**  
You can use or copy stuff like materials or models from "/Asset/ExPressXR/" to "/Asset/" as you desire.

## Next Steps

Depending on your project aim you might want to check out:

- If you do not know where to start, try out the "Initial Setup"-Dialog in the Unity Editor at `ExPresS XR/Initial Setup` to create your own custom XR Rig and launch a custom scene for you to try out `ExPress XR`'s features.
- The ready to play Sample Scenes located at `/Assets/ExPressXR/Scenes/...` of your project.
- Check out the [[Tipps And Best Practices]].
- Check out the [[Setup Dialogs]] to get you a head start with your project.
- More Workflow Tutorials like for [[Converting Real World Objects to 3D-Models]] and [how to import them](https://github.com/eisclimber/ExPresS-XR/wiki/Importing-3D-Models-to-Unity).
- The `ExPresS XR Rig` and the `Tutorial Button Quiz` Game Object and their documentation.  



**This entry is scheduled for cleanup:-)**
