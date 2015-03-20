_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Tower attributes defines the attributes of a kind of tower in a struct, it will have also a [atk_attributes](Tower Attack Attributes) associated, any [tower](Tower) instance is generated from it's tower attributes

|Name            |Version|Header                                  |Implementation                              |
|:--------------:|:-----:|:--------------------------------------:|:------------------------------------------:|
|Tower Attributes|0.7.5  |[tower_attributes.h][tower_attributes.h]|[tower_attributes.cpp][tower_attributes.cpp]|

###Variables
All variables of tower_attributes are **public**
* `string name` name of the tower (e.g archer tower)

* `atk_attributes atk` atk attributes of the tower

* `ALLEGRO_BITMAP *bitmap` main bitmap of the towers (static)

* `unsigned int cost` cost of the tower (gold or something)

###Constructors
* `tower_attributes()` default constructor

* `tower_attributes(const XMLElement *tower_root,const ALLEGRO_TIMER *timer)` constructor from a [XML](XML) element

* `tower_attributes(const string &name,ALLEGRO_BITMAP *bitmap,const atk_attributes &atk,unsigned int cost)` full constructor

###Destructor
* `~tower_attributes()` will not destroy animations or bitmaps 
   
###Methods
All methods in the struct are **public**
* `bool read_xml(const XMLElement *tower_root,const ALLEGRO_TIMER *timer)` read an [XML](XML) element and overrides current tower info with new tower, returns true if successfully read

* `bool read_xml(const string &filename,const ALLEGRO_TIMER *timer)` load given XML file and load all the info from root

* `unsigned int get_width() const` returns tower bitmap width

* `unsigned int get_height() const` returns tower bitmap height

* `void resize(unsigned int width,unsigned int height)` resize bitmap (this will change the original bitmap)

* `bool check() const` returns true if everything is fine

* `void destroy()` fully destroy attributes (bitmaps,animations and atk_attributes) does nothing to timers

###XML Example
XML element contains basic info of the tower (name and cost) as well as the bitmap path and an element with the [tower attack attributes](Tower Attack Attributes)
```XML
<Tower Version="0.7.5">
  <Name>Tower 0</Name>
  <Sprite>resources/spr/tower_cartoon.png</Sprite>
  <Cost>50</Cost>
  <Tower_Atk Version="0.7.5">
    <Damage>60</Damage>
    <Range>90</Range>
    <Delay>2</Delay>
    <Speed>5</Speed>
    <Type>Shoot</Type>
    <Sprite>resources/spr/cannonball.png</Sprite>
    <Al_Animation Version="0.7.5" loop="false">
      <Width>64</Width>
      <Height>64</Height>
      <Duration>0.5</Duration>
    <Bitmap_Sheet>resources/spr/explosion.png</Bitmap_Sheet>
    </Al_Animation>
  </Tower_Atk>
</Tower>
```

[tower_attributes.h]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/tower/tower_attributes.h
[tower_attributes.cpp]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/tower/tower_attributes.cpp