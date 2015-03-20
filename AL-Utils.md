###Overview

Al Utils are some generic utilities based on ALLEGRO 5.0 for drawing and manipulating bitmaps

|Name    |Version|Header                  |Implementation              |
|:------:|:-----:|:----------------------:|:--------------------------:|
|Al Utils|0.7.6  |[al_utils.h][al_utils.h]|[al_utils.cpp][al_utils.cpp]|

###Al Utils Functions:
* `unsigned int get_bitmap_width(const ALLEGRO_BITMAP *bmp)` returns bitmap width (using cont_cast over al_get_bitmap_width)

* `unsigned int get_bitmap_height(const ALLEGRO_BITMAP *bmp)` returns bitmap height (using cont_cast over al_get_bitmap_height)

* `ALLEGRO_BITMAP *al_load_bitmap(const string &path)` al_load_bitmap overloaded to read a string

* `void draw_bitmap(const ALLEGRO_BITMAP *bmp,double x,double y)` draw given bitmap in position [x,y]

* `void draw_bitmap(const ALLEGRO_BITMAP *bmp,double x,double y)` draw given bitmap in position [x,y]

* `void draw_scaled(const ALLEGRO_BITMAP *bmp,unsigned int x,unsigned int y,unsigned int width,unsigned int height)`  draw given bitmap in position [x,y] changing size to width x height    

* `void draw_rotated(const ALLEGRO_BITMAP *bmp,double x,double y,double rotation)` draw given bitmap centered in position [x,y] rotated given radians

_Note that some of the previous functions use const_cast to allow using const ALLEGRO_BITMAP when drawing and get size functions (which should not change original bitmap)_

* `void resize_bitmap(ALLEGRO_BITMAP *&bitmap,unsigned int x,unsigned int y)` Resize given bitmap (bmp) to given sizes x and y (original bitmap will be destroyed and bmp will point to resized bitmap)

* `ALLEGRO_BITMAP* copy_bitmap(const ALLEGRO_BITMAP *bitmap)` copy the given bitmap (unchanged) into a new bitmap and returns pointer to new bitmap

* `ALLEGRO_BITMAP* copy_bitmap(const ALLEGRO_BITMAP *bitmap,unsigned int width,unsigned int height)` copy bitmap, resizing the copied bitmap (the original remains unchanged)

* `vector<ALLEGRO_BITMAP*> slice_bitmap(const ALLEGRO_BITMAP *bitmap,int width,int height,int ntiles=-1)`  "Slice" given bitmap in small bitmaps (returned in a vector of pointers), each _piece_ has the given sizes (width x height), also is possible to assign a max number of tiles (ntiles) to slice, for example if the given bitmap have tiles at the end you don't want to slice.

* ~~`al_start(ALLEGRO_DISPLAY *&display,ALLEGRO_EVENT_QUEUE *&event_queue,ALLEGRO_TIMER *&timer)`~~ start allegro with the basic configuration for Don't Crush My Castle _(not tested, it may kill your cat)_ _(probably will be removed)_

* `pair<double,double> movement_update(pair<double,double> position,pair<double,double> destiny,double speed)` returns the position updated **one frame** moving to destiny, speed is set in pixels per frame, this function should be called inside the main game loop with the proper timer

* `double convert_speed(double speed,const ALLEGRO_TIMER *timer)` return the given speed (in pixels per second) into pixels per frame of the given timer _note that the given timer should be the same that will be used when calling movement_update_

* `unsigned int get_frames(double seconds,const ALLEGRO_TIMER *timer)` returns number of frames (of given timer) that fills given seconds

* `void draw_centered(const ALLEGRO_BITMAP *bitmap,double x,double y)` draw given bitmap centered in position (x,y)

* `XMLElement *get_root_element(const string &filename,XMLDocument &document)` return the root element of a XML file, nullptr if couldn't read, passing the XMLDocument where XML will be loaded, note that document will be overrided

* `ALLEGRO_BITMAP *al_load_bitmap(XMLElement *element)` loads bitmap from XMLElement (which should contain the bitmap path)

[al_utils.h]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/utilities/al_utils.h
[al_utils.cpp]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/utilities/al_utils.cpp