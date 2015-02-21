_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Don't Crush my Castle main code implements the basic gameplay as a tower-defense game.

|Name|Version|Implementation|
|:--:|:-----:|:------------:|
|DCmC|0.6|[DCmC.cpp](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/main/DCmC.cpp)|

Some global variables are defined on main to basic configuration of in-game options:
* `unsigned int fps_conf=60` defines frames per second
* `unsigned screen_width=600` width of windowed screen
* `unsigned screen_height=600` height of windowed screen
* ~~`bool fullscreen=false` if fullscreen is true, previous values will be overridden with current screen dimensions (currently unused)~~
* `string enemy_path="resources/spr/enemy_0/"` path where [enemy_0 (test) animations](https://github.com/demiurgosoft/dont-crush-my-castle/tree/master/resources/spr/enemy_0) are

###Functions
Some  functions are defined to divide the game logic:
* `enemy_attributes create_enemy_0(const ALLEGRO_TIMER *timer)` given main timer, return the [enemy attributes](Enemy Attributes) of the testing enemy (enemy_0)
* `tower_attributes create_tower_0(const ALLEGRO_TIMER *timer)` given main timer, return the [tower attributes](Tower Attributes) of the testing tower (tower_0)
* `game spawner create_game_spawner()` creates the testing [spawner](Spawner)

Also game_objects,game_map and another testing objects are defined in the main method

_To see how to compile it, [Click Here](Getting Started)_