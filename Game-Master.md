_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Game Master controls all the automatic events of DCmC gameplay (updates towers and enemies, draw and spawn), game master also updates  [game objects class](Game Objects) adding or removing elements (attacks and enemies).

Like [Game Objects](Game Objects) and [Player Controller](Player Controller) only one instance of Game Master should be running in the same level

|Name       |Version|Header                        |Implementation                    |
|:---------:|:-----:|:----------------------------:|:--------------------------------:|
|Game Master|0.7.6  |[game_master.h][game_master.h]|[game_master.cpp][game_master.cpp]|

###Definitions
* `const unsigned int check_towers_atk_delay=1` defines the number of frames between checks of the tower attacks (it's a costly operation that may be better to do only in certain frames)

###Variables
**Private**
* `game_spawner spawner` [spawner](Game Spawner) to use in game

* `spawn_wave left` remain enemies to spawn in current wave

* `enemy_set *enemies` [enemy set](Enemy Set) that will be used when spawning

* `game_objects *objects` [game objects](Game Objects) in the game

* `const tilemap *game_map` [map](Tilemap) of the game, to get information about the enemies path and spawning positions

* `unsigned int current_wave` current wave number to be spawned ([see Game Spawners](Game Spawners))

* `unsigned int spawn_delay` spawn delay between enemies (in frames)

* `unsigned int wave_delay` delay between waves (in frames)

* `unsigned int tower_atk_counter` counter to next update_tower_attack (in frames)

* `unsigned int wave_delay_counter` counter to next wave (in frames)

* `unsigned int spawn_delay_counter` counter to next enemy spawn (in frames)

* `function<void()> win_function` callback function which will be called when player wins (no left enemies)

* `bool active` true if game_master is active (if false, it will not update or spawn)

###Constructors
* `game_master()` default constructor

* `game_master(enemy_set &enemies,game_objects &objects,const tilemap &game_map,const game_spawner &spawner,const ALLEGRO_TIMER *timer,function<void()> win_function)` full constructor

###Destructor
* `~game_master()` clears all infor, but doesn't affect to enemies or game objects

###Methods
**Public**
* `unsigned int get_current_wave() const` return current wave number

* `unsigned int get_total_waves() const` return total waves

* `bool is_active() const` returns true if game_master is active

* `void set_active(bool active)` set active value to true or false

* `void update()` updates [game objects](Game Objects) and spawn enemies, calls to game_over if all enemies are dead and there are no more enemies to spawn

* `bool check()` returns true if everything is working properly

**Private**

* `void update_tower_attacks(vector<tower_id> &towers)` spawn new attacks, assigning a target to each tower

* `void update_enemy_position(const vector<list<enemy>::iterator> &enemy_list)` update all enemies position, setting destiny as next tile in path_map

* `void spawn(const spawn_wave &wave)` spawn a new wave of [game spawner](Game Spawner), adding it to left

* `void spawn()` spawn next enemy on left in a random spawn position

* `void set_delays(const ALLEGRO_TIMER *timer)` updates all delays (from seconds to frames) according to given timer
* `void game_over()` this method will be called when there are no more enemies alive or to spawn

[game_master.h]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/controller/game_master.h
[game_master.cpp]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/controller/game_master.cpp