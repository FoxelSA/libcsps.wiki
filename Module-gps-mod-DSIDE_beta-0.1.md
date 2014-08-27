## Overview

This extraction module is in charge of extracting geographic information coming from GPS devices that are engaged in the CSPS topology.

## Module nomenclature

While this module is an extraction module, it has to handle extraction of information coming out of the different GPS devices engaged in the CSPS process. Then, the module input stream is device specific. The output streams consist simply in a physical stream that stores geoposition and an integer unitary stream that contains information on measure quality. The following image schematize the module nomenclature : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/gps-mod-DSIDE.png?raw=true" width="192"> 
</p>

The extraction module simply extract data from the devices logs. Signal quality is not taken into account and bad GPS measures are not removed.

## Module operation

The module has to know the incoming device type in order to reads the provided logs. The GPS extraction module is able to consider the following GPS devices : 

* [LS20031 GPS reciever](https://www.sparkfun.com/products/8975)