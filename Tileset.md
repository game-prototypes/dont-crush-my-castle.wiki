_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Tileset stores and defines a set of [tiles](Tile) to be used when drawing a [map](Map) and checking tiles properties ([tile_type](Reference)), each map should have a pointer to a single tileset (different maps can point to the same tileset as long as the tiles ids are correct), with the [tile_id](Reference) is possible to access to that tile information through the Tileset.

###Definitions
Some definitions are given to use in the class (see all definitions and global variables in [Reference page](Reference))
* **tile_id** define the data type to store a tile id (the id referenced in a tileset and tilemap), currently defined as int.
* `const string tmx_tiletype_property="tiletype"` global variable, defines the name of the property where the tile_type will be defined on a tmx file _(currently unused)_

###Variables
**Private**
* `map<tile_id,tile> tile_list` stores all the [tiles](Tile), ordered by the tile_id (assigns one id per tile)
* `string name` name (if any) of the tileset
* `unsigned int tile_height` the height of a tile (in pixels)
* `unsigned int tile_width` the width of a tile (in pixels)

###Constructors
* `tileset()` default constructors, with empty name, and tile size equals to 0,0
* `tileset(string name,const ALLEGRO_BITMAP* bitmap,const vector<tile_type> & types,unsigned int width,unsigned int height,int ntiles=-1)` full constructor of a tileset, given by a name, a bitmap (which will be sliced into ntiles tiles with [slice_bitmap](Al Utils)), tiles types are given in the types vector, and each tile size is given with width and height, if ntiles<=0, it will generates all the possible tiles in the bitmap
* `tileset(const ALLEGRO_BITMAP* bitmap,const vector<tile_type> &types,unsigned int width,unsigned int height,int ntiles=-1)` same as full constructor but without a name (which will be an empty name by default) 

###Methods
**Public**
* `void clear()` erases all the data from tileset, this will destroy the tiles bitmap and set tiles size to 0
* `tile get_tile(tile_id id)` returns the [tile](Tile) defined by the [tile_id](Reference) (seriously, if you don't understand the description, go back to the [Documentation Page](Documentation)
