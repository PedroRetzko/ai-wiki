# Getting Started

This document should be the first document to read when creating a new project using `ExPresS XR`.  

Here you will find:

- A list required software and [how to install it](https://github.com/eisclimber/ExPresS-XR/wiki/Software-Installation)
- An introduction on how to setup your project
- An explanation of the project's structure
- A guide for the next steps after the setup


## Project Setup

The project files need to be downloaded and added to Unity. As the `ExPresS XR`-Repository is configured as a template, new repositories can easily be created:

1. Log in at the [Github Website](https://github.com/) and locate the [`ExPresS XR`-Repository](https://github.com/eisclimber/ExPresS-XR).

2. Click the green Button "Use this template", enter a "Repository Name", set it's visibility to "private" and press the green button "Create repository from template". This will create an new repository as an exact copy of the `main`-Branch of the `ExPresS XR`-Repository.

3. Then using your account log in at GitHub Desktop, go to "File > Clone repository ...", select your newly created repository from the list and press clone.

4. Press the "Fetch"-Button in the top bar and download the repository. This might take a while.

5. Then go to Unity Hub, press the "Open"-button and locate the root folder of your cloned repository. Import it by pressing the "Open"-button of the explorer. In case Unity warns about any errors don't worry, you are just missing some packages. Do **not** enter "Safe Mode" but hit "Ignore" and proceed with installing the packages.

If not already done: In Unity go to "Window > Package Manager" and install and update all installed packages if necessary. If using VS Code make sure that the "Visual Studio Code Editor"-Package is installed (should be the case). If you were encounting any errors in the previous step be sure that all [Required-Packages](/Tutorials/Required-Packages.md) are installed.

*Note*: If you decide to not use Git (big mistake!) you can simply download the files by pressing the "Code" button of the [`ExPresS XR`-Repository](https://github.com/eisclimber/ExPresS-XR) and then selecting "Download ZIP".

## Project Structure

Most GameObjects and Components of `ExPresS XR` can be created/added as normal via the GameObject-menu.

Some additional features and tutorials are provided via the "ExPresS XR"-menu, including [Setup Dialogs](/Tutorials/Setup-Dialogs.md) for a new project and the `TutorialButtonQuiz`.

The template project comes with a few empty folders in the "/Assets/"-folder for structuring your files and the other files nicely tucked away.
All files of `ExPresS XR` are contained in "/Assets/ExPresS XR/"-folder. In which you find a similar structure as in "/Assets/" itself (Order is key:D).  

**Do not change or move files inside the "/Assets/ExPresS XR/"-folder!**  
You can use or copy stuff like materials or models from "/Assets/ExPresS XR/" to "/Assets/" as you desire.

## Next Steps

Depending on your project you might want to check out:

- If you do not know where to start, try out the "Initial Setup"-Dialog in the Unity Editor at `ExPresS XR/Initial Setup` to create your own custom XR Rig and launch a custom scene for you to try out `ExPresS XR XR`'s features.
- The ready to play Sample Scenes located at `/Assets/ExPresS XR/Scenes/...` of your project.
- Make sure to have a look at [Reserved Resources](/Tutorials/Reserved-Resources.md) if you are planning on expaning the features of this project.
- Check out the [Tipps And Best Practices](/Tutorials/Tipps-And-Best-Practices.md).
- Check out the [Setup Dialogs](/Tutorials/Setup-Dialogs.md) to get you a head start with your project.
- More Workflow Tutorials like for [Converting Real World Objects to 3D-Models](/Tutorials/Converting-Real-World-Objects-to-3D-Models.md) and [how to import them](https://github.com/eisclimber/ExPresS-XR/wiki/Importing-3D-Models-to-Unity).
- The `ExPresS XR Rig` and the `Tutorial Button Quiz` Game Object and their documentation.  
