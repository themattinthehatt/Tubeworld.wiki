Towers made of towers made of towers.

<img src="https://github.com/themattinthehatt/Tubeworld/wiki/images/recursivetower4.png" width="256">

The development of the RecursiveTower class was catalyzed by a need to streamline the MetaTower class and add some desired functionality. It was also my first foray into using interfaces, which provide a convenient programming construct for this project. Any class implementing the TowerLink interface can be used as a link in one of these tower structures. If the tower itself implements the methods required by the interface, then a tower can be a link as well as a tower!

I assumed that incorporating the interface wouldn't take too much extra work, since a good foundation was already laid with the MetaTower code - but of course I was wrong. It was tricky getting the RecursiveTower class to both implement an interface *and* extend an abstract class. At the end of it all I think the structure of the code is much better than before, but there are still some clunky pieces that could be cleaned up. I also switched the color scheme from RGB to HSV, and implemented some other nice color manipulations that are fun to play around with.