###Types reference
Some types are defined in _Don't Crush My Castle_, here is a small reference to those types:

* **log_type**: enumeration with the different types of logs (comment,warning,err,fatal_error) defined in [Debug Log](Debug Log)

* **tile_type**: enumeration that defines the different kinds of [tiles](Tile) (cells in the [map](Map))(blocked,road,ground,open_ground or special) defined on [Tile](Tile)

* **enemy_animation**: enumeration which defines each type of [animation](Al Animation) to use in enemies (idle_anim,up_anim,down_anim,left_anim,right_anim and dead_anim), defined in [Enemy](Enemy)

* **tile_id**: define the data type for a tile id (the id referenced in a [tileset](Tileset) and [tilemap](Map)), currently defined as **int** in [Tileset](Tileset)

* ~~**mouse_button**~~ enumeration that defines the 3 buttons of a mouse (_currently unused_), `input_handler::mouse_button`

###Global variables
* `static const tile_id null_tile_id=-1` tile_id defined as -1 to indicate a null_tile id, defined in [Tileset](Tileset)
**Levels Ratio**
* `const double level_ratio=0.3` shows the ratio each level will increase base values (default is 0.3, 30%), defined in [Enemy](Enemy)