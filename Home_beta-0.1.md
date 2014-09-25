## Overview - libcsps 0.1 (v0.1)

The libcsps, for crossed signal positioning system, library is designed to take advantage of inertial measurement performed by the Eyesis4Pi camera, including GPS device, IMU device and the camera sensors, in order to precisely reconstruct its motion by crossing those different signals. That motion reconstruction is then used for the computation of the environment in three dimensions.

## Presentation

## Development

The libcsps current release is 0.1 (v0.1). The master branch contains the beta 0.2 version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The libcsps comes with the following dependencies : 

* __libinter 0.2 (v0.2)__ <[libinter repository](https://github.com/FoxelSA/libinter)> (provided as sub-module)

Documentation is build using doxygen : 

* __doxygen__ <[doxygen website](http://www.stack.nl/~dimitri/doxygen/)>

## Compilation

To clone the repository, use the command : 

    git clone git@github.com:FoxelSA/libinter.git
    cd libinter
    git checkout v0.2

To build the binaries using make, use the command : 

	make clean && make all

To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.