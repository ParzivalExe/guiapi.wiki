### From [Overview](Component-Overview)

As most components GetItemComponent also gives away it's function in it's name. With this Component you can give the player who clicked one or more items into his Inventory. You can specify where exactly this item should be located in his Inventory and if these items should also be added and override if there is already another item present in this slot already.

## Implementation

Like the TeleportComponent, the GetItemComponent is pretty simple to implement as a component itself as well, but you do need to understand how to use it's DataObject, in this case the `InvItemStack`. But first, the general code for this Component:

```
ComponentMeta getItemMeta = new ComponentMeta("GetEquipment", new ItemStack(Material.STORAGE_MINECART));
//manipulate getItemMeta here

ArrayList<InvItemStack> items = new ArrayList<InvItemStack>();
//add InvItemStacks to ArrayList
items.add(new InvItemStack(Material.DIAMOND_BOOTS, 1, (short) 400, (byte) 0, InvItemStack.POSITION_BOOTS));
items.add(new InvItemStack(Material.DIAMOND_LEGGINGS, 1, (short) 450, (byte) 0, InvItemStack.POSITION_LEGGINGS));
items.add(new InvItemStack(Material.DIAMOND_CHESTPLATE, 1, (short) 500, (byte) 0, InvItemStack.POSITION_CHESTPLATE));
items.add(new InvItemStack(Material.DIAMOND_HELMET, 1, (short) 300, (byte) 0, InvItemStack.POSITION_HELMET));
items.add(new InvItemStack(Material.DIAMOND_SWORD, 1, (short) 1500, (byte) 0, 0));
items.add(new InvItemStack(Material.GOLDEN_APPLE, InvItemStack.POSITION_UP_OFFSET + 13));

GetItemComponent getItemComponent = new GetItemComponent(getItemMeta, items);
//manipulate getItemComponent

gui.addComponent(getItemComponent);
```

Now lets focus our attention on how to use the `InvItemStack`. As you can see there are different Constructors available. The easiest one would probably be a simple public `InvItemStack(ItemStack itemStack, int invPosition) {...}` but as all the more simple once are pretty self-explanatory once you understand the most complex one, I will only focus on it. 

So, let's take a closer look at `InvItemStack`. You can see, that the first argument let's you give the `material` (or `type`) of the Item. After that we have the `amount` of this Item, then the `durability` (the higher this number, the more damage this item has already gotten although every item has it's own maximum durability value) and then the `data` (for Items like colored Wool important). So far so similar to a normal `ItemStack` from Bukkit, but now we come to the special part: The `Position` inside our Inventory:

Here, generally, you have to give an int for the `Position` inside a players inventory. `0` for example would land in the low-inventory (the one you see all the time) in the first position. Once we go though all 9 of these position we start at the top of the upper inventory (the one you have to press E to see). To make it a bit easier to read you can also simply use the value `InvItemStack.POSITION_UP_OFFSET` plus the position starting in the left top where you want the item to be. In your example the `InvItemStack.POSITION_UP_OFFSET + 13` would translate to a final int-value of `22`.

And finally there are the slots for Armor. Here we can simply use `InvItemStack.POSITION_BOOTS | POSITION_LEGGINGS ...` as you can see demonstrated in your example.

---

In addition we also have two fields inside the GetItemComponent itself we need to explain quickly. 

First, there is the `boolean overrideInInv`, which determines weather an item can still be placed into it's intended position, even if there is already an item at that same position (in which case it would destroy this item and take it's place). The default for this field is `overrideInInv = true`, meaning, that items could be overwritten.

The second field is (like for many Components) `boolean closeGui`, which determines, weather the Gui should be closed once the player has interacted once with the Item. The default for this field is `closeGui = true`.

---

That was a longer explanation, hope it still was at least somewhat understandable. If you are still a bit confused, maybe it is a good idea to simply play around a bit with this component and look at the results.