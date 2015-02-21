> Now with the Stormtrooper Syndrome 
    
_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Enemies are the bad guys that will try to break into your castle and destroy it (like in any Tower Defense), enemy class defines **one instance** of an enemy.

|Name|Version|Header|Implementation|
|:--:|:-----:|:----:|:------------:|
|Enemy|0.6|[enemy.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/enemy/enemy.h)|[enemy.cpp](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/enemy/enemy.cpp)|  

_Before reading more about enemies, remember to check the page about [enemy attributes](Enemy Attributes) as well as the [reference](Reference)_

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

Up,down,left and right animations are used when the enemy is moving, changing between them depending on the direction of movement

###Variables
**Private**
* `enemy_attributes attributes` defines all the general information of the enemy (animations,name, max armor etc..), this information is shared between all enemies of the same kind (same name in same [enemy set](Enemy Set)), the information about the current enemy (spawned on the game) is stored in this enemy class), also, to avoid redundancy, all enemy animations are stored in attributes (even if they are changed in enemy class)

* `unsigned int life` defines the current life of the enemy, if drops to 0, enemy dies :cry:

* `unsigned int level` defines the level of the enemy (which may change enemy base attributes)
* `double speed` current speed of the enemy (in pixels per frame)

* `pair<double,double> position` current position of the enemy to be drawn _currently is the top-left pixel of the enemy, but it may change to be the center of the bitmap_

* `pair<double,double> destiny` position that the enemy will move (in a straight line) if equals to position, enemy don't move and goes to idle state

* `bool active` if active, enemy will react to update method and will be drawn into the scenery

* `enemy_animation current_animation` defines the current animation to be drawn (and the enemy status on the last frame)

_Some relevant information of the enemy is stored in [Enemy Attributes class](Enemy Attribute)_

###Constructors   
All constructors will set the active value to false, so spawn method should be called for the enemy to start working
* `enemy()` default constructor, set all values to 0 and the coordinates of position/destiny to (-1,-1), set active to false

* ` enemy(const enemy_attributes &attributes,unsigned int level,double posx,double posy,const ALLEGRO_TIMER *timer)` sets all values to the base attributes, set given level (currently unused) and spawn the enemy to given position, also formats enemy speed according to given Allegro timer

###Destructor
* `~enemy()` clear enemy infor without destroying animations 

###Methods
**Public**

* `void spawn(double posx,double posy)` spawn the enemy in given position _this may be a private method in the future, as it should only be called with constructor_

* `string get_name() const` returns the enemy name (found in attributes)

* `string get_speed() const` returns enemy speed (in pixels per seconds)

* `unsigned int get_life() const` returns the enemy remaining life

* `unsigned int get_level() const` returns enemy level

* `unsigned int get_max_life() const` returns the enemy maximum life _(which is stored in [attributes](Enemy Attributes)_

* `unsigned int get_reward() const` returns enemy reward

* `pair<double,double> get_position() const` return current position given in a pair of coordinates x,y

* `pair<double,double> get_destiny() const` return destiny of the enemy (if equals to position, the enemy is on idle stage)

* `bool alive() const` returns true if the enemy still alive(life>0)

* `bool spawned() const` returns true if enemy is active (after calling spawn or full constructor)

* `bool is_active() const` returns true if enemy is active (same as spawned)

* `bool idle() const` true if enemy is on idle state (position equals destiny)

* `enemy_animation get_current animation() const` returns current animation of enemy

* `void stop()` sets the destiny to the current position, stopping the movement, making the enemy to be in a idle state

* `void move_to(double x,double y)` sets destination, this will make enemy to start moving to given position until reached,stopped or called again to move_to, also sets the current_animation value

* `decrease_life(unsigned int dam)` decrease life in dam value (without counting the armor), this should be used for continuous damage,special or magical damage

* `void damage(unsigned int dam)` damage the enemy, reducing the damage according to armor, this is recommended for physical damage 

* `void kill()` sets life automatically to 0 and starts the dead animation

* `void deactivate()` deactivates the enemy, so no longer will be drawn or updated (recommended to call this after the enemy was killed)

* `void update()` updates the movement one frame, also updates the animation between idle,movement and dead. It is important to call this function each timer event (being timer the same timer given at attributes constructor) before calling draw

* `void draw() const` draw current animation, should be called after update in the same frame, the bitmap will be drawn over the position, so enemy position will be the down-center of the bitmap (feet of the enemy)

* `bool check() const` check the class is working properly, returns false if not

**Private**

* `void change_movement_animation(enemy_animation anim)` if given animation is different to current, change current animation to given, this change will start the next animation in the same frame  (this method should only be called for changes between movement animations)

* `void set_to_idle()` set enemy to idle (stopping all animations and loading idle animation)

* `void stop_movement_anim()` stop all movement animations

* `void set_speed(double spd,const ALLEGRO_TIMER *timer)` sets enemy speed in pixels per frame from given speed in pixels per second using convert_speed from [Al Utils](Al Utils)

* `void set_level(unsigned int level)` sets enemy level

* `void set_movement_animation()` change movement animation according to destiny