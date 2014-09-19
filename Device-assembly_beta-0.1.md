## Overview

This page is devoted to describe device assembly used in the photogrammetry and moreover how the differents positioning parts are related each other. The presented assemblies are the main considered devices for which CSPS has been developped.

## Elphel Eyesis4Pi

The [Elphel Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera assembly are 26 sensors device that is able to record the entire sphere surrounding the device. In addition, two stereo pairs are mounted with the two corresponding sensor of the device top. It comes with a GPS reciever and an inertial measurement unit as illustrated on the following image ([_copyright (c) Elphel, Inc. under CC BY-SA 3.0_](http://www3.elphel.com/index.php)) : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/devices/eyesis4pi-model.jpg?raw=true" width="384"> 
</p>

The GPS reciever is at center-top of the assembly when the IMU is just above. Looking the device from the top and considering a horizontal sensors crown slice, the measurement axis of the IMU are as follows : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/devices/eyesis4pi-imu.png?raw=true" width="256"> 
</p>

The **x** axis of the IMU points in the direction of the 10 and 24 sensors when the **y** axis points towards sensor 8. The **z** axis is oriented in the direction of the camera top in order to have a direct frame.

## NC353L-369-IMU-GPS

The [NC353L-369-IMU-GPS](http://www3.elphel.com/nc353l-369-imu-gps) camera is a single sensor camera that is provided with a GPS reciever and an inertial measurement unit. The IMU is attached to the camera as illustrated in the following image _(copyright (c) Elphel, Inc. under CC BY-SA 3.0)_ : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/devices/nc353l-369-imu-gps-model.jpg?raw=true" width="384"> 
</p>

Looking the device assembly from the top on which IMU is fixed, the measurement axis of the IMU are as follows : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/devices/nc353l-369-imu-gps-imu.png?raw=true" width="256"> 
</p>

The **x** axis point against the direction of the sensors when the **y** point in the right direction. In order to have a direct frame, the **z** axis point upward.