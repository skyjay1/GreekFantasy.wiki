# Favor
Most of the favor settings are specified in the individual deity JSON files. Some settings can be tweaked in other ways.

## Command
The `/favor` command can be used to query or modify favor amounts. It has the following uses:
* `/favor add <targets> <deity> <amount> [levels|points]`
* `/favor set <targets> <deity> <amount> [levels|points]`
* `/favor set <targets> enabled (true|false)`
* `/favor set <targets> cooldown <amount>`
* `/favor query <target> <deity> [levels|points]`
* `/favor query <target> enabled`
* `/favor cap <target> <deity> <min> <max> [levels|points]`

`<deity>` is the namespaced id of a deity such as `"greekfantasy:hades"`

Setting favor enabled to `false` will prevent favor from changing and favor effects will not run for the specified player(s). 

## Config
The config file (`greekfantasy-common.toml`) determines the following:
* Whether favor depletes (tends toward zero) over time
* How quickly favor depletes 

## Favor Configuration Map
The entity favor configuration map is located at `data/greekfantasy/favor_configuration/favor_configuration.json`. This file allows datapacks to change which mobs are hostile/neutral or run away depending on a player's favor level. The format is as follows:

### Entity Favor Configuration
`entity_favor_configuration`: a list of mobs and some information about how they use favor levels
* `"modid:entityname"`: the name of the mob. Only living entities are allowed here.
  * `hostile`: (optional) the favor range that determines when the entity is hostile towards the player
    * `deity` ("modid:deityname"): the namespaced id of the deity
    * `minlevel` (number): the lowest level of favor that will cause the mob to be hostile
    * `maxlevel` (number): the highest level of favor that will cause the mob to be hostile
  * `flee`: (optional) the favor range that determines when the entity runs away from the player
    * `deity` ("modid:deityname"): the namespaced id of the deity
    * `minlevel` (number): the lowest level of favor that will cause the mob to run away
    * `maxlevel` (number): the highest level of favor that will cause the mob to run away
* Notes:
  * If a mob is normally hostile, including a "hostile" tag will cause it to be neutral when the player has a favor level outside of the given bounds
  * If a mob is normally neutral, including a "hostile" tag will cause it to be hostile when the player has a favor level inside the given bounds
  * If a mob is normally passive, including a "hostile" tag will do nothing.
  * The deity in the "hostile" tag does not need to match the deity in the "flee" tag
  * The "flee" attribute does not work reliably for flying creatures and only semi-works for passive creatures
  * `minlevel` can be greater than, less than, or equal to `maxlevel` and the correct level range will be inferred
* Example:
```
"entity_favor_configuration": {
  "minecraft:silverfish": {
    "hostile": {
      "deity": "greekfantasy:hades",
      "minlevel": -10,
      "maxlevel": 6
    },
    "flee": {
      "deity": "greekfantasy:hades",
      "minlevel": 7,
      "maxlevel": 10
    }
  }
}
```
The above example causes silverfish to _only_ be hostile when the player has a favor level with Hades of -10 to 6 (inclusive). When the player has a favor level with Hades of 7 or higher, silverfish will be neutral until attacked. Finally, silverfish will run away from players who have a favor level with Hades of 7 or higher.

### Enchantment Favor Configuration
Changes how some items are given to altars and the enchantments or items that are given in return.

`enchantment_favor_configuration`: a list of enchantments and some information about how they correspond to favor levels
* `"modid:enchantmentname"`: the name of the enchantment. Only some enchantments can be configured.
  * Accepted values: `"lord_of_the_sea_enchantment"`, `"flying_enchantment"`, `"fireflash_enchantment"`, `"daybreak_enchantment"`, `"raising_enchantment"`, `"apollo_bow"`, `"artemis_bow"`
  * The enchantment name is followed by a favor range:
    * `deity` ("modid:deityname"): the namespaced id of the deity
    * `minlevel` (number): the lowest level of favor that will cause the mob to be hostile
    * `maxlevel` (number): the highest level of favor that will cause the mob to be hostile
  * Example: 
```
"enchantment_favor_configuration": {
  "flying_enchantment": { 
    "deity": "greekfantasy:hermes",
    "minlevel": 10,
    "maxlevel": 10
  }
}
```

### Example Favor Configuration Map
Here is a full example of a valid favor configuration json. The file _must_ be located at `data/greekfantasy/favor_configuration/favor_configuration.json`
```
{
  "entity_favor_configuration": {
    "greekfantasy:centaur": {
      "hostile": {
        "deity": "greekfantasy:poseidon",
        "minlevel": -10,
        "maxlevel": -3
      }
    },
    "greekfantasy:gorgon": {
      "hostile": {
        "deity": "greekfantasy:poseidon",
        "minlevel": -6,
        "maxlevel": 8
      },
      "flee": {
        "deity": "greekfantasy:poseidon",
        "minlevel": 9,
        "maxlevel": 10
      }
    },
    "minecraft:iron_golem": {
      "hostile": {
        "deity": "greekfantasy:zeus",
        "minlevel": -9,
        "maxlevel": -4
      },
      "flee": {
        "deity": "greekfantasy:zeus",
        "minlevel": -10,
        "maxlevel": -10
      }
    },
    "minecraft:zombie": {
      "hostile": {
        "deity": "greekfantasy:hades",
        "minlevel": -10,
        "maxlevel": 9
      }
    }
  },
  "enchantment_favor_configuration": {
    "lord_of_the_sea_enchantment": { 
      "deity": "greekfantasy:poseidon",
      "minlevel": 10,
      "maxlevel": 10
    }
  }
}
```
The above example makes the following changes:
* Entity Favor Configuration:
  * Centaurs are hostile to players who have Poseidon favor level -3 or lower
  * Gorgons are hostile to players who have Poseidon favor level -6 to 8 (they are neutral to players who have Zeus favor level -7 and lower or 9 and higher)
    * Gorgons run away from players who have Poseidon favor level 9 or higher
  * Iron golems are hostile to players who have Zeus favor level -4 to -9
    * Iron golems run away from players who have Zeus favor level -10
  * Zombies are hostile to players who have Hades favor level 9 or lower (they are neutral to players who have Hades favor level 10)
* Enchantment Favor Configuration:
  * The "Lord of the Sea" enchantment can only be used by players who have Poseidon favor level 10. The enchantment is added to a Trident by giving the item to an Altar to Poseidon at favor level 10.

For more information, see [Datapack support: Deity](https://github.com/skyjay1/GreekFantasy/wiki/Deity)

### Golden Apple of Discord
The Golden Apple of Discord can be given to an altar to Aphrodite, Athena, or Hera. The player gains favor with their chosen deity and loses favor with the other two.
`apple_of_discord` (number): The amount of favor to give or remove