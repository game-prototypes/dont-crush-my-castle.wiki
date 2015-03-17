>The cake is a lie

To test the different modules of DCmC, some default tests can be done, these tests have been integrated with [travis-ci](https://travis-ci.org), so you can easily see if the current commit of each branch have been correctly build and passed this test:    
* master [![Build Status](https://travis-ci.org/demiurgosoft/dont-crush-my-castle.svg?branch=master)](https://travis-ci.org/demiurgosoft/dont-crush-my-castle)
* development [![Build Status](https://travis-ci.org/demiurgosoft/dont-crush-my-castle.svg?branch=development)](https://travis-ci.org/demiurgosoft/dont-crush-my-castle)

The test is a simple [bash script](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/test.sh) that will compile and execute the different tests located in [test folder](https://github.com/demiurgosoft/dont-crush-my-castle/tree/master/src/test), returning 0 if everything is correct, and 1 if something went wrong with any test.    
_Also, a cute output will tell you if each module was OK or not_
To learn how to use these tests, please [Click Here](Getting Started)

###Test List 
   
|Test|Modules tested|Version|
|:----:|:--------------:|-------:|
|[Test Utils](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/test/test_utils.cpp)|[Al Utils](Al Utils) [Input Handler](Input Handler) [Game Object](Game Object)|0.7.5|
|[Test Anim](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/test/test_anim.cpp)|[Al Anim](Al Animation)|0.7.5|
|[Test Map](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/test/test_map.cpp)|[Map](Map)|0.7.5|
|[Test Enemy](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/test/test_enemy.cpp)|[Enemy](Enemy)|0.7.5|
|[Test Tower](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/test/test_tower.cpp)|[Tower](Tower)|0.7.5|
|[Test Controller](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/test/test_controller.h)|[Controllers](Controllers)|0.7.5|
|[Test XML](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/src/test/test_xml.h)|[XML](XML)|0.7.5|


For testing, an open-source .png file under spr folder is used [example_clock.png](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/resources/spr/example_clock.png)
![example_clock.png](https://github.com/demiurgosoft/dont-crush-my-castle/blob/master/resources/spr/example_clock.png)

This image is part of the project [time-reaver](https://github.com/BurningFlower/time-reaver) under CCLicense by [Jorge Durán Llanos] (https://github.com/Caesar95)     
 <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="Licencia de Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a>
