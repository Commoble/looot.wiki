The `looot:name_enchanted_item` function randomly generates a name for an enchanted itemstack and applies the name to the itemstack.

If the given itemstack has no enchantments, then no name is generated or applied.

If the given itemstack has one or two enchantments, a name is generated from the enchantments on the item, with cyan text.

![Redeeming Fishing Rod of the Siren](https://media.forgecdn.net/attachments/323/447/redeeming_fishing_rod_of_the_siren.png)

If the given itemstack has three or more enchantments, a name is generated randomly from words defined in nameword datapacks, with purple text.

![Grave King](https://media.forgecdn.net/attachments/thumbnails/323/448/310/172/grave_king.png)

This loot function can be used in a standard loot table function block, and takes no additional arguments.

```
{
	"function": "looot:name_enchanted_item"
}
``` 

Further documentation on loot table jsons and loot table functions can be found here:
https://minecraft.gamepedia.com/Loot_table