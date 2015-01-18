DCmC is still under heavy development, so there are not a playable version currently, However, some code and features are working and may be used for this or any open-source project. Before downloading or cloning **check if the current version you are downloading is working** (green is good)

 * master [![Build Status](https://travis-ci.org/demiurgosoft/dont-crush-my-castle.svg?branch=master)](https://travis-ci.org/demiurgosoft/dont-crush-my-castle)
 * development [![Build Status](https://travis-ci.org/demiurgosoft/dont-crush-my-castle.svg?branch=development)](https://travis-ci.org/demiurgosoft/dont-crush-my-castle)

###Previous Set up
DCmC needs [Allegro 5](https://github.com/liballeg/allegro5) to compile.    
To set up it in your system, please go [Allegro5 Wiki](https://wiki.allegro.cc/index.php?title=Getting_Started), if you are running Ubuntu (or maybe with another Linux distro) you can try this [experimental and untested script](https://gist.github.com/demiurgosoft/19ee4a7dd39c89b284be) that is supposed to install Allegro 5 and dependencies (for all I know it may cook you some delicious [waffles](http://upload.wikimedia.org/wikipedia/commons/5/5b/Waffles_with_Strawberries.jpg))

_Note that you'll need Allegro 5 (5.0 or 5.1), any previous version (<=4) will not work (blame allegro people, not me)_

###Compiling and [testing](Test)
The most easy way to compile and test DCmC is to run [test.sh](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/test.sh)(`./test.sh` or `bash test.sh`) it is important that you execute the script in dont-crush-my-castle/ directory

This script will compile, execute the different [tests](Test) and clean all compiled files, it will tell you OK or FAIL in each test
If the branch you cloned (or downloaded) have the build as passed, and you installed correctly Allegro 5 the script should tell you
> FINAL RESULT - OK

To manually compile(so the script won't erase binary or object files) you can use the make instruction, which will compile the project (currently only tests) just type `make`. There are different arguments you can give to make:    
* `make test` will compile the tests (currently is same as make)    
* `make clean` will remove all binaries (under bin directory) and .o files (under obj directory)    
* `make astyle` if the code seems ugly (bad indentation etc..) this command will easily indent correctly all .h and .cpp files in the project (you need astyle installed on your system)    
* `make print-%` if you want to know what a variable in the [makefile](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/makefile) has stored, you can print it (for example, make print-CXX will tell you which compiler is used)

All binary files will be under bin/ folder, you will only need those as well as files in spr folder to execute DCmC (make sure you execute them in the same folder where is spr/)