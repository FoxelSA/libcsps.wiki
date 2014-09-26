## Overview

The concept of streams is a the central point of CSPS library and the modules have a close relationship with this concept. This pages gives a presentation of streams considered in the CSPS topology.

## CSPS streams

Streams are vectors of unidimensional array, that are called stream components and that stores physical quantities or information related to time. As mentioned in the CSPS constraints page, each stream have to carry a component that stores the timestamp related to the quantities stored in the other components. This section gives the detail available streams in the CSPS library.

### Physical stream

Because CSPS library as to handle earth positioning, acceleration, velocity and other three dimensional quantities, the considered information are often three dimensional floating point vectors. The physical stream is a generic stream that contains three floating components and a synchronization component as illustrated on the following image : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/image/release-v0_1/streams/phy-stream.png?raw=true" width="192"> 
</p>

The three _x_, _y_ and _z_ components of physical quantity carried by the stream are double precision floating point values. The synchronization component stores timestamp using unsigend 64-bits binary register.

### Integer unitary stream

Integer unitary streams are designed to carry single quantities that are time related. The component accompanying the synchronization component is able to store integer values such as timestamps or tags :

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/image/release-v0_1/streams/uni-stream.png?raw=true" width="192"> 
</p>

It follows that both component are unsigned 64-bits binary registers. The component related to the synchronization one can stores more than one information on the 64-bits for a given timestamp.

## Attached streams

Many quantities managed by CSPS library, such as information on camera attached frame, use more than one stream to store their data in order to keep defined stream types as low as possible. 

In those cases, the synchronization component of each stream is identical because streams carry similiar informations. Then, being module input or output streams, this component is imported or exported only once and those stream are said _attached_. In other words, attached streams share the same time discretization that is stored in their common synchronization component.