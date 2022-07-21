# Namespaces

Namespaces are used to group code coherent code files together.
They are also useful to prevent collision of class names (e.g. the `Button` classes `UnityEngine.UI.Button` and `UnityEngine.UIElements.Button`).
To use a namespace the class can either be be referenced by it's full name `UnityEngine.UI.Button`
or by the truncated class name when importing the namespace via `using`, e.g. `using UnityEngine.UI` allows referencing `Button` directly.

All components grouped in the `ExPresS`-namespace which is itself further divided into the following namespaces:

- `Rig`: Classes used for the `ExPresS XR Rig`.
- `Interaction`: Classes for interacting with the world in XR such as Buttons, Sockets and GrabInteractables.
- `UI`: Classes for UI and Hud.
- `Experimentation`: Classes for experimentation.
- `Experimentation.DataGathering`: Classes for gathering data.
- `Presentation`: Classes for presenting objects and information.
- `Misc`: Miscellaneous classes.
- `Editor`: Editor-Exclusive classes, mostly custom inspectors.
- `Editor.SetupDialogs`: Editor-Exclusive classes related to the SetupDialogs.

You can find the namespace of a class in at the top of each component's description in the docs.
