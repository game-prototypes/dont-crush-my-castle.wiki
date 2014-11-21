_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_
###Overview
Don't Crush my Castle is a tiled-based tower defense game, so all the maps in the game are made from squared [cells](Tile) where all objects, enemies and buildings are placed.

For the creation of new maps, the application [Tiled](https://github.com/bjorn/tiled) will be used, this means that Don't Crush My Castle will work with tmx maps. Also, it is expected to add random map creation to Don't Crush my Castle as well as quick an easy maps and textures import.

To see the latest features [click here](https://github.com/demiurgosoft/dont-crush-my-castle/tree/development/lib/map)

All code involving maps is placed under [lib/map directory](https://github.com/demiurgosoft/dont-crush-my-castle/tree/Development/lib/map), a map is basically a matrix with an index to a [Tile](Tile) in each position, the class Tilemap representing a map is implemented in the files [tilemap.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/lib/map/tilemap.h) and [tilemap.cpp](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/lib/map/tilemap.cpp)

_Before reading more about maps, remember to check the pages about [tiles](Tile) and [tilesets](Tileset) as well as the [reference](Reference)_

###Variables
**Private**
* `vector< vector<tile_id> > background` the matrix (STL vectors) of tile_id ([See reference](Reference)), background defines the tilemap itself, placing the tiles in the position of the matrix
* `vector< vector<bool> > foreground` same as background (foreground and background should have the same size) foreground represent the empty or occupied tiles in the map as a matrix of booleans, being true occupied and false empty
* `vector< vector<int> > path_map` each ground tile connected to the destination has an integer value over 0 (-1 all ground or unconnected road tiles), being 0 the final destination(wall) and each number the distance (in tiles) to the closest destination tile
* `string name` name (if any) of the map
* `tileset *tiles` pointer to the [tileset](Tileset) which will be used to draw the map

###Constructors
* `tilemap()` default constructor
* `tilemap(const string &name,const vector< vector<tile_id> > &background,tileset *tiles)`full constructor with a name, a matrix of tile_id and a pointer to a [tileset](Tileset), foreground with the same size as background will be automatically generated, with all the tiles to 0 (empty) by default
* `tilemap(const vector< vector<tile_id> > &background,tileset *tiles)` same as before, but the map will have an empty name
  
###Methods
**Public**
* ~~`void loadtmx(const string &filename)`~~ loads a map from a tmx file (not implemented yet)
* `void clear()` clear all the map info except the tileset
* `void occupy_tile(unsigned int x,unsigned int y)` set tile in position x,y to occupied
* `void occupy_section(unsigned int x,unsigned int y,unsigned int width,unsigned int height)` set all tiles in the given section to occupied
* `void free_tile(unsigned int x,unsigned int y)` set given tile to empty
* `void free_section(unsigned int x,unsigned int y,unsigned int width,unsigned int height)` set given section to empty
* `unsigned int get_width() const` returns the width of the map (in [tiles](Tile))
* `unsigned int get_height() const` returns the height of the map (in [tiles](Tile))
* `string get_name() const` returns the name of the map
* `bool empty_tile(unsigned int x,unsigned int y) const` returns true if the tile in position (x,y) is empty
* `bool empty_section(unsigned int x,unsigned int y,unsigned int width,unsigned int height) const` return true if all the tiles in the section of the given size (width x height) starting from position (x,y) (included) are empty, if the section (or part of it) is out of bounds return false
* `tile_id get_tile_id(unsigned int x,unsigned int y) const` returns the id of the tile in position (x,y) ([See reference](Reference))
* `tile_type get_tile_type(unsigned int x,unsigned int y) const` returns the [type of the tile](Reference) in position (x,y)
* `void draw_tilemap() const` draw the tilemap in the target bitmap, using the tiles stores in the tileset

**Private**
* `void init_matrix(int width,int height)` initializes foreground matrix and path_map to given size and with all elements to 0 (empty) and -1 respectively
* `void update_path_map(vector< pair<unsigned int,unsigned int> > destination)` updates path_map with the current background map and the given tiles as destinations
* `bool in_matrix(unsigned int x,unsigned int y)` return true if the given position is within the range of the map matrix
* `void check()` check that the class is working properly, reporting through [debug_log](Debug Log)