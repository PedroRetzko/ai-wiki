# Converting Real World Objects to 3D-Models

When developing an application in VR it might be necessary to create 3D-models mirroring objects from the real world.
When having not much experience or having to generate rather complex shapes this task might be tedious.

Luckily smartphones and image processing has involved far enough to help with this problem.
Using your smartphone (or optionally Pc) you can scan an object using images and create the models automatically.

## Apps for Scanning

Scanning can be done with the following apps:

- ([Android](https://play.google.com/store/apps/details?id=ai.polycam)/[iOS](https://apps.apple.com/de/app/trnio-3d-scanner/id683053382)) Polycam - 3D Scanner: The base version is free but only allows scanning a few objects and allowing Exports only to gITF. The Pro version is a subscription costing 8.99€ per month with unlimited scans and all export types.

    The restriction to the gITF format is okay, since it is readable and convertible by blender (See [Cleaning Up the Scans](#cleaning-up-the-scans) for details).  
    The major downside is the restriction of scans, as they often have to be redone if the model was not scanned correctly.
- ([Android](https://play.google.com/store/apps/details?id=ai.polycam)) Qlone 3D Scanner: While costing 21.99€ it provides unlimited scans. It is the app I am using.
- ([iOS](https://apps.apple.com/de/app/trnio-3d-scanner/id683053382)) Trnio 3D Scanner: Costing only 4.99€ this might be a good option when using an iOS device.
- ([PC](https://www.3dflow.net/3df-zephyr-free/)) 3DF Zephyr Free: The biggest benefit is that it is free, but with the downside that the images must be transmitted to the pc first. The benefit of doing that is that the other apps require could-computing for mesh creation. Using Zephyr this can be done offline, which is useful if sensible data should be scanned.

    The greatest limitation is that a maximum of 50 images are allowed. This might seem many but it is recommended to use more, especially with larger objects. The restriction can be lifted by using the Lite or Full version, which comes at a price point at 149€(+VAT) or 3900€(+VAT) respectively.

## Tips for Scanning

When scanning the quality of the scan is greatly dependent on the amount and quality of images.

To achieve the best results try to do the following:

- Use a clean non-complex underground and background if possible (e.g. white table in a white room).
- Try to light up your room properly (not too dark, no hard light). If the lighting of your application is not too bad (e.g. very dark), also try to match that.
- Allow yourself to travel around the object or put the object on a pedestal than can be rotated easily.
- If the underside should als be scanned try to either hang it or impale the object with toothpicks.
- Make as many pictures as possible from every angle. This may range from 30 to hundreds depending on the size and complexity of your object and the restriction of you app.
- If your models might not look to good, make more (with the *exact* same setup), do a completely new scan or check your images try to remove bad ones (e.g. blurry, ...)

## Cleaning Up the Scans

When doing your first scan you will notice that the scan contains much more than just the model. Upon further inspection you will see that the model's mesh is way more complex(uneven) than it should be and it's textures seem to be stitched from hundreds of little patches. Un-optimized models will a big performance leak for your application and require cleanup and simplification.

It also might be also the case that the models should be converted in another format.

All of this can be easiest achieved by using [Blender](https://www.blender.org/download/).

*TODO*: Describe how to Cut out the model, stitch up the "bottom" hole, simplify the mesh, remap textures, change file type, ... . But I'm not a 3D artist._.
