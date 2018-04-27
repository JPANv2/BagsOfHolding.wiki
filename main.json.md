This json contains the common configuration options to the mod.

# Bag Location Options 

The first four options determine where the game will check for the bags.

## "checkNormalAccessoriesForBags"

If the Accessory slots should be checked for the bags. Bags will pickup items if placed in an accessory slot.
* Defaults to true

## "checkSocialAccessoriesForBags"

If the social (vanity) accessory slots should be checked for the bags. This will allow bags in the vanity slot to pickup items, regardless of if you have a mod to make those slots count towards stats or not. Regardless if you have a mod like Antisocial, you will still need to set this to true to have bag functionality in the social (vanity) slots.

* Defaults to false

## "checkHotbarForBags"

If the bags placed in the hotbar (0-9 numbered slots) should pickup items. Meant to be used when you want to have the bags pickup items from the inventory, but not the whole inventory.

* Defaults to false

## "checkInventoryForBags"

If the bag should work when placed anywhere in the inventory, except on the hotbar (0-9 slots).

* Defaults to false,

## Combining bag placement options

Each of the above options allow for a specific behavior, but they can be combined to achieve any set of results.
For Example, setting all of the above to true will allow the bags to pickup items from anywhere on the inventory, except if they are being held with the mouse. Setting only "checkSocialAccessoriesForBags" to true and all others to false make the bags only pickup items when they are in the vanity accessory slots. All combinations are valid.

The priority for bag check is the same as the order here presented, so if you have all options to true, it will check accessories, vanity Accessories , Hotbar and remaining Inventory, in that order.

# Global Pickup options
These options allow you to change the default pickup options a bit, affecting all bags.

## "tryPlaceItemInInventory"

If this option is enabled, the mod will first check if you have an existing stack of the same items in your inventory before trying to add the item to the bag, and ignoring the bag until the item in the inventory is near full stack.
This option is now on by default, and should come in handy when trying to track down specific quantities of certain items or when correcting mistakes while building.

* Defaults to true

## "playSoundOnPickup"

Merely a cosmetic feature, this allows for the "Grab" sound to be played when items are picked up to the bag. It even should play the specific sound for coins, too.

* Defaults to false

# Debug Options

Currently this mod adds only one debug option, but is nearly essential to add modded items to the bag's order lists.

## "displayTagOnTooltip"

This option displays on any item's last tooltip line the TagID of that item, which is a number for Terraria native items and a "<ModName>:<ItemName>" for modded items. Think of it as an alternative to "What Mod Is It From?" 

For modded items, the ModName is the name of the Mod as recognized by ModLoader.GetMod(), and ItemName is the name of the item as recognized by Mod.ItemType(), both of which are usually the Class names.

* Defaults to false