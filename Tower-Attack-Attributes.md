_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Tower attack attributes define the characteristics of a tower-attack (type,damage etc...) in a struct, each type of tower should have a different atk_attributes class.

|Name     |Version|Header                                          |Implementation                |
|:-------:|:-----:|:----------------------------------------------:|:----------------------------:|
|Tower Atk|0.7.6  |[tower_atk_attributes.h][tower_atk_attributes.h]|[tower_atk_attributes.cpp][tower_atk_attributes.cpp]|

**Attack types**
There are different types of attack, defined on an enumeration ([see referece](Reference))

* **shoot_atk** defines a simple attack, damage to one enemy and can attack in a regular interval
* **explosion_atk** defines an attack similar to shoot_atk, but damages various enemies in a certain range
* **continuous_atk** defines an attack that makes continuous damage to a single enemy while it is in range

_different types are not implemented yet, so any difference between them should be programmed out of the tower class_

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

* `atk_attributes(const XMLElement *attributes_root,const ALLEGRO_TIMER *timer)` constructor from an [XML element](XML) and timer, this will also read the necessary bitmaps and animations

* `atk_attributes(ALLEGRO_BITMAP *bitmap,al_anim collision_anim,unsigned int damage,unsigned int range,unsigned int delay,double speed,atk_type type=shoot_atk)` full constructor

###Destructor
* `~atk_attributes()` destructor, clear data but don't destroy animations or bitmap

###Methods
All methods of attack_attributes are **public**
* `bool read_xml(const XMLElement *atk_root,const ALLEGRO_TIMER *timer)` will read the atk from the given element (overriding all the current animation info), returning true if successfully read

* `void clear()` clear all data (don't destroy bitmaps or animation)

* `void destroy()` destroy all data, including bitmaps and animation

* `bool check() const` checks if all data is correct, returns false if not

###XML Example

```XML
<Tower_Atk Version="0.7.5">
  <Damage>60</Damage>
  <Range>90</Range>
  <Delay>2</Delay>
  <Speed>5</Speed>
  <Type>Shoot</Type> <!-- Type of the attack -->
  <Sprite>resources/spr/cannonball.png</Sprite> <!-- path to bitmap file -->
  <Al_Animation Version="0.7.5" loop="false"> <!-- collision animation -->
    <Width>64</Width>
    <Height>64</Height>
    <Duration>0.5</Duration>
    <Bitmap_Sheet>resources/spr/explosion.png</Bitmap_Sheet>
  </Al_Animation>
</Tower_Atk>
```

[tower_atk_attributes.h]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/tower/tower_atk_attributes.h
[tower_atk_attributes.cpp]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/tower/tower_atk_attributes.cpp