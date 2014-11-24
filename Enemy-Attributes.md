_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
All [enemies](Enemy) base attributes are defined on a struct as well as the animations needed to draw the enemy

|Name|Version|Header|Implementation|
|----|-------|------|--------------|
|Enemy Attributes|0.2|[enemy.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/development/lib/enemy/enemy.h)|[enemy.cpp](https://github.com/demiurgosoft/dont-crush-my-castle/blob/development/lib/enemy/enemy.cpp)|

_To see the latest version, [Click here](https://github.com/demiurgosoft/dont-crush-my-castle/tree/development)_   

**Enemies Animations:** Enemy animations define the full set of [animations](Al Anim) that an enemy need to be drawn, you can [check the reference](Reference) or see the full information [here](https://github.com/demiurgosoft/dont-crush-my-castle/wiki/Enemy#overview)

###Variables
enemy attributes are given as a struct, so all variables and methods are **Public**
* `map<enemy_animation,al_anim> animation` stores all the needed animations to draw an enemy along with it's type
* `string name` the general name for that enemy (shared between enemies of the same kind) _you know, those people don't need personal names_
* `double speed` enemy speed ins pixels per frame _Even if it's stored in that way, speed is declared just as pixels per second in the constructor along with the ALLEGRO_TIMER that will be used_
* `unsigned int max_life` maximum life of the enemy (and life when spawned)
* `unsigned int armor` armor of the enemy

###Constructors

* `enemy_attributes()` default constructor, set all info to 0
* `enemy_attributes(const string &name,unsigned int life,unsigned int armor,double enemy_speed,const ALLEGRO_TIMER* timer)` full constructor (without animations), ALLEGRO_TIMER should be the timer used in main game loop, will be used to calculate speed
* `enemy_attributes(const string &name,unsigned int life,unsigned int armor,double enemy_speed,const map<enemy_animation,al_anim> &animation,const ALLEGRO_TIMER *timer)` full constructor with animations

###Methods

like variables, all methods are public
* `void insert_animation(enemy_animation type,const al_anim &anim)` inserts new animation of given type, erasing any old animation with same type _This behaviour may change in the future to avoid undestroyed bitmaps_
* `void set_speed(double enemy_speed,const ALLEGRO_TIMER *timer)` sets enemy speed, if speed<=0 a warning will be logged ([See Debug Log](Debug Log)), if speed is negative, it will automatically set to positive. _given speed should be in pixels per second, the given timer should be which will be used for update the enemy_
* `void clear()` clear all info of attribute, but don't destroy [animations](Al Anim)
* `void destroy()` destroy animations bitmaps and clear all the data
* `bool check const` check all the attributes are correct, returning false if any problem or incorrect attribute