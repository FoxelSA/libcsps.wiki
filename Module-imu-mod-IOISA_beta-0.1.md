## Overview

This IMU and GPS related module is designed to perform IMU initial earth self-alignment for camera attached frame time integration initial condition. This module is responsible for inertial frame and earth positioned and oriented camera frame to initialize inertial orientation numerical reconstruction.

## Module nomenclature

This stream module takes four input streams and create a single floating unitary stream. Two input physical streams that stores IMU angular velocities and translational acceleration, one physical stream that stores geopositions are considered. In addition, an integer unitary stream that contains inertial still range boundaries definition is also considered. The following image summarize the module nomenclature.

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/imu-mod-IOISA.png?raw=true" width="192"> 
</p>

The output streams is a floating unitary stream that stores the nine components of the three camera-frame unit vectors.

## Module operation