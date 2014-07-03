## csps-imu-modaa

The _csps-imu-modaa_ stream module is in charge of extracting the absolute acceleration provided by an IMU device. It role is to remove gravity acceleration component in order to retrieve the absolute acceleration of the camera over time.

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/schemes/csps-imu-modaa.png?raw=true"height="384" width="512"> 
</p>

The previous image shows the general scheme of the _csps-imu-modaa_ IMU absolute acceleration stream module and an overview of the input/output streams.

### Input streams

The _csps-imu-modaa_ takes the x, y and z component of the acceleration provided by the IMU device and the three components of each three relative frame vectors as input streams. It also read the timestamps streams related to the acceleration streams and the integrated frame vectors streams.

### Output streams

The output streams consist in x, y and z components of the absolute acceleration and the timestamps relatives to the outputed absolute acceleration.