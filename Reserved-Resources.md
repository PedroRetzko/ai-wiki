# Reserved Resources

If you are planning on expanding ExPresS XR, use external materials or only use some parts of the project you might want to have a look at the following information.

Cursive layers/tags/... are built in.


## Physics Layers

0. *Default*
1. *TransparentFx*
2. *Ignore Raycast*
3. Player: Layer for the Player. All components of the XR Rig (except the HUD) should be set to this layer.
4. *Water*
5. *UI*
6. UI Always On Top: Will be rendered by the HUD Camera but not the Main Camera. The HUD of the XR Rig should be set to this layer.
7. Ignore Camera: Will **not** be rendered by the Camera.
8. Ignore Mirror Camera: Will not be rendered by the **Mirror**Camera of ExPresS XR's Mirrors, thus be invisible in the reflection.
9. AreasOfInterest: Layer for Areas of Interest. Will **not** be rendered by any camera.
10: AreasOfInterestBouncer: Layer for Areas of Interest Bouncers. Will be rendered by the camera.


## Tags

None used except Player again for the XR Rig (Except for the Main Camera which must have the 'MainCamera'-Tag).


## XRI Interaction Layers

0. *Default*  

    ...

31. Teleport: As per reccommendation by XRI. Is used for Teleporting.
