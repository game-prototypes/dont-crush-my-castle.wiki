_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Don't Crush my Castle main code implements the basic gameplay as a tower-defense game. Currently is more a test than final game, but it is intended to be playable

|![Example of DCmC gameplay][image1]|
|:---------------------------------:|
|_Example of DCmC gameplay_           |


|Name|Version|Implementation      |
|:--:|:-----:|:------------------:|
|DCmC|0.7    |[DCmC.cpp][DCmC.cpp]|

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

* `void click_mouse(int button_number,unsigned int x,unsigned int y)` function to be used as callback of [input handler](Input Handler), this function will be called when any mouse button is pressed

* `void key_pressed(int keycode)` function to be used as callback of [input handler](Input Handler), this function will be called when any key is pressed

* `void game_over()` will be called when player dies (callback of [Player](Player))

* `void game_win()` will be called when player wins (callback of [Game Master](Game Master))
_Any call to game_over or game_win will prompt a message trough command line and will end the game


Also game_objects,game_map and another testing objects are defined in the main method

_To see how to compile it, [Click Here](Getting Started)_

[DCmC.cpp]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/main/DCmC.cpp
[Image1]:https://cloud.githubusercontent.com/assets/5960567/6321292/4957a8f4-baf8-11e4-91a2-799f0982091d.jpg