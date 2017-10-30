A filter is a worldgen function applied to the entire area of a level after the dungeon is generated.

## Structure

* Object
  * level : Integer or Array
    * Integer - 0-4
    * Array - of levels 0-4
  * name : String - Filter name

## Filter Types

* Vine - This is just random vines on all surfaces
* Cobweb - This creates clusters of cobwebs randomly on surfaces
* Mud - This replaces areas of the floor with patches of water and dirt, sometimes with mushrooms on.
* Wireframe - This creates a wireframe of the level, useful for debugging
