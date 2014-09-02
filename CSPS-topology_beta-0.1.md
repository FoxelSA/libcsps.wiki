## Overview

Streams are the central concept of CSPS library and are managed through modules related to devices. The CSPS topology is the way module and streams are linked together, as well as modules and devices. This pages gives a presentation of topology edition standard as implemented in the library.

## Topology edition

Topology are given to CSPS library in a simple formated text file. First of all, devices engaged in the topology have to be given befor editing links between modules through streams. Considering an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera device, the definition line waited by the topology parser is as follow : 

&nbsp;&nbsp;&nbsp;&nbsp;**device** cam **model** EYESIS4PI **tag** eyesis4pi **end**

Bold words are topology edition keywords. The **device** keyword indicates that the current line defines a new device. The device type has to be given just next, here with _cam_ parameter for camera device. The **model** keyword precede camera model. Assuming that the same device model can be engaged more than once in the CSPS topology, a _tag_ can be given to differentiate them.