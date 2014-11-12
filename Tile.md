_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Maps in Don't Crush My Castle are [TileMaps](Maps), this means that all the map is composed by simple images (called Tiles), each tile define a bitmap that will be used to draw the tile and a type that will define the kind of tile, also, each tile has an id defined in his [Tileset](Tileset).
Tile class is defined on [tileset.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/Maps/tileset.h)

**Types of Tiles**   
Tiles are defined with a tile_type enum ([See Reference](Reference)), which defines the behaviour of the tile in-game, the different types are:
* _blocked:_ defines a tile where it is not allowed to build anything, enemies can't pass through blocked tiles
* _road:_ defines a tile where player can't build anything, enemies will pass through these tiles, and there must be a connection of road tiles between spawner and castle (this may change in the future)
* _ground:_ player can build towers on these tiles and enemies won't walk over ground tiles (this may change in the future, with two different ground tiles)
* _special:_ defines a special tile which will be handled in a special way, not behaviour is defined
* _null_tile:_ (default value)tile with no behaviour assigned,usually this type is assigned in case of error when creating or loading tiles (for a correct use of tiles with no behaviour assigned, special type should be used)

###Variables
**Public**
* `tile_type type` defines the type of tile (blocked,road,special or null_tile) as a _tile_type_ enum ([See Reference](Reference))

**Private**
* `ALLEGRO_BITMAP* bitmap` pointer to the bitmap (allegro_bitmap) that will be used to draw the tile **it is heavily recommended to assign only one tile for each bitmap, avoiding duplicated pointers, because the bitmap will be destroyed when the tile is destroyed** (and we don't like null pointers)

###Constructors
* `tile()` default constructor, defines a tile with null type
* `tile(tile_type type,ALLEGRO_BITMAP *bitmap)` constructor with type and bitmap

###Destructors
* `~tile()` destroys the bitmap of the tile calling to al_destroy_bitmap function of [Allegro](https://github.com/liballeg/allegro5). It's recommended to assign an exclusive bitmap per tile to avoid destroying bitmaps still in use. al_destroy_bitmap will not do anything if pointer to bitmap is null

###Methods
**Public**
* `void draw(float x,float y)` draws tile in x,y position (this method uses al_draw_bitmap, so the tile will be drawn on the target bitmap defined by al_set_target_bitmap)
* `draw_resized(float x,float y,unsigned int width,unsigned int height)` same as draw, but it will resize the bitmap to given size before drawing