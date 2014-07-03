## csps-gps-modrs

The _csps-gps-modrs_ is a stream module that is in charge of GPS signal loss correction. It detect where GPS signal is lost or has poor quality in order to perform correction. The correction consists simply in spline functions that fill the gap induced by signal loss.

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/schemes/csps-gps-modrs.png?raw=true"height="384" width="512"> 
</p>

The previous image shows the general scheme of the _csps-gps-modrs_ GPS loss correction module and an overview of the input/output streams.

### Input streams

The input streams consists in five streams identical as the streams provided by the GPS extraction module. The streams contain geographic position, signal quality information and timestamps.

### Output streams

The output streams are identical to the input streams. The geographic information in output streams, that are latitude, longitude and altitude, are corrected to remove GPS signa loss.