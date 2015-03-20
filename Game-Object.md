_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Game object is a base class that defines a generic game object in the game (i.e. [enemies](Enemy) or [towers](Tower)), all game objects are stored in a [Game Objects](Game Objects) class.
A game object only defines a position and a boolean (active or not) and some public methods common to all game objects, by default, all game objects are inactive, and is the children class task to set the active value to true.

|Name       |Version|Header                        |Implementation                    |
|:---------:|:-----:|:----------------------------:|:--------------------------------:|
|Game Object|0.7.6  |[game_object.h][game_object.h]|[game_object.cpp][game_object.cpp]|

###Variables
**Protected**    
All enemy variables are protected, so children classes can access to them freely
* `pair<double,double> position` defines the position of the game object

* `bool active` true if the game objects is active (usually non-active game objects will not be drawn nor updated, also [game objects][Game Objects] class will remove inactive objects

###Constructors
* `game_object()` default constructor, will set position to [-1,-1] and active to false

* `game_object(pair<double,double> position)` will give the given position, active boolean will be false

###Destructor
* `~game_object()`

###Methods
**Public**    
* `void activate()` will set active value as true

* `void deactivate()` will set active value as false 

* `void set_active(bool active)` will set active value to the given boolean

* `bool is_active() const` will return true if game objects is active

* `void set_position(double x,double y)` will set position to given x and y values

* `void set_position(pair<double,double> position)` will set the game object position to given pair

* `pair<double,double> get_position() const` will return game objects position

* `void virtual draw() const=0` draw the bitmap (this method should be implemented on the children class **obligatory**

* `void virtual update() const=0` updates the game objects (this method should be implemented on the children class **obligatory**)

* `bool virtual check() const` will check the class is working properly (usually it will be hided with a children check)

[game_object.h]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/utilities/game_object.h
[game_object.cpp]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/utilities/game_object.cpp