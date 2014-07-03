## Stream modules

The stream modules are the core of the libcsps. They role, based on streams corresponding to their purpose, is to perform operation such as correction or synchronization of the data carried through those streams. Stream modules can simply modify streams without changing their structure or consider streams coming from multiple other modules to initiate new streams.

A stream module is related to a specific device or, in case of streams creation based on multiple module outputs, can be related to a virtual device. That can be the case when positioning on the base of camera sensors and GPS are crossed to induce a more accurate position.

### Implemented modules

The following list gives access to the page of currently implemented stream modules by category. The page related to each module gives more information about them. The following links give access to the pages of GPS related stream module : 

[csps-gps-modrs : module for GPS loss correction](csps-gps-modrs) <br>

The links below give access to the pages of IMU related stream modules : 

[csps-imu-modrd : module for signal downsampling](csps-imu-modrd) <br>
[csps-imu-modfi : module for relative frame integration](csps-imu-modfi) <br>
[csps-imu-modaa : module for absolute acceleration extraction](csps-imu-modaa) <br>
[csps-imu-modga : module for gravity alignment](csps-imu-modga) <br>
