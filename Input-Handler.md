###Overview
Input Handler class simplifies the standard mouse & keyboard input of allegro

|Name|Version|Header|Implementation|
|:--:|:-----:|:----:|:------------:|
|Input Handler|0.6|[input_handler.h](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/utilities/input_handler.h)|[input_handler.cpp](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/utilities/input_handler.cpp)|

###Definitions
* ~~`enum mouse_button{primary,secondary,wheel}`~~ enumeration intended to represent the standard 3 buttons of a mouse (_currently unused_)

###Variables
**Private**
* `function<void(int,unsigned int,unsigned int)> click_mouse` callback function to handle mouse clicks events, the arguments are button number ,mouse position x, and mouse position y

* `function<void(int)> key_pressed` callback function to handle key events, argument is id of pressed key

* `function<void(int)> mouse_wheel` callback function to handle mouse wheel events (being the argument the movement of wheel)

_Note that these are c++11 callback functions, from the library functional_

###Contructors
* `input_handler(ALLEGRO_EVENT_QUEUE *event_queue,function<void(int,unsigned int,unsigned int)> click_mouse,function<void(int)> key_pressed,function<void(int)> mouse_wheel)` full constructor, with event_queue to use for mouse & keyboard events and the 3 callback functions, this constructor will install keyboard and mouse to be used with allegro

###Destructor
* `~input_handler()` uninstall mouse and keyboard, so it will be impossible to use them until al_instal_X is called again or a new input_handler is defined

###Methods
* `pair<unsigned int,unsigned int> get_mouse_position() const` returns current mouse position (updating mouse 
information)

* `bool is_pressed(int keycode) const` return true if the key with given keycode (Allegro keycode) is being pressed

* `void update(const ALLEGRO_EVENT &event) const` will check if given event is a mouse or a keyboard event, calling the function with the necessary events

* `bool check() const` will check class is working properly, checking if all callback functions are callable (returns false if there is any problem)