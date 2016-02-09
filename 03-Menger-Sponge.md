Fun with fractals.

<img src="https://github.com/themattinthehatt/Tubeworld/wiki/images/mengersponge.png" width="256">

I took a break from the dynamics updates with this one. It's a static site, and the bulk of the code is for generating the array of cubes. It's probably a horribly inefficient way to do it (look in the constructor if you dare), but I don't create (or render) more cubes than necessary. I can also define the number of desired iterations of the operation that produces the Menger Sponge. Success? Sure. The code is set to perform 2 iterations, but if I bump it up to 3 my poor laptop almost dies.