_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Player implements all actions and data referred to a DCmC player in a match, (life,name,...) and provides the interaction between [Input Handler](Input Handler) and [Player Controller](Player Controller)
A player class will create his own player controller, and through the methods `click_action` and `key_action` (with the same syntax as in [input handler](Input Handler) will do the actions (if possible)

Also a callback function (lose_funcion) should be given, so it will be called when player life drops to 0

|Name  |Version|Header              |Implementation          |
|:----:|:-----:|:------------------:|:----------------------:|
|Player|0.7    |[player.h][player.h]|[player.cpp][player.cpp]|


[player.cpp]: https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/controller/player.cpp
[player.h]: https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/controller/player.h