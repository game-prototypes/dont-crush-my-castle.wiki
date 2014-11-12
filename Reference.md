_Or How I Learned to Stop Worrying and Love the Bomb_

###Types reference
Some types are defined in _Don't Crush My Castle_, here is a small reference to those types:

* **log_type**: enumeration with the different types of logs (comment,warning,err,fatal_error) defined in [Debug Log](Debug Log)

* **tile_type**: enumeration that defines the different kinds of [tiles](Tile) (cells in the [map](MAPS))(blocked,road,ground or special) defined on [Tile](Tile)

* **tile_id**: define the data type for a tile id (the id referenced in a [tileset](Tileset) and [tilemap](Tilemap)), currently defined as int in [Tileset](Tileset)

###Global Variables
* `const string tmx_tiletype_property="tiletype"` defines the name of the property where the tile_type will be defined on a tmx file, defined in [Tileset](Tileset)

###Other definitions
* **empty_tile**: boolean value defined as 0(false) representing an empty tile on foreground [map](Maps)
* **occupied_tile**: boolean value define as 1(true) representing an occupied tile on foreground [map](Maps)