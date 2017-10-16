Rooms are spawned at corridor intersections, but also as secret rooms off of corridor segments.

## Structure

* Object
  * name : String - Room name
  * type : String - "single", "random", or "secret"
    * single : will spawn once
    * random : will be selected using weighted randomness
    * secret : will be added if space is found behind a corridor segment that supports secret rooms
  * level : Integer or Array
    * Integer - 0-4
    * Array - of levels 0-4
  * count : Integer - for "single" or "secret" (default 1)
  * weight : Integer - for "random" (default 1)

## Room List

*  BRICK - small room with a spawner and chest
*  CREEPER - small room with a creeper spawner and TNT
*  CRYPT - Large room with tombs and many skeleton/zombie spawners
*  ENCHANT - Small room with enchanting table
*  ENDER - Obsidian room with enderman spawner
*  FIRE - Large room with fireplaces in the corners
*  MUSIC - Medium size room with juke box and music chest 
*  NETHER - small room with spawners in corners
*  NETHERFORT - Large room with obsidian pillars and spawners
*  PIT - Small room with pit that goes down to bedrock
*  PRISON - large room with jail cells
*  SLIME - Sewer drain room with water
*  SMITH - Secret room with anvil, smelters and smith chest
*  SPIDER - small room with spider webs and cave spider spawner
*  CAKE - small room with wood walls and cake
*  LAB - medium size room with brewing stand
*  CORNER - tiny room with nothing
*  MESS - medium size room with food chests and "tables"
*  AVIDIA - dojo by [AvidiaZEN](https://twitter.com/AvidyaZEN)
*  BTEAM - [bteam hideout](https://www.youtube.com/watch?v=Duz7WsdthSQ) by [generikb](https://twitter.com/generikb)
*  OSSUARY - large room with skulls
*  OBSIDIAN - large room with several chests and many spawners
*  STORAGE - medium sized room with supply chests
*  FIREWORK - secret room with firework launchers
*  BEDROOM - secret room with bed and starter chest
*  REWARD - room with a reward chest in the middle
*  LIBRARY - room with book shelves, desks, and light
*  DARKHALL - large room with high ceiling
*  PYRAMIDTOMB - room with quartz tomb in the middle
*  PYRAMIDSPAWNER - small room with spawner and chest
*  PYRAMIDCORNER - tiny empty room
*  BLAZE - room with obsidian encased blaze spawner over lava pit
