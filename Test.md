To test the different modules of DCmC, some default tests can be done, these tests have been integrated with [travis-ci](https://travis-ci.org), so you can easily see if the current commit of each branch have been correctly build and passed this test:    
* master [![Build Status](https://travis-ci.org/demiurgosoft/dont-crush-my-castle.svg?branch=master)](https://travis-ci.org/demiurgosoft/dont-crush-my-castle)
* development [![Build Status](https://travis-ci.org/demiurgosoft/dont-crush-my-castle.svg?branch=development)](https://travis-ci.org/demiurgosoft/dont-crush-my-castle)

The test is a simple [bash script](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/test.sh) that will compile and execute the different tests located in [test folder](https://github.com/demiurgosoft/dont-crush-my-castle/tree/master/src/test), returning 0 if everything is correct, and 1 if something went wrong with any test.    
_Also, a cute output will tell you if each module was OK or not_

###Test List 
   
|Test|Modules tested|Version|
|:----:|:--------------:|-------:|
|[Test Utils](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/test/test_utils.cpp)|[Al Utils](https://github.com/demiurgosoft/dont-crush-my-castle/wiki/Al%20Utils)|0.3|
|[Test Anim](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/test/test_anim.cpp)|[Al Anim](https://github.com/demiurgosoft/dont-crush-my-castle/wiki/Al%20Animation)|0.3|
|[Test Map](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/test/test_map.cpp)|[Map](https://github.com/demiurgosoft/dont-crush-my-castle/wiki/Map)|0.3|