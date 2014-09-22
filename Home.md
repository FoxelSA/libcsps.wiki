## Overview - libcsps beta 0.1 (master)

The libcsps, for crossed signal positioning system, library is designed to take advantage of inertial measurement performed by the Eyesis4Pi camera, including GPS device, IMU device and the camera sensors, in order to precisely reconstruct its motion by crossing those different signals. That motion reconstruction is then used for the computation of the environment in three dimensions.

## Presentation

Presentation of the libcsps library is not available yet. The documentation will be accessible at initial release (v0.1) scheduled on september 2014. Read the [development logs](Development) to have access to added features and early documentation.

## Development

The libcsps has not been released. The master branch contains the beta 0.1 version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The libcsps comes with the following dependencies : 

* __libinter beta 0.2 (master)__ <[libinter repository](https://github.com/FoxelSA/libinter)> (provided as sub-module)

Documentation is build using doxygen : 

* __doxygen__ <[doxygen website](http://www.stack.nl/~dimitri/doxygen/)>

## Compilation

To build the binaries using make, use the command : 

	make clean && make all

To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.