PTC_TWISS tracks A_ map
A_ is a map that transforms phase space shapes (in purely linear case ellipses) into circles.

* [A_ Initialization])()
* [Computation of optics parameters from A_ ](PTC_TWISS:-equaltwiss)
* Putting values to tables

  Implemented in routine puttwisstable.

  Some parameters needs to be scaled with energy increase deltaE (adiabatic damping). deltaE is sum of
    * Reference momentum change from the first element to the current one (linacs, implemented in subroutine getdeltae )   
    * beam momentum, i.e. zero order coefficient of the 5th coordinate. In other words deltap.

  It also calculates Edwards-Teng parameters. It was already in the code
  when I came. Comment says "Lebedev formula", I never investigated that.

  * [Global ring parameters]()
