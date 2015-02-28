_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
All [enemies](Enemy) base attributes are defined on a struct as well as the animations needed to draw the enemy

|Name            |Version|Header            |Implementation        |
|:--------------:|:-----:|:----------------:|:--------------------:|
|Enemy Attributes|0.7    |[enemy.h][enemy.h]|[enemy.cpp][enemy.cpp]|

**Levels Ratio**
* `const double level_ratio=0.3` shows the ratio each level will increase base values (default is 0.3, 30%)

**Enemies Animations**    
Each enemy have a set of [animations](Al Animation) which will be used to draw the enemy in the scenery, depending on his actions, currently there are 6 different animations per enemy, these types are defined on the enumeration _enemy_animation_ in [enemy.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/enemies/lib/enemy/enemy.h) file ([See Reference](Reference)).  


|Animation Name|Description|Example|
|:------------:|:---------:|:-----:|
|idle_anim|when enemy not moving|![idle_anim.png](https://cloud.githubusercontent.com/assets/5960567/6321294/495f702a-baf8-11e4-9f36-866679e54ea6.png)|
|up_anim|when moving up in screen|![up_anim.png](https://cloud.githubusercontent.com/assets/5960567/6321340/e558bf80-baf9-11e4-8daf-62ca7c8a67be.png)|
|down_anim|when moving down|![down_anim.png](https://cloud.githubusercontent.com/assets/5960567/6321293/495cedf0-baf8-11e4-87bb-5c21edfcb7b1.png)|
|left_anim|when moving left|![left_anim.png](https://cloud.githubusercontent.com/assets/5960567/6321338/e55307f2-baf9-11e4-9bc1-eb6b2e8919c1.png)|
|right_anim|when moving right|![rigth_anim.png](https://cloud.githubusercontent.com/assets/5960567/6321339/e554d49c-baf9-11e4-832c-33bbf8bd1a89.png)|
|dead_anim|when enemy dies (not loopeable)|![dead_anim.png](https://cloud.githubusercontent.com/assets/5960567/6321337/e525307a-baf9-11e4-8381-eccbafac38ba.png)|

The example enemy is part of "Medieval fantasy character sprites" art by [Johannes Sjölund] (http://opengameart.org/content/character-animations-clothes-armor-weapons-skeleton-enemy-combat-dummy) under CCLicense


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

###Destructor
* `~enemy_attributes()` 

###Methods
Like variables, all methods are public:
* `void insert_animation(enemy_animation type,const al_anim &anim)` inserts new animation of given type, erasing any old animation with same type _This behaviour may change in the future to avoid undestroyed bitmaps_

* `void increase_level(unsigned int level)` increase attributes values in given levels according to level_ratio value ([see reference](Reference))

* `void clear()` clear all info of attribute, but don't destroy [animations](Al Anim)

* `void destroy()` destroy animations bitmaps and clear all the data

* `bool check() const` check all the attributes are correct, returning false if any problem or incorrect attribute


[enemy.h]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/enemy/enemy.h
[enemy.cpp]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/enemy/enemy.cpp