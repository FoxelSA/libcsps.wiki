## Overview

This module is in charge of camera attached orientation frame time integration. Initial condition have to be available in order to compute numerical time integration. 

## Module nomenclature

This stream module waits four physical stream as input. Three physical streams have to carry the three unit vectors three dimensional components that are considered as initial conditions. Typically, those initial vectors components are provided by earth self-alignment procedure based on inertial still range. The last physical stream have to carry IMU angular velocities. The following image shows the module nomenclature : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/imu-mod-IFETI.png?raw=true" width="192"> 
</p>

Three physical stream are initiated by the module. Each one stores the three components of one unit vectors integrated over time.

## Module operation

The IMU gyroscope sensor provides angular velocities according to devices defined axis. The considered equation of motion, usually called Poisson relation, is given by : 

&nbsp;&nbsp;&nbsp;&nbsp;d(**u**)/dt = &omega; &times; **u**

where **u** is a unit vector.