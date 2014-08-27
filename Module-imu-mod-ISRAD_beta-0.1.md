## Overview

This module is devoted to inertiall still range detection. In other words, the module analysis gyroscopic velocities and translational acceleration to determine where the device is inertially still. This module is typically used for IMU earth self-alignment procedure for numerical integration initial condition.

## Module nomenclature

The module waits two physical streams that carry gyroscopic velocities and translational acceleration. The module create an integer unitary stream, with exact same length as the two input streams, in which a non null value is assigned when the corresponding timestamp is into an inertial still range. 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/imu-mod-ISRAD.png?raw=true" width="192"> 
</p>

## Module operation

