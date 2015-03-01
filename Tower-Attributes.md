_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Tower attributes defines the attributes of a kind of tower in a struct, it will have also a [atk_attributes](Tower Attack Attributes) associated, any [tower](Tower) instance is generated from it's tower attributes

|Name            |Version|Header            |Implementation        |
|:--------------:|:-----:|:----------------:|:--------------------:|
|Tower Attributes|0.7    |[tower.h][tower.h]|[tower.cpp][tower.cpp]|

###Variables
All variables of tower_attributes are **public**
* `atk_attributes atk` atk attributes of the tower

* `ALLEGRO_BITMAP *bitmap` main bitmap of the towers (static)

* `unsigned int cost` cost of the tower (gold or something)

* `string name` name of the tower (e.g archer tower)

###Constructors
* `tower_attributes()` default constructor

* `tower_attributes(const string &name,ALLEGRO_BITMAP *bitmap,const atk_attributes &atk,unsigned int cost)` full constructor

###Destructor
* `~tower_attributes()` will not destroy animations or bitmaps 
   
###Methods
All methods in the struct are **public**
* `unsigned int get_width() const` returns tower bitmap width

* `unsigned int get_height() const` returns tower bitmap height

* `void resize(unsigned int width,unsigned int height)` resize bitmap (this will change the original bitmap)

* `bool check() const` returns true if everything is fine

* `void destroy()` fully destroy attributes (bitmaps,animations and atk_attributes) does nothing to timers

[tower.h]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/tower/tower.h
[tower.cpp]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/tower/tower.cpp