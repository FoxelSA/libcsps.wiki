## Overview

This module is devoted to IMU signals sampling frequency reduction. This module is typically used when device sensor sampling rate is high, inducing adverse noise-signal ratio and large data load.

## Module nomenclature

The module input consists in two physical stream that carry IMU gyroscopic velocities and translational accelerations. After signal sampling frequency reduction, the module create two identical physical stream as output that carry the downsampled input quantities. The following image gives an illustration of the module nomenclature : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/imu-mod-SGSFR.png?raw=true" width="192"> 
</p>

## Module operation

