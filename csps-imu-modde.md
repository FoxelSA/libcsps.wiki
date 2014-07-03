## csps-imu-modde

The _csps-imu-modde_ extraction module perform data extraction coming from IMU devices. It initiates a seven streams carrying acceleration, gyroscope and time information.

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/schemes/csps-imu-modde.png?raw=true"height="384" width="512"> 
</p>

The previous image shows the general scheme of the _csps-imu-modde_ IMU extraction module and an overview of the input/output streams.

### Input stream

Because _csps-imu-modde_ is an extraction module, input can change according to the considered IMU device and the way it export its data. The _csps-imu-modde_ sub-modules are in charge of providing solutions to read raw data coming from IMU devices engaged in the positioning process.

### Output streams

The _csps-imu-modde_ initiates seven streams. Streams are devoted to relative inertial quantities that are the x, y and z components of the accelerometer and the x, y and z gyroscopic velocities. It also initiates the stream that carry the timestamp information of each mesure provided by the IMU device.