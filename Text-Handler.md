_This Documentation is from a code still under heavy development, you may find errors,sudden changes or the answer to life,universe and everything_

###Overview
Text Handler will handler one text in the game (there will be a text handler for each text), storing the texts itself, a tag to identify and some settings (like _color_,_alignment_ or _size_), text handler is a [game object](Game Object) so it will have a position as well as an active value, it will also be handled by [game objects](Game Objects) class, but, unlike any other object, text handler will not be drawn depending on vertical position, but always will be visible (the order between texts is not specified, depending on internal storage)

|Name        |Version|Header                          |Implementation                      |
|:----------:|:-----:|:------------------------------:|:----------------------------------:|
|Text Handler|0.7.5  |[text_handler.h][text_handler.h]|[text_handler.cpp][text_handler.cpp]|

###Definitions
* `enum alignment {align_left,align_center,align_right}` will define the text alignment, centered by default


###Variables
* `string text` text to be displayed
* `string tag` name to identify the text (will never be displayed)
* `ALLEGRO_COLOR text_color` text color
* `ALLEGRO_FONT *font` font that will be used
* `alignment text_align` text alignment

###Constructors
* `text_handler()` default constructor
* `text_handler(const string &tag,ALLEGRO_FONT *font,unsigned int x,unsigned int y)` simple text_handler, with default values and no text assigned
* `text_handler(const string &tag,ALLEGRO_FONT *font,unsigned int x,unsigned int y,const string &text)` same as before, but with text assigned
* `text_handler(const string &tag,const string &filename,unsigned int size,unsigned int x,unsigned int y,const string &text)` same as before, but font will be loaded from given filename (allowing to set the size)

###Destructor
* `~text_handler()` will **not** destroy the font

###Methods
**Public**
* `void draw() const` will draw the text with given parameters

* `void set_string(const string &text)` sets the text value to given string

* `void set_tag(const string &tag)` sets a new tag

* `void set_font(ALLEGRO_FONT *font)` sets a new font to use

* `void set_font(const string &filename,int size)` sets new font from file, loading it

* `void set_color(double r,double g,double b)` sets new color from RGB value (using RGB from 0~1)

* `void set_color(double r,double g,double b,double a)` sets new RGBA color (from 0~1)

* `void set_alignment(alignment text_align)` sets new alignment

* `string get_string() const` returns displayed text

* `string get_tag() const` returns text tag

* `unsigned int get_width() const` returns text width (in pixels) (depends on text and font)

* `void clear()` clear the displayed text (tag,font and values will remain)

* `void update()` updates text (currently does nothing)

* `void destroy()` destroy all text info, including font

* `bool check() const` checks if everything is working, return false if not

**Private**
* `void destroy_font()` destroy font

[text_handler.h]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/include/utilities/text_handler.h
[text_handler.cpp]:https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/utilities/text_handler.cpp