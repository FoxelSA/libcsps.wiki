## Overview

The concept of streams is the central point of CSPS library and the devices have a close relationship with this concept. This pages gives a presentation of the implemented devices and their role and the stream they can handle through CSPS modules.

## CSPS streams

Streams are vectors of unidimensional array, that are called stream components, that stores physical quantities according to time. As mentioned in the CSPS constraints page, each stream have to carry a component that stores the timestamp related to the quantities stored in the other components. This section gives the detail of considered streams in the CSPS library.

### Physical stream

Because CSPS library as to handle earth positioning, the considered physical quantities are three dimensional. The physical stream is a generic stream that contains three floating components and a synchronization component as illustrated on the following image : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/streams/phy-stream.png?raw=true" width="192"> 
</p>

The three _x_, _y_ and _z_ components of physical quantity carried by the stream are double precision floating point values. The physical stream is then able to carry wide range of information such as positions, velocities, accelerations, angular velocities and so on.

### GPS specific stream

A GPS stream has to carry absolute earth attached position and altitude. Moreover, compacted informations on measure quality is also necessary for CSPS GPS signal processing. Following the CSPS constraints, a synchronization component is also carried by the GPS stream.

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/streams/gps-stream.png?raw=true" width="192"> 
</p>

## Physical devices

Physical devices are understood as physical measurement units. As a results, physical devices are mostly considered by the extraction modules in order to initiate streams that are processed by the CSPS library. 

### Camera devices

Camera devices are responsible of two type of initial streams. The fisrt stream, more technical, is the link between time and camera image recording.

The second type of stream initiated by camera devices, much more complicated, are visual odometry component that are camera postioning and orientation through time. Through this point of view, a camera becomes a relative position and orientation measurement unit.

### GPS devices

GPS devices are responsible of initiating stream about earth attached position and altitude. Those devices, in the limit of their precision, are absolute positioning measurement units.

### IMU devices

As a pure inertial device, IMUs initiate relative translationnal acceleration and relative angular velocity streams. 

## Virtual devices