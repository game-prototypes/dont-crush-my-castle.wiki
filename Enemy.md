_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Enemies are the bad guys that will try to break into your castle and destroy it (like in any Tower Defense), each enemy is defined by an instance of enemy class, defined on [enemy.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/enemies/lib/enemy/enemy.h) and [enemy.cpp](https://github.com/demiurgosoft/dont-crush-my-castle/blob/enemies/lib/enemy/enemy.cpp)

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