## Overview

Streams are the central concept of CSPS library and are managed through modules related to devices. The CSPS topology is the way module and streams are linked together, as well as modules and devices. This pages gives a presentation of topology edition standard as implemented in the library.

## Topology edition

Topology are given to CSPS library in a simple formated text file. First of all, devices engaged in the topology have to be given befor editing links between modules through streams. Considering an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera device, the definition line waited by the topology parser is as follow : 

&nbsp;&nbsp;&nbsp;&nbsp;**device** cam **model** EYESIS4PI **tag** eyesis4pi **end**

Bold words are topology edition keywords. The _device_ keyword indicates that the current line defines a new device. The device type has to be given just next, here with _cam_ parameter for camera device. The _model_ keyword precede camera model. Assuming that the same device model can be engaged more than once in the CSPS topology, a _tag_ can be given to differentiate them.

As devices are specified, the link edition between module can be given. To initiate streams, device related specific extraction module have to be initially considered. The following line gives an example related to GPS initial extraction : 

&nbsp;&nbsp;&nbsp;&nbsp;**module** gps-mod-DSIDE ls20031 **end**

The _module_ keyword indicates that the line defines a module call. The called module name has to be given as next parameter. Then, the device _tag_ of the considered device has to be given, assuming that the device is already declared. Because this example shows extraction module call, no previous stream are considered. The following line gives an example of stream module call : 

&nbsp;&nbsp;&nbsp;&nbsp;**module** gps-mod-SGNQF ls20031 mod-DSIDE **end**

As extraction module call, the module name is given just after _module_ keyword. Then a list of device tag is given according to module expectations. Finally, the list of previous stream initiator module is given according to waited input stream.