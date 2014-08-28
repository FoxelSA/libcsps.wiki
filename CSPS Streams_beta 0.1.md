## Overview

The concept of streams is the central point of CSPS library and the devices have a close relationship with this concept. This pages gives a presentation of the stream used in the CSPS library.

## CSPS streams

Streams are vectors of unidimensional array, that are called stream components, that stores physical quantities according to time. As mentioned in the CSPS constraints page, each stream have to carry a component that stores the timestamp related to the quantities stored in the other components. This section gives the detail of considered streams in the CSPS library.

### Physical stream

Because CSPS library as to handle earth positioning, the considered physical quantities are three dimensional. The physical stream is a generic stream that contains three floating components and a synchronization component as illustrated on the following image : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/streams/phy-stream.png?raw=true" width="192"> 
</p>

The three _x_, _y_ and _z_ components of physical quantity carried by the stream are double precision floating point values. The physical stream is then able to carry wide range of information such as positions, velocities, accelerations, angular velocities and so on.

### Floating unitary stream

Floating unitary streams are created to carry one dimensional physical quantities that depends on time. The floating stream component contains double precision floating point values.

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/streams/unf-stream.png?raw=true" width="192"> 
</p>

The floating unitary stream are able to carry variety of different quantities such as one dimensional physical quantities or quantities vectors as initial conditions for example.

### Integer unitary stream

Integer unitary streams are designed to carry single quantities that are time related. The component that is stored by the the stream with the synchronization component is able to store integer values such as timestamps or tags.

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/streams/uni-stream.png?raw=true" width="192"> 
</p>