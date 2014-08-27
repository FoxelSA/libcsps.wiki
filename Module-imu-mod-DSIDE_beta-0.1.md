## Overview

This extraction module has to read and extract data from IMU devices specific logs that are considered in the CSPS topology.

## Nomenclature

The input stream of this extraction module is device-specific. The output streams consists, as shown on the following image, in two physical streams. One of the physical stream carry the IMU translational accelerometer measured physical quantities. The second stream carry the IMU gyroscope measured angular velocities.

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/imu-mod-DSIDE.png?raw=true" width="192"> 
</p> 