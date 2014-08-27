## Overview

This GPS stream related module is devoted to positioning measures filtering using quality informations provided by the device itself. Information on satellite count, horizontal dilution of position and measure fix are considered to determine measure quality. Measures that are below the defined threshold are simply removed.

## Module nomenclature

This stream module wait a GPS stream as input. Typically, this module is used just after GPS data extraction in order to remove bad signal due to satellite loss caused by objets, building or tunnels. A GPS stream is given as module output after filtering. This following image gives a sketch of the module nomenclature : 

<p align="center">
<img src="https://github.com/FoxelSA/libcsps/blob/master/doc/img/modules/gps-mod-SGNQF.png?raw=true" width="192"> 
</p>

Because module output is a GPS stream, quality informations of kept measures are preserved for subsequent modules.

## Module operation

The module reads three information about each GPS measure and determine if measure has to be kept or removed. The first information is the measure fix. The following table gives the applied filter by the module according to fix value : 

| Decision | Fix | Description |
|----------|-----|-------------|
| Removed  | 0   | Invalid     |
| Kept     | 1   | GPS fix (SPS) |
| Kept     | 2   | DGPS fix |
| Kept     | 3   | PPS fix |
| Kept     | 4   | Real Time Kinematic |
| Kept     | 5   | Float RTK  |
| Removed  | 6   | Estimated (dead reckoning) (2.3 feature) |
| Removed  | 7   | Manual input mode |
| Removed  | 8   | Simulation mode |

    Removed : 0 (invalid)
    Kept    : 1 (GPS fix (SPS))
    Kept    : 2 (DGPS fix)
    Kept    : 3 (PPS fix)
    Kept    : 4 (Real Time Kinematic)
    Kept    : 5 (Float RTK)
    Removed : 6 (estimated (dead reckoning) (2.3 feature))
    Removed : 7 (Manual input mode)
    Removed : 8 (Simulation mode)

After fix filtering, the number of satellite used for the measure is considered. The filter reject every measure that was performed used less than six satellites.

Finally, the horizontal dilution of position (HDOP) is considered. Each measure that comes with a dilution greater than 4.00 are removed by the filter.