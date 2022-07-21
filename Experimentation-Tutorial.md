# Experimentation Tutorial

This tutorial will lead you through the steps of creating an example scene to teach the workflow
for creating projects for building experiment in VR.
A finished version of the scene can be found at "Assets/ExPresS XR/Scenes/Experimentation Tutorial Scene.unity"
or can be instanced as template via the menu option "ExPresS XR > Scenes... > Create New Experimentation Tutorial Scene".

## Create amd Setup Scene

- Go to "File > New Scene" (Ctrl + N) and select the "Basic (Built In)" Or "Basic (ExPresS XR)" scene template.
- Click "Create" and save the newly created scene via "File > Save" (Ctrl + S).
- If the scene does not contain a XR Rig add one via the GameObject-menu "ExPresS/Rig/XR Rig - Teleport." You are of course free to chose any other rig you like.
- Add a Skybox to the Scene by going to "Window > Rendering > Lighting", Selecting the "Environment"-tab in the popup and placing a skybox-material into the topmost "Skybox Material" slot. If you do not have one press the Circle with the dot on the side of the slot, then search and select the "WheatFieldStandUp" material. Close the popup.

## Room Creation

- Open the Room Creator via the menu option "ExPresS XR > Rooms... > Room Creator". Create a room with the extents 3, 1.5, 2.5 and Material Preset "Experimentation". This will create an experimentation room with dimensions 6m x 3m x 5m (width x height x depth). This dimension is the default so it can optionally be created via "ExPresS XR > Rooms... > Create Default Experimentation Room".
- Add two windows at "Assets/ExPresS XR/Tutorial Assets/Room/Window Sixer Plain.prefab" and set it's position to (2, 1.1, 2.4) and (-2, 1.1, 2.4) intersecting the wall.
- Open the ProBuilder Window if not already open via the menu option "Tools > ProBuilder > ProBuilder Window". If it is open for symbols should be present in the top-center of the "Scene"-View window as well as another dock-able "ProBuilder"-Window containing operations.
- Select the ProBuilder's **Edge**Selection-Mode (triangle top-center of the "Scene"-View window).
- On the wall intersecting the window, select one edge then execute ProBuilder's "Insert Edge Loop"-Operation. This will create an edge wrapping around the room orthogonal to the selected edge. Move the EdgeLoop to intersect the window frame using it's gimbal.
- Repeat with the other three edges. This will enclose the wall inside of the window with edges forming a new face which now must be deleted.
- Change the ProBuilder's **Face**Selection-Mode (triangle top-center of the "Scene"-View window). Select the face and delete it by executing ProBuilder's "Insert Edge Loop"-Operation or simply pressing the Backspace-Button.
- Repeat for the second window. You do not need to add horizontal EdgeLoops, as the one's from the first window are already placed at the correct height.
- Switch back to ProBuilder's **Object**Selection-Mode to be able to select GameObjects normally again.

## Add Button Quiz

- Create a simple table by adding a new Cube with Scale (1.2, 1.1, 0.3) at (0, 0.42, 0.39) and assign the the material at "Assets/ExPresS XR/Materials/Plain Colors/PlainBrown.mat" to it.
- Add Button Quiz like the "Uni Triva Quiz" via the GameObject-Menu at "ExPresS XR/Button Quiz/...". If you want to create your own quiz execute the menu item "ExPresS XR/Button Quiz Setup" and follow the setup instructions.
