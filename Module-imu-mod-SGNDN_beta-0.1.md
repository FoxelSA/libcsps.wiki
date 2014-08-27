## Overview

This module operates a IMU signal noise reduction algorithm. This module allows to reduce signal noise without having to reduce signal sampling frequency.

## Module nomenclature

The module waits two physical streams that stores IMU sensor gyroscopic velocities and translational accelerations that have to be denoised. After noise reduction, the module generates two physical streams that store the denoised gyroscopic and acceleration signals. This image gives an overview of the module nomenclature : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/imu-mod-SGNDN.png?raw=true" width="192"> 
</p>

The output signals are provided with the same sampling rate and length.

## Module operation

Currently, the implemented noise reduction algorithm is the total variation with iterative clipping algorithm. Each stream component are treated separately by the module.