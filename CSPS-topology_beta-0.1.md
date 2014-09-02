## Overview

Streams are the central concept of CSPS library and are managed through modules related to devices. The CSPS topology is the way module and streams are linked together, as well as modules and devices. This pages gives a presentation of topology edition standard as implemented in the library.

## Topology edition

Topology are given to CSPS library in a simple formated text file. First of all, devices engaged in the topology have to be given befor editing links between modules. Considering a camera device, the definition line waited by the parser is as follow : 

&nbsp;&nbsp;&nbsp;&nbsp;**device** cam **model** EYESIS4PI **tag** eyesis4pi **end**

The _device_ keyword indicates device definition. The device type is then given, here with _cam_ parameter. The _model_ keyword precede camera model. To deal with ambiguities, devices are referenced with a tag.

For module link edition, initial streams are initiated through extraction modules. Those module are device specific and are called in the following form : 

&nbsp;&nbsp;&nbsp;&nbsp;**module** gps-mod-DSIDE ls20031 **end**

The _module_ keyword indicates a module call. The called module name has to be given as next parameter. Then, the device _tag_ of the considered device has to be given. Because this example shows extraction module call, input stream are implicitly known. Stream module call is illustrated here : 

&nbsp;&nbsp;&nbsp;&nbsp;**module** gps-mod-SGNQF ls20031 mod-DSIDE **end**

As extraction module call, the module name is given just after _module_ keyword. Then a list of device tag is given according to module expectations. The modules names that initiated stream considered as input is then provided.

The device types that can be considered is given in the following list with the currently implemented devices model given in brackets : 

    cam( 
    &nbsp;&nbsp;&nbsp;&nbsp;EYESIS4PI, 
    &nbsp;&nbsp;&nbsp;&nbsp;NC353L-369-IMU-GPS 
    ) Camera devices and models
    gps( LS20031 ) GPS devices and models
    imu( ADIS16375 ) IMU devices and models

