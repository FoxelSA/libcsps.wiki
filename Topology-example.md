## Topology example

Considering only GPS and IMU device, it is possible to create a libcsps topology that provide complete results, that are the three coordinates of position and the three components of the three frame unit vectors. The following scheme gives the modules topology :

[<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/schemes/csps-mode-example.png?raw=true"height="286" width="500"> 
</p>](https://raw.githubusercontent.com/FoxelSA/libcsps/master/doc/img/schemes/csps-mode-example.png)

Considering the GPS device, the raw data are processed by the GPS extraction module. The five streams are then given as input to the GPS loss correction stream module. The five streams that come out of this stream module are then ready to be used by the query interface.

The IMU device data process starts with the extraction module. Without changing the nature of the streams, the IMU signal downsampling stream module reduce the sampling rate of the data. The acceleration and timestamps streams are then oriented toward the IMU gravity alignment module. There, the IMU device descriptor is updated. Finally, the descriptor, the gyroscopic and the timestamps streams are given to the IMU relative frame integration stream module.

After this process, the query interface has access to earth position and the orientation of the camera throught latitude, longitude, altitude and the three unit vectors of the relative frame.

## Demonstration

Using libcsps with the example topology on a set of data recorded in the city of geneva, the following position and orientation of the camera has been rendered using a simple OpenGL application : 

[<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/csps-example-1.png?raw=true"height="500" width="500"> 
</p>](https://raw.githubusercontent.com/FoxelSA/libcsps/master/doc/img/csps-example-1.png)

The following image gives a closer view of the results provided by the libcsps for the camera motion tracking : 


[<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/csps-example-2.png?raw=true"height="500" width="500"> 
</p>](https://raw.githubusercontent.com/FoxelSA/libcsps/master/doc/img/csps-example-2.png)

It uses the libcsps query interface to ask the camera position and orientation each half seconds of the trajectory.