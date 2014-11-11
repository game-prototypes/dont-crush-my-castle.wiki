Maps in Don't Crush My Castle are [TileMaps](Maps), this means that all the map is composed by simple images (called Tiles), each tile define a bitmap that will be used to draw the tile and a type that will define the kind of tile, also, each tile has an id defined in his (Tileset)[Tileset].

##Variables
**Public**
* `tile_type type` defines the type of tile (blocked,road,special or null_tile) as a _tile_type_ enum ([See Reference](Reference))

**Private**
* `ALLEGRO_BITMAP* bitmap` pointer to the bitmap (allegro_bitmap) that will be used to draw the tile