_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Defines an instance of an attack, all the attack information is stored in a [atk_attributes](Tower Attack Attributes), a tower_atk will be active by default, moving to given destiny, after colliding, it will show the animation of collision (not looped), when the animation finish, the attack will automatically set itself to unactive, after that it could be destroyed or reused

|Name|Version|Header|Implementation|
|:--:|:-----:|:----:|:------------:|
|Tower Atk|0.4|[tower_atk.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/tower/tower_atk.h)|[tower_atk.cpp](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/tower/tower_atk.cpp)|

_To see the latest version, [Click here](https://github.com/demiurgosoft/dont-crush-my-castle/tree/development)_   

###Variables
**Private**   
* `atk_attributes attributes` attributes of the attack ([click here for more info](Tower Attack Attributes))
* `pair<double,double> position` current position of attack 
* `pair<double,double> destiny` final position of attack (target) where will collide
* `double speed` speed (in pixels per frame) this will be calculated with given ALLEGRO_TIMER and the speed of the attributes
* `bool collide` true after colliding (destiny reached)
* `bool active` true if the attack should be drawn and updated, true by default, it will set to false after collision animation finish

###Constructors
* `tower_atk()` default constructor
* `tower_atk(const atk_attributes &attributes,pair<double,double> position,pair<double,double> destiny,const ALLEGRO_TIMER *timer)`  full constructor

###Destroyer
* `~tower_atk()` clear all data without destroying bitmaps or animations

###Methods
**Public**    
* `unsigned int get_damage() const` returns attack damage (given in attributes)
* `double get_speed() const` returns attack speed in pixels/second
* `unsigned int get_range() const` returns attack/tower range
* `pair<double,double> get_position() const` returns current position of attack
* `atk_type get_type() const` returns attack type
* `bool is_active() const` returns true if attack is active (will be drawn and updated)
* `bool hit() const` returns true when destiny is reached (collision happened)
_Note that the active value will be set to false **after** collision animation has finished, while hit will be set to true at the start of the collision animation_
* `void update()` update attack, should be called in each timer event
* `void draw() const` will draw the attack bitmap (or its collision animation) in the current position (only if active==true)
* `bool check() const` check class is working fine, return false if not

**Private**   
* `void collision()` set collision to true, triggering collision animations (will be called when position==destiny) 
* `void set_speed(const ALLEGRO_TIMER *timer)` transform pixels/second speed into pixels/frame according to given timer