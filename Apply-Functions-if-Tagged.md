The `looot:apply_functions_if_tagged` loot function applies a given list of loot functions to an item if an item belongs to a given item tag.

(This can't be done via a simple "has_tag" condition, as loot conditions do not have access to the itemstack itself.)

The format for this loot function is as follows:

```
{
	"function": "looot:apply_functions_if_item_has_tag", // tells the loot table loader which function this is
	"tag": "namespace:tagname", // the namespaced ID of the tag to check
	"functions": [list of {loot function object}s] // the functions that will be applied if the item belongs to the given tag
}
```

Refer to the loot table specification here for more information on loot table functions in general: 
https://minecraft.gamepedia.com/Loot_table

An example of a complete loot table that uses this tag:

```
{
	"type": "minecraft:block",
	"pools": 
	[
		{
			"rolls": 1,
			"entries": 
			[
				{
					"type": "minecraft:loot_table",
					"name": "loootexamplemod:subtables/weapons",
					"functions":
					[
						{
							"function": "looot:apply_functions_if_tagged",
							"tag": "forge:weapons/wooden",
							"functions":
							[
								{
									"function": "minecraft:set_name",
									"name":
									{
										"text": "Yep, it's wood",
										"color": "green"
									}
								}
							]
						}
					]
				}
			]
		}
	]
}
```