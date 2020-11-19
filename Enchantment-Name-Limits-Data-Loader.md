When the [Name Enchanted Item](https://github.com/Commoble/looot/wiki/Name-Enchanted-Item) loot function applies a name to items with 1-2 enchantments, it generates a name based on the enchantments on that item.

Unlike the [Name Word Data Loader](https://github.com/Commoble/looot/wiki/Name-Word-Data-Loader), these names are primarily defined in lang files; the translation keys are generated from the enchantments, and are of the form:
* `enchantment.[namespace].[enchantment-name].[prefix/suffix].[level]`

Where
* [namespace] is the namespace of the enchantment (typically `minecraft` or the modid of the mod that added the enchantment)
* [enchantment-name] is the id of the enchantment, e.g. `bane_of_arthropods`
* [prefix/suffix] is either `prefix` or `suffix`
* [level] is the level of the enchantment, e.g. `4`

While looot natively supports all vanilla enchantments, mods often add more enchantments (and may raise the maximum level of existing enchantments). To prevent names with undefined translation keys from being generated, the Enchantment Name Limits data loader allows mods and modpacks to control the levels for which enchantment names can be generated.

# The Data Loader
Enchantment Name Limit files have the following json format:
```
{
	"replace": boolean, // optional, defaults to false
	"values": {entries} // map of string->integer entries
	// each entry is a map of enchantment ID to maximum name level, e.g. "minecraft:bane_of_arthropods": 4
}
```
These files have the following rules:
* Enchantment Name Limit files must be .json files
* Enchantment Name Limit files are loaded from `data/[namespace]/looot/enchantment_name_limits/`, where [namespace] is a modid or datapack namespace
* Subfolders are supported
* Enchantment name limit files located at `data/namespace/looot/enchantment_name_limits/subfolder/file.json` have the file ID `namespace:subfolder/file`
* Enchantment IDs listed must be valid enchantments; if an enchantment has not been registered for the given enchantment ID, the file will fail to load and an error will be logged
* Data files are loaded in datapack order
* If "replace" is false, the file's entries will be merged with the entries of previously-loaded files, such that the *highest* enchantment level among entries is used
* If "replace" is true, the file's entries will overwrite the entries of previously-loaded files with the same file ID, and all entries of previously-loaded files with this ID will be discarded
* If files with different file IDs define entries for the same enchantments, the highest-valued entry will be used, regardless of their "replace" value

# The Enchanted Item Namer and Enchantment Limit Entries
When the Name Enchanted Item function names an item with 1-2 enchantments, it uses the loaded enchantment name limit entries in the following ways:
* If an enchantment name limit is defined for the given enchantment, and the enchantment's level is less than or equal to the value of the highest name limit entry, then the item is named according to the enchantment's actual level
* If an enchantment name limit is defined for the given enchantment, but the enchantment's level is greater than the value of the highest name limit entry, then the item is named according to the highest level allowed by the name limit entries
  * e.g. the default datapack specifies `"minecraft:bane_of_arthropods": 5`. If somebody were to enchant level 7 bane of arthropods onto an item and generate a name for it, it would use the name for level 5 bane of arthropods instead (unless this name limit was raised via a mod or datapack)
* If an enchantment name limit is *not* defined for the given enchantment, then a random word from the [name word loaders](https://github.com/Commoble/looot/wiki/Name-Word-Data-Loader) is used.
  * Prefixes use `looot:all` from the prefix loader
  * Suffixes use `looot:unknown_enchantment` from the suffix loader

The intention behind the enchantment name limit loader is that mods that supply translation keys for new enchantments or higher-level enchantments can use this data loader to notify the enchanted item namer that it is allowed to use higher-level enchantment names. [For an example of an enchantment name limit json, refer to looot's json for vanilla enchantments here.](https://github.com/Commoble/looot/blob/1.16.4/src/main/resources/data/minecraft/looot/enchantment_name_limits/default.json)