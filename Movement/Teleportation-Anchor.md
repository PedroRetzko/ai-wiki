# Teleportation Anchor

*class in ExPresSXR.Movement / Extends MonoBehavior*    
*GameObject instantiable via ExPresSXR/Interaction/Teleportation Anchor*

## Description

This is not a extra script. It is just the default [`TeleportationAnchor`](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@1.0/api/UnityEngine.XR.Interaction.Toolkit.TeleportationAnchor.html) with it's interaction layer set to `Teleportation`.  
This ensures that teleportation with the `XR Rig` is possible and doesn't interfere with other interactions.

*Please Note:* The Teleportation Anchor will teleport the player to one position. The position is either the center of the GameObject itself or an Anchor-Node that can be placed anywhere in the scene. This allows teleporting locations that would otherwise not be easily reachable, as shown in the MovementTutorialScene.