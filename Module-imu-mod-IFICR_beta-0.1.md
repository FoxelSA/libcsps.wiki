## Overview

## Module nomenclature


<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/imu-mod-IFICR.png?raw=true" width="192"> 
</p>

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
