## Overview - libcsps 0.2

The _libcsps_ library, for crossed signal positioning system library, is designed to determine position and orientation of camera devices builded with inertial and absolute measurement units such as GPS and IMU. It is designed to consider the multiple sensor signals provided by the device assembly and to cross them in order to obtain the best positions and orientations of the camera in time and in three-dimensional space.

## Presentation

The _libcsps_ is designed to able to consider wide number of device assembly and to be easely adaptable for new situations. The following page gives an overview of device assembly that can be considered through the CSPS library : 

* [CSPS device assembly](CSPS device assembly_beta 0.2)

The library is developed under simplicity constraint. The following page gives the architecture around which development of the library is conducted. It also gives keys to understand library : 

* [CSPS architecture](CSPS architecture_beta 0.2)

In order to provide a library easy to understand and to improve, the simplicity constraint is respected through some fundamental constraints given on the following page :  

* [CSPS constraints](CSPS constraints)

The CSPS modules are the nodes of the process realized by the library. Two major types of module are defined. The first type are extraction modules. They have the responsibility to extract the data from the different devices in their device-related format and to initiate streams that carry the raw extracted data. The following pages give a presentation of each implemented extraction modules :

* [Module : cam-mod-DSIDE](Module cam-mod-DSIDE) <br>
* [Module : imu-mod-DSIDE](Module imu-mod-DSIDE) <br>
* [Module : gps-mod-DSIDE](Module gps-mod-DSIDE)

The second type are stream modules. Their role is to consider streams as input to perform a specific and well idenfied task and to provide the results as output stream. Those stream modules are the core of the processing realized by the CSPS library. The following pages give a presentation of the stream modules : 

* [Module : gps-mod-SGNQF](Module gps-mod-SGNQF) <br>
* [Module : imu-mod-IFETI](Module imu-mod-IFETI) <br>
* [Module : imu-mod-IOISA](Module imu-mod-IOISA) <br>
* [Module : imu-mod-ISRAD](Module imu-mod-ISRAD) <br>
* [Module : imu-mod-SGNDN](Module imu-mod-SGNDN) <br>
* [Module : imu-mod-SGSFR](Module imu-mod-SGSFR) <br>
* [Module : imu-mod-AACEX](Module imu-mod-AACEX) <br>
* [Module : imu-mod-IFICR](Module imu-mod-IFICR) <br>
* [Module : imu-mod-IOBMA](Module imu-mod-IOBMA)

As modules are the nodes of the CSPS topology, the streams are the links between the them, realizing the desired processing topology. The following page gives a presentation of streams considered in the CSPS : 

* [CSPS streams](CSPS streams) 

The goal of CSPS library is to locates camera or device assembly in time and space in terms of positions and orientations using the differents provided physical sensors. This is performed using CSPS modules in a specific way that is described by the processing topology. The following page presents how topology is set : 

* [CSPS topology](CSPS topology)

## Development

The _libcsps_ current release is 0.2 (v0.2). The master branch contains the current beta version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _libcsps_ comes with the following provided sub-modules : 

* __libinter v0.2.1__ <[libinter repository](https://github.com/FoxelSA/libinter/tree/v0.2.1)>

Documentation is built using doxygen.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/libcsps.git --recursive
    $ cd libcsps
    $ git checkout v0.2

To build sub-modules and binaries with make, use the command : 

    $ make clean-all && make [OPENMP=false]

To rebuild the binaries without rebuilding sub-modules : 

    $ make clean && make build [OPENMP=false]

To rebuild sub-modules only, use the command : 

    $ make clean-modules && make modules [OPENMP=false]

To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands : 

    # make install
    # make uninstall