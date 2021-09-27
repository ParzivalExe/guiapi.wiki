### From [Overview](Component-Overview)

The TeleportComponent teleports the Player to a specified Location of type `TeleportLocation` which is also given by the GuiAPI. This custom Location-Object supports to not only a static Location but also Locations relative to the player who clicked on the Component and even a mix of both. When clicked, this Component also closes the Gui.

## Implementation

The creation of the TeleportComponent itself is pretty easy and mostly the same as most other components:

```
ComponentMeta teleportMeta= new ComponentMeta("Teleport", new ItemStack(Material.ENDER_PEARL));
//manipulate teleportMeta here
TeleportLocation location = new TeleportLocation(null, 0, 0, 0);
StaticComponent teleportComponent= new StaticComponent(teleportMeta, location);
//manipulate teleportComponent here
gui.addComponent(teleportComponent);
```