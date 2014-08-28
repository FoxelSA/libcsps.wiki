## Overview

This IMU and GPS related module is designed to perform IMU initial earth self-alignment for camera attached frame time integration initial condition. This module is responsible for inertial frame and earth positioned and oriented camera frame to initialize inertial orientation numerical reconstruction.

## Module nomenclature

This stream module takes four input streams and create four phyiscal streams. Two input physical streams that stores IMU angular velocities and translational acceleration, one physical stream that stores geopositions are considered. In addition, an integer unitary stream that contains inertial still range boundaries definition is also considered. The following image summarize the module nomenclature.

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/imu-mod-IOISA.png?raw=true" width="192"> 
</p>

The three output physical streams stores each the three components of one unit vector that are considered as initial condition during frame time integration. The unit vectors components are stored twice to gives low-timestamp and high-timestamp that was defined by the considered inertial still range.

## Module operation

The earth self-alignment procedure is based on the well-known coarse alignment method (Inertial Navigation Systems with Geodetic Applications, Jekeli, de Gruyter). A procedure is added in order to obtain an orthogonal basis, necessary for frame time integration initial conditions.