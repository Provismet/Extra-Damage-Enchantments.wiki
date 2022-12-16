# General
This mod allows datapacks to assign groups to any entity.

# Instructions
If you are not already, you will need to familiarise yourself with [datapacks](https://minecraft.fandom.com/wiki/Data_pack), specifically [how to edit tags](https://minecraft.fandom.com/wiki/Tag).

All tags used by this mod are in the `data/extra_de/tags/entity_types/` directory:
* `undead.json`
* `arthropod.json`
* `illager.json`
* `aquatic.json`
* `humanoid.json`
* `outerworldly.json`
* `arcane.json`
* `fungifloral.json`
* `beastly.json`

Unless you intend to remove values from tags (such as removing Players from the `humanoid` tag) it is recommended to set `replace: false` in your files. By doing this, your datapack will add values to Minecraft's understanding of the tag.

# Examples
View the [default tag contents](https://github.com/Provismet/Extra-Damage-Enchantments/tree/1.19/src/main/resources/data/extra_de/tags/entity_types) for an example of how to correctly add entities to tags.