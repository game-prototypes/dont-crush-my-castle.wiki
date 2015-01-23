_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Tower attributes defines the attributes of a type of tower in a struct, it will have also a  [atk_attributes](Tower Attack Attributes) associated

|Name|Version|Header|Implementation|
|:--:|:-----:|:----:|:------------:|
|Tower Attributes|0.4|[tower.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/tower/tower.h)|[tower.cpp](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/tower/tower.cpp)|

_To see the latest version, [Click here](https://github.com/demiurgosoft/dont-crush-my-castle/tree/development)_ 

###Variables
All variables of attack_attributes are **public**

* `ALLEGRO_BITMAP *bitmap` bitmap to draw the attack (before colliding) (e.g arrow or fireball)
* `al_anim collision_anim` not looped [animation](Al Animation) for collision (e.g explosion)
* `unsigned int damage` damage of the attack to the [enemy](Enemy)
* `unsigned int range` range of the tower/attack (in pixels), maximum distance an enemy could be attacked
* `double delay` delay (in seconds) between attacks (will not affect continuous attacks)
* `atk_type type` type of attack (see above or  in [reference](Reference))
* `double speed` speed of attack (movement) in pixels/second

###Constructors
* `atk_attributes()` default constructor

* `atk_attributes(ALLEGRO_BITMAP *bitmap,al_anim collision_anim,unsigned int damage,unsigned int range,unsigned int delay,double speed,atk_type type=shoot_atk)` full constructor

###Destructor
* `~atk_attributes()` destructor, clear data but don't destroy animations or bitmap

###Methods
All methods of attack_attributes are **public**
* `void clear()` clear all data (don't destroy bitmaps or animation)

* `void destroy()` destroy all data, destroying bitmaps and animation

* `bool check() const` checks if all data is correct, returns false if not