## Overview

This module is devoted to gravity-less acceleration vector extraction from IMU device measures. In order to perform gravity component removal, translational acceleration has to be considered as well as camera attached time integrated frame. For this module operation, the camera attached frame has to be earth aligned.

## Module nomenclature

This stream module waits four input physical streams. The first stream has to provide translationnal accelerations obtained through IMU sensors. The three other physical streams have to carry time integrated components of the three vectors that define the camera attached frame. The nomenclature of the module is shown on the following image : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/image/release-v0_1/modules/imu-mod-GYLAE.png?raw=true" width="192"> 
</p>

The module provides a single physical stream that carry the three components of the gravity-less extracted acceleration.

## Module interface

This section gives a summary of the module interface in terms of streams and devices. The order of devices and streams is given as waited by the module. The devices interface is given by : 

    device( Physical ) IMU sensor

The stream input interface is : 

    stream( Physical | IMU ) Translational accelerations
    stream( Physical | IMU ) Frame x-vector
    stream( Physical | IMU ) Frame y-vector
    stream( Physical | IMU ) Frame z-vector

and the stream output interface is : 

    stream( Physical | IMU ) Gravity-less translational accelerations

The three last input streams are attached.

## Module operation

The IMU earth self-alignment procedure that is considered as initial conditions for frame integration allow to know the direction of the gravity according time. A simple substraction is performed for now.