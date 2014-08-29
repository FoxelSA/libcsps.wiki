## Overview

This extraction module has to read and extract data from IMU devices specific logs that are considered in the CSPS topology.

## Module nomenclature

The input stream of this extraction module is device-specific. The output streams consists, as shown on the following image, in two physical streams. One of the physical stream carry the IMU translational accelerometer measured physical quantities. The second stream carry the IMU gyroscope measured angular velocities.

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/imu-mod-DSIDE.png?raw=true" width="192"> 
</p>

The three components of the translational acceleration are provided in meters per square seconds. The angular velocity components coming from gyroscope are expressed in radian per seconds.

## Module interface

This section gives a summary of the module interface in terms of streams and devices : 

    Input  stream( Device specific | DEV ) Device specific
    Output stream( Physical        | IMU ) Gyroscope velocities
    Output stream( Physical        | IMU ) Translational accelerations

The output streams are attached.

## Module operation

The IMU extraction module has to know the input provided device type in order to call the specific extraction sub-module. Currently, the IMU extraction module is able to handle the following devices : 

* [ADIS16375 sensor](http://www.analog.com/en/mems-sensors/mems-inertial-measurement-units/adis16375/products/product.html)