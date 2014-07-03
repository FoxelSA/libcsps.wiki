## csps-imu-modrd

The _csps-imu-modrd_ is in charge of reducing IMU signal sampling rate. This is performed more to reduce signal noise rather than lighten data weight. Usually, this module is used directly on streams coming from extraction module.

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/schemes/csps-imu-modrd.png?raw=true"height="384" width="512"> 
</p>

The previous image shows the general scheme of the _csps-imu-modrd_ IMU signal downsampling stream module and an overview of the input/output streams.

### Input streams

The _csps-imu-modrd_ wait identical streams that provided by the IMU extractor module. They consist in x, y, and z accelerations, x, y and z gyroscopic velocities and the timestamps.

### Output streams

The _csps-imu-modrd_ output streams are identical to the considered input streams. The contained data in each streams are simply downsampled according to the corresponding input stream, using the same downsampling factor.