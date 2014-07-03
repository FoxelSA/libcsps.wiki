## csps-imu-modfi

The _csps-imu-modfi_ is in charge of relative frame integration. Based on the gyroscopic velocities, the frame attached to the IMU device is integrated over time.

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/schemes/csps-imu-modfi.png?raw=true"height="384" width="512"> 
</p>

The previous image shows the general scheme of the _csps-imu-modfi_ IMU frame integration stream module and an overview of the input/output streams.

### Input streams

The input streams of _csps-imu-modfi_ consist in gyroscopic velocities and the corresponding timestamp stream. The IMU device descriptor carry the information about initial conditions of the relative frame to integrate.

### Output streams

The output streams of _csps-imu-modfi_ consist in nine streams that contain the three components of each of the three relative frame unit vectors. It also provide the timestamps stream.