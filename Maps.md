_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_
###Overview
Don't Crush my castle is a tiled-based tower defense game, so all the maps in the game are made from cells where all objects, background and buildings are placed.

For the creation of new maps, the application [Tiled](https://github.com/bjorn/tiled) will be used, this means that Don't Crush My Castle will work with tmx maps.Also, it is expected to add random map creation to Don't Crush My Castle as well as quick an easy maps and textures import.

To see the latest features involving maps [click here](https://github.com/demiurgosoft/dont-crush-my-castle/tree/Maps)

All code involving maps is placed under [lib/map directory](https://github.com/demiurgosoft/dont-crush-my-castle/tree/Maps/lib/map), a map is basically a matrix with an index to a [Tile](Tile) in each position, the class Tilemap representing a map is implmented in the files [tilemap.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/Maps/lib/map/tilemap.h) and [tilemap.cpp](https://github.com/demiurgosoft/dont-crush-my-castle/blob/Maps/lib/map/tilemap.cpp)

_Before reading more about maps, remember to check the pages about [tiles](Tile) and [tilesets](Tileset) as well as the [reference](Reference)_

###Variables
**Private**
* `vector< vector<tile_id> > background` the matrix (STL vectors) of tile_id ([See reference](Reference)), background defines the tilemap itself, placing the tiles in the position of the matrix
* `vector< vector<bool> > foreground` same as background (foreground and background should have the same size) foreground represent the empty or occupied tiles in the map as a matrix of booleans, being true occupied and false empty
* `string name` name (if any) of the map
* `tileset *tiles` pointer to the [tileset](Tileset) which will be used to draw the map

###Constructors
* `tilemap()` default constructor  
  
###Methods
**Public**
* `void clear()` clear all the map info except the tileset
* `unsigned int get_width()` returns the width of the map (in [tiles](Tile))
* `unsigned int get_height()` returns the height of the map (in [tiles](Tile))
* `string get_name()` returns the name of the map
* `bool occupied_tile(unsigned int x,unsigned int y)` returns true if the tile in position (x,y) is occupied
* `tile_id get_tile_id(unsigned int x,unsigned int y)` returns the id of the tile in position (x,y) ([See reference](Reference))
* `tile_type get_tile_type(unsigned int x,unsigned int y)` returns the [type of the tile](Reference) in position (x,y)
* `void draw_tilemap()` draw the tilemap in the target bitmap, using the tiles stores in the tileset

**Private**
* `void init_matrix(int width,int height)` initializes both foreground and background matrixes, erasing all the elements (if any), resizing both matrixes and setting foreground to 0 (empty)
* `void check()` check that the class is working properly, reporting through [debug_log](Debug Log)