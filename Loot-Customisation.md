#Loot Rules

Loot rules are processed against chests assigned a matching Treasure type. The chest types are hard coded into the various bits of world generation built into the mod. This is mainly for thematic reasons. It wouldn't make much sense to find a food chest in a crypt for example.

## Loot Rule Structure

* Object
  * "type" : String (Treasure Type)
  * "loot" : Array (A list of Loot Items)
  * "each" : Boolean (If true, then this rule will add 'quantity' loot to each chest of this type. otherwise the specified 'quantity' will be distributed among all the chests of the type specified)
  * "level" : Integer (0-4 the dungeon level that this rule targets)
  * "quantity" : Integer (Number of items to add)

## Treasure Types

The following explains what's included in these chest types by default

* ARMOUR : A piece of armour and some consumables
* WEAPONS : A weapon and some consumables
* BLOCKS : A few stacks of blocks
* ENCHANTING : An enchanted book and some experience bottles
* FOOD : A few stacks of food
* ORE : A few stacks of ore
* POTIONS : A few stacks of potions
* STARTER : Pantaloons and other gubbins. Also the mod book.
* TOOLS : A tool and some ore
* SUPPLIES : Various bits and bobs, often includes seeds and saplings
* SMITH : A Tempered blade and some ore
* MUSIC : A record
* REWARD : Nothing by default. This is included in special reward rooms.
* EMPTY : Nothing. This chest is excluded from rules that target all chests.

## Weighted Loot

### Single
* Object: (A single item)
  * "data": Object
    * "name": String - Item/Block name
    * "meta": int - Item damage/metadata
    * "min": int - min stack size
    * "max": int - max stack size
    * "ench" : int - level of random enchants (same mechanism as enchanting table)
    * "nbt": Object or String
        * String - [NBT String](https://minecraft.gamepedia.com/Tutorials/Command_NBT_tags)
        * Object - [NBT](https://github.com/Greymerk/minecraft-roguelike/wiki/NBT)
  * "weight": int - numeric weight for randomization

### Multiple
* Object: (weighted list of loot)
  * "data" : Array
    * Object (Weighted Loot - Recursion)
  * "weight" : int - numeric weight for randomization
