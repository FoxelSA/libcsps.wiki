## Overview

This module is designed to perform a manual rotation, meaning using user defined angles, to the initial conditions on inertial frame provided as input streams. This module is integrated into the CSPS in order to be able to perform manual or partially manual initial alignement of the inertial frame. This can be the case when IMU self-alignement is not possible or only partially.

## Module nomenclature

The module waits the inertial frame initial conditions through three physical streams that stores the components of the three vectors defining the initial conditions. The nomenclature of the module is illustrated on the following image : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/imu-mod-IFICR.png?raw=true" width="192"> 
</p>

Using angles defined through the IMU sensor configuration, the module initiates three physical streams that store the components of the three rotated frame vectors.

## Module interface

This section gives a summary of the module interface in terms of streams and devices. The order of devices and streams is given as waited by the module. The devices interface is given by : 

    device( Physical ) IMU sensor

The stream input interface is : 

    stream( Physical | IMU ) Frame initial x-vector
    stream( Physical | IMU ) Frame initial y-vector
    stream( Physical | IMU ) Frame initial z-vector

and the stream output interface is : 

    stream( Physical | IMU ) Frame initial x-vector
    stream( Physical | IMU ) Frame initial y-vector
    stream( Physical | IMU ) Frame initial z-vector

The three input streams are attached as well as the three output ones.

## Module operation

The module considers the three angles provided by the device configuration and apply successively the three fundamental rotations matrix around **z**, **y** and **x** axis of the referential, in this specific order.