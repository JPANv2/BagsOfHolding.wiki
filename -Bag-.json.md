Each Bag has a unique Bag Config identified by <Bag's name>.json.
These configs are mostly similar in nature for each bag class.

# Bag usage Options

##  "disableBag"

If the bag should have its recipe removed from the game. Setting this to true will make the bag unavailable without the use of a cheat (Like Cheat Sheet's item Spawner). In that case, the bag itself will be useable as normal. This only disables the recipe.

* Defaults to false

## "leftClickOnFloor"

If the player can left-click the with the bag in the air to dump all of its contents onto the floor.

* Defaults to true

## "leftClickOnChest"

If the player can left-click with the bag in a chest in range (Or a Magic Storage Heart or Access) and dump as much as it can of its contents into the chest/storage.

* Defaults to true

# "leftClickOnPiggyBank"

If the player can left click with the bag in a piggy bank, safe or Defender's forge to store as much of its contents into them as possible.

* Defaults to true

## "coinPickup" (True Omni Bag only)

If the bag will try and pickup coins from the floor. Disable it if you are using an item that automatically picks up coins for you.

* Defaults to true

# The Order List

This one of the two most important options in a bag config. It is basically a list of TagID of the items the bag is capable of storing. 

While this option is present on most bags, only base Bags will actually use it. Collective bags like the Omni Bag, Nature Bag and Fishing Bag will always use the list of all component bags.

In the True Omni Bag, this option is replaced with a "blacklist" option, to keep items you don't want stored out of the bag.

## Maintaining the Order List

While I tried my best to include as many mods as possible in the default order List, it is natural that I missed a lot of mods, and newer ones will keep popping up with new ores, woods and the like. As such I request that the community help maintaining the Order list for the various bags. Simply post on the Terraria forums thread or open a issue right here with the TagIDs of the new bag-able items, and I will add them in future versions of the mod.

Because order lists may change radically from person to person (reusing bags for other items, for example, or private mod items), the order list will not update itself when a new version of the mod is reloaded. In case the new contents are needed (and desired), simply go to the bag you wish to update and delete the "order" list from the config. The mod will then generate a new one with the defaults.

# The NoPickup List

This list is the second most important option in each individual bag. All bags (including True Omni Bag and the Collective Bags) use their own. 

This list of TagIDs tell the Bag which items it can store but not pickup from the floor. As such it is possible to have a bag capable of storing an item, but not automatically pick it up if on grab range.

I recommend adding "3822" (Old one's army Mana Crystals) to the "noPickup" list of the True Omni Bag, to allow for easy use of turrets from that event.