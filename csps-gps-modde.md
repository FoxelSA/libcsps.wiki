## csps-gps-modde

The _csps-gps-modde_ extraction module perform data extraction coming from GPS devices. It initiates five streams that contain information on position, signal quality and mesures timestamp.

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/schemes/csps-gps-modde.png?raw=true"height="384" width="512"> 
</p>

The previous image shows the general scheme of the _csps-gps-modde_ GPS extraction module and an overview of the input/output streams.

### Input stream

Because _csps-gps-modde_ is an extraction module, input can change according to the considered GPS device and the way it export its data. The _csps-gps-modde_ sub-modules are in charge of providing solutions to read raw data coming from GPS devices engaged in the positioning process.

### Output streams

The _csps-gps-modde_ initiate five streams. Three streams contain the latitude, longitude and altitude quantities. The module create also a stream for GPS signal quality characterization that include mesure fix, HDOP and the number of sattelites. The last stream is devoted to timestamps attached to each GPS mesure.
