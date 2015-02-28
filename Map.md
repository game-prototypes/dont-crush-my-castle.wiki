_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_
###Overview
Don't Crush my Castle is a tiled-based tower defense game, so all the maps in the game are made from squared [cells](Tile) where all objects, enemies and buildings are placed, the map class stores the information of each tile, whether is occupied or not and the position of the different spawners, also will generate the enemies path.

For the creation of new maps, the application [Tiled](https://github.com/bjorn/tiled) will be used, this means that Don't Crush My Castle will work with tmx maps. Also, it is expected to add random map creation to Don't Crush my Castle as well as quick an easy maps and textures import.

|Name|Version|Header                |Implementation            |
|:--:|:-----:|:--------------------:|:------------------------:|
|Map |0.7    |[tilemap.h][tilemap.h]|[tilemap.cpp][tilemap.cpp]|

_Before reading more about maps, remember to check the pages about [tiles](Tile) and [tilesets](Tileset) as well as the [reference](Reference)_

|![alpha_map.jpg][image1]    |
|:--------------------------:|
|_Example of map (alpha 0.6)_|


###Variables
**Private**
* `vector< vector<tile_id> > background` the matrix (STL vectors) of tile_id ([See reference](Reference)), background defines the tilemap itself, placing the tiles in the position of the matrix

* `vector< vector<bool> > foreground` same as background (foreground and background should have the same size) foreground represent the empty or occupied tiles in the map as a matrix of booleans, being true occupied and false empty

* `vector< vector<int> > path_map` each ground tile connected to the destination has an integer value over 0 (-1 all ground or unconnected road tiles), being 0 the final destination(wall) and each number the distance (in tiles) to the closest destination tile, by default all tiles are set to -1, needs to call set_destiny to create path_map

* `set<pair<unsigned int,unsigned int>> destination` different targets for the enemies (will affect to path_map)

* `set<pair<unsigned int,unsigned int>> spawners` enemy spawners, where enemies will be spawned randomly ([check spawners](Spawners)), this positions should always be on a position with a path_value different to -1

_Any playable map should have at least one spawner and one destination_

* `string name` name (if any) of the map

* `const tileset *tiles` pointer to the [tileset](Tileset) which will be used to draw the map

###Constructors
* `tilemap()` default constructor

* `tilemap(const string &name,const vector<vector<tile_id>> &background,const tileset *tiles,const set<pair<unsigned int,unsigned int>> &destination,const set<pair<unsigned int,unsigned int>> &spawners)` full constructor with a name, a matrix of tile_id,sets of spawners and destinations and a pointer to a [tileset](Tileset), foreground and path_map of the same size will be automatically generated

* `tilemap(const vector<vector<tile_id>> &background,const tileset *tiles,const set<pair<unsigned int,unsigned int>> &destination,const set<pair<unsigned int,unsigned int>> &spawners)` same as before, but the map will have an empty name

* ~~`void loadtmx(string filename)`~~ load from a tmx/xml file with given path (not implemented yet)

###Destructor
* `~tilemap()`

###Methods
**Public**
* `void clear()` clear all the map info except the tileset

* `void occupy_tile(unsigned int x,unsigned int y)` set tile in position x,y to occupied

* `void occupy_section(unsigned int x,unsigned int y,unsigned int width,unsigned int height)` set all tiles in the given section to occupied

* `void free_tile(unsigned int x,unsigned int y)` set given tile to empty

* `void free_section(unsigned int x,unsigned int y,unsigned int width,unsigned int height)` set given section to empty

* `void add_destiny(unsigned int x,unsigned int y)` set given position as destination (updating path_map)

* `void add_spawner(unsigned int x,unsigned int y)` set given position as spawner position

* `bool in_matrix(unsigned int x,unsigned int y) const` return true if the given position is within the range of the map matrix

* `unsigned int get_width() const` returns the width of the map (in [tiles](Tile))

* `unsigned int get_height() const` returns the height of the map (in [tiles](Tile))

* `pair<unsigned int,unsigned int> translate_position(double x,double y) const` convert given position (in pixels) to position in tiles

* `pair<double,double> translate_position(unsigned int x,unsigned int y) const` return position (in pixels) from given position in tiles (return the center of the tile)

* `unsigned int get_tile_size() const` returns the size of each tile (in pixels)

* `string get_name() const` returns the name of the map

* `bool empty_tile(unsigned int x,unsigned int y) const` returns true if the tile in position (x,y) is empty

* `bool empty_section(unsigned int x,unsigned int y,unsigned int width,unsigned int height) const` return true if all the tiles in the section of the given size (width x height) starting from position (x,y) (included) are empty, if the section (or part of it) is out of bounds return false

* `tile_id get_tile_id(unsigned int x,unsigned int y) const` returns the id of the tile in position (x,y) ([See reference](Reference))

* `tile_type get_tile_type(unsigned int x,unsigned int y) const` returns the [type of the tile](Reference) in position (x,y)

* `int get_path_value(unsigned int x,unsigned int y) const` returns the path_map value of position [x,y]

* `int get_path_value_of_position(double x,double y) const` returns path value of the tile where given pixels belong

* `pair<unsigned int,unsigned int> get_next_position(unsigned int x,unsigned int y) const` returns the next tile when moving to destiny (by the shortest way) note that movement will be only n x and y axis (not diagonal)

* `pair<double,double> get_next_position(double x,double y) const` same as before, but using pixels instead of tiles

* `vector<pair<unsigned int,unsigned int>> spawners_position() const` returns all spawning positions in a vector

* `bool in_path(unsigned int x,unsigned int y) const` returns true if given position is in the path

* `bool can_build(unsigned int x,unsigned int y) const` returns true if it is possible to build a tower in given position

* `bool check_path_if_build(unsigned int x,unsigned int y)` will return false if a build in given position isolates any spawner from the path (only use when open_ground tiles are present)

* `void draw_tilemap() const` draw the tilemap in the target bitmap, using the tiles stores in the tileset

* `bool check() const` check that the class is working properly, reporting through [debug_log](Debug Log), returns false in case of error

**Private**
* `bool spawners_in_path() const` return false if any spawner is not in the path

* `void update_path_map()` updates path_map with the current background map and destinations

* `void generate_foreground()` generates foreground

* `void set_background(const vector<vector<tile_id>> &back)` if given matrix its not rectangular (each row has different size) fills to the largest row (with null_tile_id)

* `vector< vector<int> > generate_path_map() const` generates a new path_map from given background,foregound and destinations

* ~~`void load_background(const Tmx::Layer *lay,int width,int height)`~~ loads from tmx file (currently unused)


[tilemap.h]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/map/tilemap.h
[tilemap.cpp]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/map/tilemap.cpp
[image1]:https://cloud.githubusercontent.com/assets/5960567/6321360/e2df2d06-bafa-11e4-8852-615a79e5bb51.jpg