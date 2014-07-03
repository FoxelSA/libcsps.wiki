## csps-imu-modga

The _csps-imu-modga_ is dedicated to gravity auto-alignment process. Its role is to detect position of gravity mesured by the IMU device in order to initialize the relative frame with one of its vector pointing in the same direction as gravity. This alignment assume that the camera, and so the IMU device, has a short peroid of time without motion.

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/schemes/csps-imu-modga.png?raw=true"height="384" width="512"> 
</p>

The previous image shows the general scheme of the _csps-imu-modga_ IMU gravity alignment stream module and an overview of the input/output streams.

### Input streams

The input streams of the _csps-imu_modga_ are the three components of the acceleration provided by the IMU device and the corresponding timestamps.

### Output streams

The _csps-imu-modga_ has no output streams. Nevertheless, it affects the IMU device descriptor by setting initial conditions on relative frame used by the IMU relative frame intgration stream module.