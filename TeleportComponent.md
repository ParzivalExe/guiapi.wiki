### From [Overview](Component-Overview)

The TeleportComponent teleports the Player to a specified Location of type `TeleportLocation` which is also given by the GuiAPI. This custom Location-Object supports to not only a static Location but also Locations relative to the player who clicked on the Component and even a mix of both. When clicked, this Component also closes the Gui.

## Implementation

The creation of the TeleportComponent itself is pretty easy and mostly the same as most other components:

```plaintext
ComponentMeta teleportMeta= new ComponentMeta("Teleport", new ItemStack(Material.ENDER_PEARL));
//manipulate teleportMeta here
TeleportLocation location = new TeleportLocation(null, 0, 0, 0);
StaticComponent teleportComponent= new StaticComponent(teleportMeta, location);
//manipulate teleportComponent here
gui.addComponent(teleportComponent);
```

As you can see, for the `TeleportComponent` we need the final Position to teleport to as a `TeleportPosition`-Object and because of this, it adds a bit more complexity to this component than the first once we had so far. The `TeleportLocation` is generally made out of the exact same variables as a normal `Location` in Bukkit, meaning: `World world`, `double x`, `double y`, `double z`, `float yaw` and `float pitch`. 

The special part of this custom object is, that everyone of these variables can also be used relative to the position of the player who gets teleported to this position. Therefore almost every variable has an accompanying `boolean` with the prefix `relative...` so: `boolean relativeX`, `boolean relativeY`... The only exception to this is the `world`. Here you simply have to give `null` and the relative world the player is in right now will be used.

Even if you set one of these values to relative (again excluding the `world`), you can still give values over the variables (`x`, `y`...) which would then act as an offset to the relative position of the player. 

As an example, here is a `TeleportLocation` which would teleport a player 10 blocks up: 

`TeleportLocation location = new TeleportLocation(null, 0, true, 10, true, 0, true);`

The constructor used has the following syntax: `TeleportLocation(World world, double x, boolean relativeX, double y, boolean relativeY, double z, boolean relativeZ) {...}`