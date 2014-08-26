## Overview

The CSPS library has to handle different type of incoming information and has the responsibility to process them in order to achieve a generic and precise positioning task. Because it is designed to handle any type of device in any number, the complexity of the library topology can increase quickly. This is the reason why the internal structure of the library is subject to strong constraints that are detailed here.

## Stream constraints

This section is devoted to constraints applied on streams. The streams, that can carry many components, have to follow the constraints defined here. Starting with the constraint on component synchronization : 

> **Synchronization constraint** 

> Any stream own a synchronization component that stores CSPS timestamps. Each atomic value stored in an other component of the considered stream has to correspond to the timestamp value stored at the same offset in the synchronization component.

> In other word, the number of timestamp values stored in the synchronization component has to be identical to the number of stored value in any other component of the considered stream.

The next constraint links any stream to a specific physical or virtual device : 

> **Device related constraint**

> A given stream is related to a device, physical or virtual. This relation is materialized by a descriptor structure and the topology of the stream components.

## Module constraints

This section gives the constraints related to the extraction and stream modules engaged in the CSPS library. Starting with the constraint on stream interface : 

```**Interface constraint**

A given module can consider multiple input streams, each related to a specific device and can engage only one output stream.```

    