## Overview

This GPS stream related module is devoted to positioning measures filtering using quality informations provided by the device itself. Information on satellite count, horizontal dilution of position and measure fix are considered to determine measure quality. Measures that are below the defined threshold are simply removed.

## Module nomenclature

This stream module wait a GPS stream as input. Typically, this module is used just after GPS data extraction in order to remove bad signal due to satellite loss caused by objets, building or tunnels. A GPS stream is given as module output after filtering. This following image gives a sketch of the module nomenclature : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/gps-mod-SGNQF.png?raw=true" width="192"> 
</p>

Because module output is a GPS stream, quality informations of kept measures are preserved for subsequent modules.

## Module details