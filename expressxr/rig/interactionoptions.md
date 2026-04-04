# InteractionOptions

Enum in [ExPresSXR.Rig](./expressxr.rig.md)

Inherits from `System.Enum`

## Summary


Options for configuring available interactions. 


```csharp
public enum InteractionOptions
{
    Nothing = 0,
    Near = 1 << 0,
    Far = 1 << 1,
    FarAnchorControl = 1 << 2,
    FarPullCloser = 1 << 3,
    FarUi = 1 << 4,
    Poke = 1 << 5,
    PokePointOnHover = 1 << 6,
    PokeUi = 1 << 7,
    UiScrolling = 1 << 8
}
```

## Members

|Name|Description|
|:---|:---|
|[Far](./expressxr.rig.interactionoptions.far.md)|Interact with objects from a far using a ray.|
|[FarAnchorControl](./expressxr.rig.interactionoptions.faranchorcontrol.md)|Allow moving, rotating and scaling held objects via ray.|
|[FarPullCloser](./expressxr.rig.interactionoptions.farpullcloser.md)|Held objects via ray can be pulled closer to allow grabbing.|
|[FarUi](./expressxr.rig.interactionoptions.farui.md)|Interact with UI elements from a far using a ray.|
|[Near](./expressxr.rig.interactionoptions.near.md)|Interact with nearby objects by grabbing them.|
|[Nothing](./expressxr.rig.interactionoptions.nothing.md)|No interaction options are enabled.|
|[Poke](./expressxr.rig.interactionoptions.poke.md)|Interact with object by touching/poking them.|
|[PokePointOnHover](./expressxr.rig.interactionoptions.pokepointonhover.md)|Alters the pose of the hand to a poke gesture when hovering a valid object.|
|[PokeUi](./expressxr.rig.interactionoptions.pokeui.md)|Interact with UI elements by poking them.|
|[UiScrolling](./expressxr.rig.interactionoptions.uiscrolling.md)|Allow scrolling UI elements, preventing turning and teleport in the meantime.|

