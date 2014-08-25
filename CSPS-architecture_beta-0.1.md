## Overview

The libcsps is designed to be easy to enhance without having to go deep into the code. The overall architecture is based on the notion of streams coming from the different physical devices, that are engaged in the motion tracking process of the camera, and from virtual devices that realize signals crossing.

The streams are initiated through extraction modules, that are specific to a given type of physical device, and provided to the stream modules in order to process them. The stream modules, that are related to a specific device, physical or virtual, can consider those streams to perform specific computation according to desired results.

### Modules architecture

The libcsps modules have a common generic architecture. A module recieve streams as input and export its results in output streams. Moreover, a module recieve a descriptor of the device on which it is related. The module can modify the descriptor, but in any case, it has to return it to the calling function.

### Extraction modules

The extraction modules are the frontend of the libcsps. They have the responsibility to read physical device logs, in their specific form, to engage streams that follow a standarized format. The streams that come out of those module carry usually raw data that stream modules have to process in order to correct and synchronize them.

### Stream modules

The stream modules can perform specific task on specific streams that can be provided by a extraction modules or an other stream module. Each module of this type has to perform a specific and well identifed task.

The stream modules can consider specific streams to process them and by this way simply being a step for those specific streams. It can also consider streams coming from different modules to create a new kind of streams for signals synchronization typically. It is so because at end, no matter how many physical devices are considered, the usual libcsps result is twelve streams and a time one that represent the position and orientation of the camera. The role of libcsps is then to reduce all the incoming information in this specific form.

### Query interface

The libcsps provides also a interface for query in order to easely ask the camera position and orientation on the base of a time value. This interface consists simply in functions that answer the desired information asked by the client software.