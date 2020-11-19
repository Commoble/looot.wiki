The [Name Enchanted Item](https://github.com/Commoble/looot/wiki/Name-Enchanted-Item) loot function generates random names for items with at least three enchantments. Additional words for the name generator can be provided via datapacks.

# Name Word JSON Files
Looot loads name word data from three folders per namespace:
* `data/[namespace]/looot/namewords/prefixes/`
* `data/[namespace]/looot/namewords/nouns/`
* `data/[namespace]/looot/namewords/suffixes/`

(where [namespace] is a modid or datapack namespace)

Whenever a random name is generated, two words are generated in one of the following combinations, with equal weight:
* [prefix] [noun]
* [prefix] [suffix]
* [noun] [noun]
* [noun] [suffix]

Name word files have the following json format, similar to a tag file:
```
{
	"replace": boolean, // optional, defaults to false
	"values": [list of strings]
}
```

These files have the following rules:
* Name word files must be .json files
* Subfolders in the data folders listed above are allowed
* A name word file at e.g. `data/namespace/looot/prefixes/subfolderA/subfolderB/filename.json` has the file ID `namespace:subfolderA/subfolderB/filename`
* Each of the three data folders has its own data loader that maintains files separately
* Data files are loaded in datapack order
* If "replace" is false, then the file's values will be added to the existing values for that file ID
* If "replace" is true, then the file's values will overwrite and replace the existing values for that file ID
* Translation keys are generated for each word in the file
* A translation key for a given word in a file at `data/namespace/looot/prefixes/subfolderA/subfolderB/filename.json` will be `namespace.looot.prefixes.subfolderA.subfolderB.filename.word`

# Words, Names, File IDs, and Tags
* When a random name is generated for an item, the word for a prefix, noun, or suffix is randomly selected from a pool of words relevant to that item.
* This pool of words is assembled by the tags that the item belongs to.
* For each item tag that the item belongs to, the name words specified by files with the same file ID as that tag are added to the pool.
  * For example, if an item belonged to the "forge:weapons/wooden" tag, then a prefix word file with the file ID "forge:weapons/wooden" would have its words included in the word pool for the prefixes.
* The relevant "all" word list is also added to the pool, regardless of the item (see below for more details on the "all" word lists)
* A word is then randomly selected from this pool, all words having equal weight.

# Special File IDs
* `looot:all` word lists are used for all items, regardless of the item's tags. The prefixes, nouns, and suffixes folder each have a separate word list with this file ID.
* The prefix loader's `looot:all` word list is also used to generate prefixes for items with 1-2 enchantments if the prefix enchantment is not known to the enchantment namer.
* The suffix loader's `looot:unknown_enchantment` word list is used to generate suffixes for items with 1-2 enchantments if the suffix enchantment is not known to the enchantment namer.