_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Enemies are the bad guys that will try to break into your castle and destroy it (like in any Tower Defense), enemy class defines **one instance** of an enemy, defined on [enemy.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/enemies/lib/enemy/enemy.h) and [enemy.cpp](https://github.com/demiurgosoft/dont-crush-my-castle/blob/enemies/lib/enemy/enemy.cpp)

**Enemies Animations**    
Each enemy have a set of [animations](Al Animation) which will be used to draw the enemy in the scenery, depending on his actions, currently there are 6 different animations per enemy, these types are defined on the enumeration _enemy_animation_ in [enemy.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/enemies/lib/enemy/enemy.h) file ([See Reference](Reference)).
* _idle_anim:_ animation to use when enemy is not moving
* _up_anim:_ animation when enemy is moving up in the screen
* _down_anim:_ when moving down
* _left_anim:_ when moving left
* _right_anim:_ when moving right
* _dead_anim:_ when enemy die    

Up,down,left and right animations are used when the enemy is moving, changing between them depending on the direction of movement _These set of animations may be updated with new not necessary animations like combat or special effects_

To check the latest features involving enemies, [click here](https://github.com/demiurgosoft/dont-crush-my-castle/tree/enemies)

###Variables
**Private**
* `string name` defines the enemy type name, this name is used to identify spawned enemies types, and should be the same name for each type (e.g. archer,swordsman etc.)
* `unsigned int life` defines the actual life of the enemy, if drops to 0, enemy dies :cry:
* ~~`unsigned int level`~~ defines the level of the enemy (which may change enemy base attributes) _currently unused_
* `unsigned int armor` enemy armor, physical damage taken will be reduced the armor value
* `double speed` enemy speed on the scenery
* `pair<double,double> position` current position of the enemy to be drawn _currently is the top-left pixel of the enemy, but it may change to be the center of the bitmap
* `pair<double,double> destiny` position that the enemy will move (in a straight line) if equals to position, enemy don't move and goes to idle state
* `bool active` if active, enemy will react to update method and will be drawn into the scenery
* `map<enemy_animation,al_anim> animation` all the animation set for the enemy, with one animation per enemy_animation enum value
* `enemy_animation current_animation` defines the current animation to be drawn (and the enemy status on the last frame)

###Constructors   
All constructors will set the active value to false, so spawn method should be called for the enemy to start working
* `enemy()` default constructor, set all values to 0 and the coordinates to (-1,-1)
* `enemy(const string &name,unsigned int life,unsigned int armor,double speed,const map<enemy_animation,al_anim> &animation)` full constructor, set all values except position and destiny, this constructor also makes active=false
* `enemy(const string &name,unsigned int life,unsigned int armor,double speed)` constructor without animation set, which should be defined using the specific methods

###Methods

**Public**
* `void set_life(unsigned int life)` sets enemy life
* `set_armor(unsigned int armor)` sets enemy armor
* `void set_speed(double speed)` sets enemy speed, if speed<=0 a warning will be logged ([See Debug Log](Debug Log)), if speed is negative, it will automatically set to positive
* `void set_idle_animation(const al_anim &idle)` set the [animation](Al Animation) to use when enemy is in idle state (not moving)
* `void set_dead_animation(const al_anim &dead)` set the animation for the enemy dying, this animation will not be looped, drawing the final frame (corpse) until deactivate is called

**Private**

### **_Page Under Construction_**