>Not the ones where Altair jumps

_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Defines an instance of a player tower, with given [tower attributes](Tower Attributes), it will attack enemies

|Name|Version|Header|Implementation|
|:--:|:-----:|:----:|:------------:|
|Tower Attributes|0.6|[tower.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/tower/tower.h)|[tower.cpp](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/tower/tower.cpp)|

![tower.jpg](https://cloud.githubusercontent.com/assets/5960567/6321361/e2e88d42-bafa-11e4-9ba8-5e06c446d5dd.png)    
_Example of tower_ | CCLicense by [nicubunu](http://opengameart.org/content/round-tower)


_Before reading this, make sure you have read the pages about [Tower Attack Attributes](Tower Attack Attributes),[Tower Attack](Tower Attack) and [Tower Attributes](Tower Attributes)_

###Variables
**Private**   
* `tower_attributes attributes` [attributes](Tower Attributes) of instanced tower

* `pair<double,double> position` tower position (in pixels) _In the future it may be in tiles or something

* `unsigned int atk_counter` time to next attack (in frames)

* `unsigned int atk_delay` time between attack (in frames)

* `bool active` indicates if tower should be updated (it will be drawn even if is false)

* `const ALLEGRO_TIMER *timer` timer used to update tower and instantiate [tower attacks](Tower Attack)

###Constructors
* `tower()` default constructor

* `tower(const tower_attributes &attributes,double posx,double posy,const ALLEGRO_TIMER *timer)` full constructor

###Destructor
* `~tower()`

###Methods
**Public**
* `void deactivate()` deactivates the tower updates

* `bool is_active() const` return true if tower is active

* `string get_name() const` returns tower name

* `pair<double,double> get_position() const` returns tower position (in pixels)

* `unsigned int get_range() const` returns tower range (in pixels)

* `unsigned int get_damage()const` returns tower attack damage

* `unsigned int get_cost() const` returns prize of the tower (in gold or bit-coins)

* `atk_type get_attack_type() const` returns attack type

* `bool in_range(pair<double,double> target) const` return true if position given is in range

* `bool can_attack()const` return true if tower can attack (counter reached 0)

* `void update()` update tower timers if active (call each frame)

* `void draw() const` draw tower

* `tower_atk attack(const pair<double,double> target)` spawn an attack with given position as target

* `bool check() const` check class is working properly, returns false if not

**Private**
 * `void set_delay()` sets delay of attack

 * `void reset_counter()` resets attack counter
