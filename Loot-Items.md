

## Basic Loot item

* Object: 
  * "name": String - Item/Block name
  * "meta": int - Item damage/metadata
  * "min": int - min stack size
  * "max": int - max stack size
  * "ench" : int - level of random enchants (same mechanism as enchanting table)
  * "nbt": Object or String
    * String - [NBT String](https://minecraft.gamepedia.com/Tutorials/Command_NBT_tags)
    * Object - [NBT](https://github.com/Greymerk/minecraft-roguelike/wiki/NBT)
  
## Builtin Randomizers

### Mixture

* Object:
  * Type: String - "mixture"
  * Name: String - Mixture name

* VILE: Random effects
* LAUDANUM: Regen, nausia, fatigue, weakness, slowness
* TEQUILA: Strength, fatigue
* MOONSHINE: Damage, blindness, resistance
* ABSINTHE: Poison, night vision, jump
* RAGE: Strength, blindness, wither
* STOUT: Regen, resistance, saturation
* STAMINA: Saturation, jump, resistance
* NECTAR: resistance, health
* COFFEE: Mining, run speed
* AURA: glowing

### Armour, Weapon, Tool

* Object
  * type: String - "armour" or "weapon" or "tool"
  * level: Integer - 0-4 

### Specialty

* Object
  * type: String - "specialty"
  * equipment: String - "sword"
  * 



