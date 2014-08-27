## Overview

This extraction module is in charge of extracting geographic information coming from GPS devices that are engaged in the CSPS topology.

## Nomenclature

While this module is an extraction module, it has to handle extraction of information coming out of the different GPS devices engaged in the CSPS process. Then, the module input stream is device specific. The output stream consists simply in an GPS stream. The following image schematize the module nomenclature : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/gps-mod-DSIDE.png?raw=true" width="192"> 
</p>

The extraction module simply extract data from the devices logs. Signal quality is not taken into account and bad GPS measures are not removed.