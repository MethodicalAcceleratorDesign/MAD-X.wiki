PTC_TWISS tracks A_ map
A_ is a map that transforms phase space shapes (in purely linear case, of ellipses) into circles.

The routine can is made of the following parts

* Fetching of input parameters, options, switches and accrding configuration of PTC and of internal flags. Some not obvious points:
  * Choice if the transfer map needs to be tracked together with A_, defined by flag doTMtrack. In a very common case of a ring with no initial parameters provided, the one turn map needs to be tracked anyway to find the closed solution. In this case the routine buffers the results for every element not to duplicate this time consuming operation.
* [A_ Initialization])(PTC_TWISS-A_-Initialization)
* Tracking of of A_, that can be element wise or integration node wise, and at each step
    * [Computation of optics parameters from A_ ](PTC_TWISS:-equaltwiss)
    * [Putting resulting values to MADX tables]
      (PTC_TWISS-puttwisstable)
    * Calculation of extra parameters delivered to special tables and data structures (PTC_TWISS-putusertable)


  * Production of summary tables with global parameters, depending on value of the flag ```isRing```.  
    * [Summary and global ring parameters](PTC_TWISS-GlobalRingParams)
    * [Summary of single pass](PTC_TWISS-OnePassSummary)
  
