_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
All [enemies](Enemy) base attributes are defined on a struct as well as the animations needed to draw the enemy

|Name|Version|Header|Implementation|
|----|-------|------|--------------|
|Enemy Attributes|0.2|[enemy.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/development/lib/enemy/enemy.h)|[enemy.cpp](https://github.com/demiurgosoft/dont-crush-my-castle/blob/development/lib/enemy/enemy.cpp)|

_To see the latest version, [Click here](https://github.com/demiurgosoft/dont-crush-my-castle/tree/development)_   

**Enemies Animations:** Enemy animations define the full set of [animations](Al Anim) that an enemy need to be drawn, you can [check the reference](Reference) or see the full information [here](https://github.com/demiurgosoft/dont-crush-my-castle/wiki/Enemy#overview)

* `void set_speed(double enemy_speed,const ALLEGRO_TIMER *timer)` sets enemy speed, if speed<=0 a warning will be logged ([See Debug Log](Debug Log)), if speed is negative, it will automatically set to positive. _given speed should be in pixels per second, the given timer should be which will be used for update the enemy_