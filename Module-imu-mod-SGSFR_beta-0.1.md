## Overview

This module is devoted to IMU signals sampling frequency reduction. This module is typically used when device sensor sampling rate is high, inducing adverse noise-signal ratio and large data load.

## Module nomenclature

The module input consists in two physical streams that carry IMU gyroscopic velocities and translational accelerations. The following image gives an illustration of the module nomenclature : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/image/release-v0_1/modules/imu-mod-SGSFR.png?raw=true" width="192"> 
</p>

After signal sampling frequency reduction, the module creates two identical physical streams as output that carry the downsampled input quantities.

## Module interface

This section gives a summary of the module interface in terms of streams and devices. The order of devices and streams is given as waited by the module. The devices interface is given by : 

    device( Physical ) IMU sensor

The stream input interface is : 

    stream( Physical | IMU ) Gyroscopic velocities
    stream( Physical | IMU ) Translational accelerations

and the stream output interface is : 

    stream( Physical | IMU ) Downsampled gyroscopic velocities
    stream( Physical | IMU ) Downsampled translational accelerations

The two input streams are attached as well as the two output streams.

## Module operation

The sampling frequency reduction algorithm operates through signal accumulation and averaging. For a given signal **s** = { s(i) } with _i_ going from _1_ to _n_, _s(i)_ being the signal sample at time _i_, and a reduction factor of _f_, the length of the downsampled signal **r** is computed as follows : 

&nbsp;&nbsp;&nbsp;&nbsp;m = [n / f]

where _[]_ designate the integer part. For a given _j_, the frequency reduced sample _r(j)_ of **r** is computed as follows : 

&nbsp;&nbsp;&nbsp;&nbsp;r(j) = (1 / f) &sum;(k = u,v) s(k);

with

&nbsp;&nbsp;&nbsp;&nbsp;u = (j - 1) * f <br>
&nbsp;&nbsp;&nbsp;&nbsp;v = (j * f) - 1

Using this reduction algorithm, if the input signal length is not a multiple of _f_, the last incomplete segment is simply not considered.