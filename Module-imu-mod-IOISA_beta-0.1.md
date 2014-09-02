## Overview

This IMU and GPS related module is designed to perform IMU initial earth self-alignment for camera attached frame. This self-alignment is then typically considered as initial conditions for camera attached frame integration over time. The alignment is performed considering the longest detected inertial still range.

## Module nomenclature

This stream module takes four input streams, two input physical streams that stores IMU angular velocities and translational accelerations, one physical stream that stores geopositions and an integer unitary stream that contains inertial still ranges boundaries. The following image summarize the module nomenclature : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/imu-mod-IOISA.png?raw=true" width="192"> 
</p>

The three output physical streams stores each the three components of one unit vector that defines earth aligned camera attached frame. The unit vectors components are stored twice to gives low-timestamp and high-timestamp of the considered inertial still range.

## Module interface

This section gives a summary of the module interface in terms of streams and devices. The order of devices and streams is given as waited by the module. The devices interface is given by : 

    device( Physical ) IMU sensor
    device( Physical ) GPS sensor

The stream input interface is : 

    stream( Integer unitary | IMU ) Inertial still ranges definitions
    stream( Physical        | IMU ) Gyroscopic velocities
    stream( Physical        | IMU ) Translational accelerations
    stream( Physical        | GPS ) Geoposition

and the stream output interface is : 

    stream( Physical | IMU ) Frame initial x-vector
    stream( Physical | IMU ) Frame initial y-vector
    stream( Physical | IMU ) Frame initial z-vector

The two first and the fourth input streams are attached as well as the three output streams.

## Module operation

The earth self-alignment procedure is based on the well-known coarse alignment method (Jekeli, Christopher (2001). _Inertial Navigation Systems with Geodetic Applications_, de Gruyter). A procedure is added in order to obtain an orthogonal basis, necessary for frame time integration initial conditions.