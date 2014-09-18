## Overview

## Module nomenclature


<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/imu-mod-IOBMA.png?raw=true" width="192"> 
</p>

## Module interface

This section gives a summary of the module interface in terms of streams and devices. The order of devices and streams is given as waited by the module. The devices interface is given by : 

    device( Physical ) IMU sensor
    device( Physical ) GPS reviever

The stream input interface is : 

    stream( Physical | GPS ) Geopositions

and the stream output interface is : 

    stream( Physical | IMU ) Frame initial x-vector
    stream( Physical | IMU ) Frame initial x-vector
    stream( Physical | IMU ) Frame initial x-vector

The three last input stream are attached as well as the output streams.

## Module operation
