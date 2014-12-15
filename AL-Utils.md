###Overview

Al Utils are some generic utilities based on ALLEGRO 5.0 for drawing and manipulating bitmaps

|Name|Version|Implementation|
|----|-------|--------------|
|Al Utils|0.2|[al_utils.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/lib/utilities/al_utils.h)

###Al Utils Functions:

* `void resize_bitmap(ALLEGRO_BITMAP *&bitmap,unsigned int x,unsigned int y)` Resize given bitmap (bmp) to given sizes x and y (original bitmap will be destroyed and bmp will point to resized bitmap)

* `vector<ALLEGRO_BITMAP*> slice_bitmap(ALLEGRO_BITMAP *bitmap,int width,int height,int ntiles=-1)`  _Slice_ given bitmap in small bitmaps (returned in a vector of pointers), each _piece_ has the given sizes (widthxheight), also is possible to assign a max number of tiles (ntiles) to slice, for example if the given bitmap have tiles at the end you don't want to slice.

* ~~`al_start(ALLEGRO_DISPLAY *&display,ALLEGRO_EVENT_QUEUE *&event_queue,ALLEGRO_TIMER *&timer)`~~ start allegro with the basic configuration for Don't Crush My Castle _(not tested, it may kill your cat)_

* `pair<double,double> movement_update(pair<double,double> position,pair<double,double> destiny,double speed)` returns the position updated **one frame** moving to destiny, speed is set in pixels per frame, this function should be called inside the main game loop with the proper timer

* `double convert_speed(double speed,const ALLEGRO_TIMER *timer)` return the given speed (in pixels per second) into pixels per frame of the given timer _note that the given timer should be the same that will be used when calling movement_update_