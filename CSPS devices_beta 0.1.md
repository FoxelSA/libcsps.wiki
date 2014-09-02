## Overview

With modules, devices are the two complementary components of CSPS streams central concept. Two types of devices are defined : physical devices, that are related to real physical measurement units and virtual devices that are responsible for physical devices signals corssing. This pages gives a presentation of devices that are managable through CSPS library.

## Physical devices

Physical devices are understood as physical measurement units. As a results, physical devices are mostly considered by the extraction modules in order to initiate streams that are processed by the CSPS library. Those streams are then used by virtual devices to undertake signals crossing.

### Camera devices

Camera devices are responsible of two type of initial streams. The fisrt stream, more technical, is the link between time and camera image recording.

The second type of stream initiated by camera devices, much more complicated, are visual odometry component that are camera postioning and orientation through time. Through this point of view, a camera becomes a relative position and orientation measurement unit.

### GPS devices

GPS devices are responsible of initiating stream about earth attached position and altitude. Those devices, in the limit of their precision, are absolute positioning measurement units.

### IMU devices

As a pure inertial device, IMUs initiate relative translationnal acceleration and relative angular velocity streams. 

## Virtual devices