_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
A Game Spawner defines the enemy waves independently of number or position of spawners (so same game spawner could be used in different maps)

The enemies by default will appear randomly between the different spawning position in a map

|Name         |Version|Header                        |Implementation                    |
|:-----------:|:-----:|:----------------------------:|:--------------------------------:|
|Game Spawners|0.7    |[game_master.h][game_master.h]|[game_master.cpp][game_master.cpp]|
###Definitions

* `typedef std::stack<std::pair<unsigned int,string> > spawn_wave` defines a wave of enemies, being each element of stack the name of an enemy and the number of them, enemies will appear in the order of the stack elements

* `const double enemies_spawn_delay=0.1` delay (in seconds) between each enemy spawn _This may change in future versions_

###Variables
**Private**
* `vector<spawn_wave> waves` all waves in game

* `unsigned int delay` delay between waves

###Constructors
* `game_spawner()` default constructor

* `game_spawner(const vector<spawn_wave> &waves,unsigned int delay)` constructor with multiple waves

* `game_spawner(const spawn_wave &wave,unsigned int delay)` constructor with one wave

###Destructor
* `~game_spawner()` clears all spawning information

###Methods
**Public**
* `void add_wave(const spawn_wabe &wave)` adds a new wave to the spawner

* `void clear()` clears all waves

* `unsigned int get_delay() const` returns the wave delay

* `unsigned int get_total_waves() const` return the number of waves

* `const spawn_wave& get_wave(unsigned int wave_number) const` return wave in wave_number position (returns empty wave if wave_number>=waves size

* `bool check() const` check that class is working properly, returns true if everything is fine

[game_master.h]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/controller/game_master.h
[game_master.cpp]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/controller/game_master.cpp
