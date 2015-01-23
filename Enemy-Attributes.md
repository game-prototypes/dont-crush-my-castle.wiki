_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
All [enemies](Enemy) base attributes are defined on a struct as well as the animations needed to draw the enemy

|Name|Version|Header|Implementation|
|:--:|:-----:|:----:|:------------:|
|Enemy Attributes|0.4|[enemy.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/enemy/enemy.h)|[enemy.cpp](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/enemy/enemy.cpp)|

_To see the latest version, [Click here](https://github.com/demiurgosoft/dont-crush-my-castle/tree/development)_   

**Levels Ratio**
* `const double level_ratio=0.3` shows the ratio each level will increase base values (default is 0.3, 30%)

**Enemies Animations**    
Each enemy have a set of [animations](Al Animation) which will be used to draw the enemy in the scenery, depending on his actions, currently there are 6 different animations per enemy, these types are defined on the enumeration _enemy_animation_ in [enemy.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/enemies/lib/enemy/enemy.h) file ([See Reference](Reference)).
* _idle_anim:_ animation to use when enemy is not moving
* _up_anim:_ animation when enemy is moving up in the screen
* _down_anim:_ when moving down
* _left_anim:_ when moving left
* _right_anim:_ when moving right
* _dead_anim:_ when enemy die    


###Variables
enemy attributes are given as a struct, so all variables and methods are **Public**
* `map<enemy_animation,al_anim> animation` stores all the needed animations to draw an enemy along with it's type
* `string name` the general name for that enemy (shared between enemies of the same kind) _you know, those people don't need personal names_
* `double speed` enemy speed in pixels per second, _class enemy will modify this speed according to the timer_
* `unsigned int max_life` maximum life of the enemy (and life when spawned)
* `unsigned int armor` armor of the enemy
* `unsigned int reward` reward for killing this enemy

_This values are common for each kind of enemy, but them may change in each enemy depending on level_
###Constructors

* `enemy_attributes()` default constructor, set all info to 0
* `enemy_attributes(const string &name,unsigned int life,unsigned int armor,double enemy_speed)` full constructor (without animations)
* `enemy_attributes(const string &name,unsigned int life,unsigned int armor,double enemy_speed,const map<enemy_animation,al_anim> &animation)` full constructor with animations

###Methods

like variables, all methods are public
* `void insert_animation(enemy_animation type,const al_anim &anim)` inserts new animation of given type, erasing any old animation with same type _This behaviour may change in the future to avoid undestroyed bitmaps_
* `void increase_level(unsigned int level)` increase attributes values in given levels according to level_ratio value ([see reference](Reference))
* `void clear()` clear all info of attribute, but don't destroy [animations](Al Anim)
* `void destroy()` destroy animations bitmaps and clear all the data
* `bool check() const` check all the attributes are correct, returning false if any problem or incorrect attribute