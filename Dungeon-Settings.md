Add customization files to config/roguelike_dungeons/settings/
Settings files can be named whatever you like. I tend to either use .txt or .json as the file extension.

## Structure
* "name" : String - required - "[domain:]path" if no domain is specified it is set to "default"
* "inherit" : Array - a list of other settings by name.
* "criteria" : Object - see [Criteria](https://github.com/Greymerk/minecraft-roguelike/wiki/Criteria)
* "exclusive" : Boolean - (default: false) - If this is set to false, then this setting will be applied on top of other settings. If true, it will be selected exclusively with other exclusive settings.
* "overrides" (currently unimplemented)
* "tower" : Object - see [Tower](https://github.com/Greymerk/minecraft-roguelike/wiki/Tower-Settings)
* "loot_rules" : Array - see [Loot](https://github.com/Greymerk/minecraft-roguelike/wiki/Loot-Customisation)
* "loot_tables" : Array -
* "layouts" : Array - see [layout#layouts](https://github.com/Greymerk/minecraft-roguelike/wiki/Layout#layouts)
* "num_rooms" : Array - see [layout#num_rooms](https://github.com/Greymerk/minecraft-roguelike/wiki/Layout#num-rooms)
* "scatter" : Array - see [layout#scatter](https://github.com/Greymerk/minecraft-roguelike/wiki/Layout#scatter)
* "rooms" : Array - see rooms
* "secrets" : Array - see secrets
* "themes" : Array - see [themes](https://github.com/Greymerk/minecraft-roguelike/wiki/Themes)
* "segments" : Array - see segments
* "spawners" : Array - see [spawners](https://github.com/Greymerk/minecraft-roguelike/wiki/Spawner-Settings)

