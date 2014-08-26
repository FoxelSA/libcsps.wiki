## Overview

The concept of streams is the central point of CSPS library and the devices have a close relationship with this concept. This pages gives a presentation of the implemented devices and their role and the stream they can handle through CSPS modules.

  <math>
    <mrow>
      <mi>a</mi>
      <mo>⁢</mo>
      <msup>
        <mi>x</mi>
        <mn>2</mn>
      </msup>
      <mo>+</mo>
      <mi>b</mi>
      <mo>⁢</mo>
      <mi>x</mi>
      <mo>+</mo>
      <mi>c</mi>
    </mrow>
  </math>

## Devices streams

Streams are vectors of unidimensional array, that are called stream components, that stores physical quantities according to time. As mentioned in the CSPS constraints page, each stream have to carry a component that stores the timestamp related to the quantities stored in the other components.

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