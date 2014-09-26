## Overview

This module is in charge of camera attached orientation frame time integration using a simple explicit numerical scheme. Initial conditions have to be available in order to compute numerical time integration. 

## Module nomenclature

This stream module waits four physical streams as input. Three physical streams have to carry the three unit vectors three dimensional components that are considered as initial conditions. Typically, those initial vectors are provided by earth self-alignment procedure based on inertial still ranges. The last physical stream have to carry IMU angular velocities. The following image shows the module nomenclature : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/image/release-v0_1/modules/imu-mod-IFETI.png?raw=true" width="192"> 
</p>

Three physical streams are initiated by the module. Each one stores the three components of one unit vectors integrated over time of the camera attached frame. The synchronization component of the three output streams is identical to the input IMU angular velocities component.

## Module interface

This section gives a summary of the module interface in terms of streams and devices. The order of devices and streams is given as waited by the module. The devices interface is given by : 

    device( Physical ) IMU sensor

The stream input interface is : 

    stream( Physical | IMU ) Gyroscopic velocities
    stream( Physical | IMU ) Frame initial x-vector
    stream( Physical | IMU ) Frame initial y-vector
    stream( Physical | IMU ) Frame initial z-vector

and the stream output interface is : 

    stream( Physical | IMU ) Frame x-vector
    stream( Physical | IMU ) Frame y-vector
    stream( Physical | IMU ) Frame z-vector

The three last input stream are attached as well as the output streams.

## Module operation

The IMU gyroscope sensor provides angular velocities according to devices defined axis. The considered equation of motion, usually called Poisson relation, is given by : 

&nbsp;&nbsp;&nbsp;&nbsp;d(**u**)/dt = **&omega;** &times; **u**

where **u** is a frame unit vector, **&omega;** being the angular velocity vector. The **&omega;** vector is provided by the IMU device sensors when **u** is given by initial conditions typically provided by earth self-alignment.

Because earth selft-alignment is based on an automatically detected inertial still range, the initial conditions can be defined anywhere according to time. As a result, numerical integration have to be peformed according to time direction from initial conditions and also against time flow from those same conditions. Two simple explicit numerical schemes are considered for unit vectors components integration : 

&nbsp;&nbsp;&nbsp;&nbsp;u&ordf;(i+1) - u&ordf;(i) = h(i) &#402;(**&omega;**(i),**u**(i),t(i))

for time direction integration and : 

&nbsp;&nbsp;&nbsp;&nbsp;u&ordf;(i) - u&ordf;(i-1) = h(i) &#402;(**&omega;**(i),**u**(i),t(i))

for integration against time flow. In the previous relation, _a_ = _x_, _y_, _z_ and h(i) designate the time step value for time _i_.