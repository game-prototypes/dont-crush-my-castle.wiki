> Ford, you're turning into a penguin. Stop it

###Overview

Al Animation stores and handles simple animation by switching between bitmaps when drawing and updating in the main timed loop of the game. Al Animation stores bitmaps in a similar way to [tilesets](Tileset), but not storing tile-related info.

Each animated object in the scene will have an instance of al_anim (or more than one), which bitmaps pointers will be the same in case of the same kind objects, because of this, pointed bitmaps will be reused (the same way [tiles](Tile) use the same bitmaps defined in tiles) so these bitmaps will not be destroyed when the instance does.

|Name   |Version|Header                |Implementation            |
|:-----:|:-----:|:--------------------:|:------------------------:|
|Al Anim|0.7.6  |[al_anim.h][al_anim.h]|[al_anim.cpp][al_anim.cpp]|
  

###Variables
**Private**
* `vector<ALLEGRO_BITMAP*> bitmap_set` pointers to all bitmaps in the animation, the order of the animation is defined by the order in the vector

* `const ALLEGRO_TIMER *timer` timer that will be used to set the animation speed (should be the same as used in the game-loop)

* `unsigned int animation_delay` internally defines the timing to change bitmap, it is defined as the number of refresh from the ALLEGRO_TIMER (e.g. if the timer is set to refresh 60 time per second, animation_delay=10 means 6  bitmap changes per second (fps))

* `unsigned int count` counter for the current bitmap to draw (kind of iterator over bitmap_set)

* `unsigned int current_delay` counter of "frames" that the current bitmap has passed, this value resets to animation_delay, when it hits 0, change bitmap and resets

* `bool active` if true, means that the animation is ready and functioning, if false, the animation will still be visible, but it will be "paused" no matter the updates

* `bool loop` if true, the animation will loop, starting again when finished, if not, it will pause in the last frame (true by default)

###Constructors
Even if the animation is ready to work, all constructors set active boolean to false by default, so it is important to call `activate()` method to start the animation
* `al_anim()` default constructor, set all values to 0

* `al_anim(const XMLElement *animation_root,const ALLEGRO_TIMER *timer)` constructor from an [XML element](XML) 

* `al_anim(const vector<ALLEGRO_BITMAP *> bitmap_sheet,double duration,const ALLEGRO_TIMER *timer)` makes an animation from the given bitmaps, the full animation will last the given duration (in seconds) between the first frame to the last (given the timer speed)

* `al_anim(const ALLEGRO_BITMAP *bitmap_sheet,unsigned int width,unsigned int height,double duration,const ALLEGRO_TIMER *timer)` will slice given bitmap in small bitmaps of given width and height, these bitmaps will be the sprites of the animation, the slice is done with the [Al Utils](Al Utils) method slice_bitmap

###Destructor
* `~al_anim()` clears all info, but don't destroy original bitmaps

###Methods
**Public**
* `bool read_xml(const XMLElement *animation_root,const ALLEGRO_TIMER *timer)` will read given [xml element](XML) overriding any stored info, will return true if successfully read

* `void activate()` activates the animation, changing the bitmap when called to update certain amount of times

* `void start()` same as activate, but resets count to 0 and current_delay (act like calling to stop and activate)

* `void pause()` deactivate the animation, so the current bitmap will not be changed, when activated again, all the time counts will restart

* `void stop()` same as pause, but the bitmap and current_delay are set to the default values, making the animation ready to play again since the beginning

* `void set_frame(unsigned int frame)` set count to given frame, making the animation to start from the given frame

* `void set_duration(double seconds)` set the total duration of the animation (depends on animations timer)

* `void set_duration(double seconds,const ALLEGRO_TIMER *timer)` sets both, the duration of animation and timer

* `void animation_loop(bool loop)` change the value of animation loop to the given boolean

* `void resize(unsigned int w,unsigned int h)` resize all animation bitmaps to given width and height (in pixels)

* `bool is_active() const` return true if the animation has been activated

* `unsigned int get_frame() const` returns the current frame of animation (count)

* `double size() const` returns the number of bitmaps in the animation

* `double duration() const` returns the duration (in seconds) of the animation (from first frame to last) with the given timer _note that the returned duration is different to the given duration in set_duration because of commented issues_

* `unsigned int fps() const` returns the fps (frames per second) of the animation, _it is recommended that similar animations have a similar value of fps_

* `unsigned int get_width() const` returns current frame width (in pixels)

* `unsigned int get_height() const`returns current frame height (in pixels)

* `void update()` updates one timer count the animation values, this method should be called once in each timer event for the animation to work properly (the timer should also be the same given in set_duration method, function draw should also be called in the same event to show the changes

* `void draw(double x,double y) const` draw the current frame centered in the position x,y of the target bitmap

* ~~`void draw_resized(double x,double y,unsigned int width,unsigned int height) const`~~ draw resized to given width and height 

* `void clear()` removes all the animation info without destroying bitmaps

* `void destroy()` destroy all the bitmaps in the animation and set all the values to default _only use this when there are no instances of al_anim with the same bitmaps still in use_

* `bool check() const` check that the class is working properly and report all problems using [Debug Log](Debug Log), returns false if any problem encountered

**Private**
* `void load_from_bitmap(const ALLEGRO_BITMAP *bitmap,unsigned int width,unsigned int height)` slices given bitmap in small bitmaps as frames

**Note that all animation timing depends on the timer used, and internal values will change to fit into the timer so it is important to use values of fps according to animation duration**

###XML Example
The xml will store the path to the sprite sheet (which will be loaded), the loop tag is optional (will be set to true by default)
```XML
<Al_Animation Version="0.7.5" loop="false">
  <Width>64</Width>
  <Height>64</Height>
  <Duration>2</Duration>
  <Bitmap_Sheet>resources/spr/enemy_0/dead.png</Bitmap_Sheet>
</Al_Animation>
```

[al_anim.h]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/utilities/al_anim.h
[al_anim.cpp]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/utilities/al_anim.cpp