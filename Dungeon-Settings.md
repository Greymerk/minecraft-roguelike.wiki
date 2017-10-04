Add customization files to config/roguelike_dungeons/settings/
Settings files can be named whatever you like. I tend to either use .txt or .json as the file extension.

## Structure
* Object
  * "name" : String - required field - can be whatever you want, but make it unique or you'll overwrite previous settings files with the same name.
  * "namespace" : String - optional - used to help avoid collisions. if a namespace is not specified then it will default to 'default'. If a setting is referenced without a namespace (as through "inherit"), it will be assumed to exist in the 'default' namespace
  * "inherit" : Array - optional field - a list of inherited previous settings.
     * String - [namespace:]name - ("foo:bar" where foo is the namespace, and bar is the name. Or just "bar" which is the same as "default:bar")
  * "criteria" : Object - see [Criteria](https://github.com/Greymerk/minecraft-roguelike/wiki/Criteria)
  * "exclusive" : Boolean - optional (defaults to false) - If this is set to false, then this setting will be applied on top of other settings. If true, it will be selected exclusively with other exclusive settings.
  * "tower" : Object - optional - see [Tower](https://github.com/Greymerk/minecraft-roguelike/wiki/Tower-Settings)
  * "overrides" : Array (Setting Types) - optional
    * String (LOOT, LOOTRULES, SECRETS, ROOMS, THEMES, SEGMENTS, SIZE, GENERATORS)
  * "loot_rules" : Array - optional - 
    * Object - see [Loot](https://github.com/Greymerk/minecraft-roguelike/wiki/Loot-Customisation)
  * "levels" : Object - (optional)  
    * "0" to "4" or "all" : Object - see [Level Setting](https://github.com/Greymerk/minecraft-roguelike/wiki/Level-Settings)
