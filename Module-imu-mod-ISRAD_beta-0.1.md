## Overview

This module is devoted to inertiall still range detection. In other words, the module analysis gyroscopic velocities and translational acceleration to determine where the device is inertially still. This module is typically used for IMU earth self-alignment procedure for numerical integration initial condition.

## Module nomenclature

The module waits two physical streams that carry gyroscopic velocities and translational acceleration. The module create an integer unitary stream, with exact same length as the two input streams, in which a non null value is assigned when the corresponding timestamp is into an inertial still range. 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/imu-mod-ISRAD.png?raw=true" width="192"> 
</p>

## Module operation

On the basis of the inertial measure coming from the IMU device, the algorithm parses the six component data and accumulates them. The mean of each component is dynamically computed at each step. The immediate next value are compared to the dynamic mean. If the difference reach the defined threshold, the range is considered as inertially non-still.

A additional constraint is added on mean computation. A minimum number of value have to be considered in mean computation to be able to trigger an inertial still range.