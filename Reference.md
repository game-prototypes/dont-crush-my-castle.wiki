###Types references
Some types are defined in _Don't Crush My Castle_, here is a small reference to those types:

* **log_type**: enumeration with the different types of logs (comment,warning,err,fatal_error) defined in [Debug Log](Debug Log)

* **tile_type**: enumeration that defines the different kinds of [tiles](Tile) (cells in the [map](MAPS)), which can be blocked,road,ground or special, defined on [Tile](Tile), a tile_type could be blocked,road,ground,special or null_tile

* **tile_id**: define the data type for a tile id (the id referenced in a [tileset](Tileset) and tilemap), currently defined as int