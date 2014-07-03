## Extraction modules

The extraction modules are the frontend of libcsps. Their role is to read physical device log in their specific format. For example, an extraction module is dedicated for GPS data extraction. In order to use different GPS and GPS output format, this extraction module has several sub-module dedicated to a specific data format coming from a specific GPS device. After data extraction, the modules initiate streams in a standard format expected by the stream modules.

### Implemented modules

The following list gives access to the page of currently implemented extraction modules. The page related to each modules gives more information about them.

[csps-gps-modde : module for GPS devices](csps-gps-modde) <br>
[csps-imu-modde : module for IMU devices](csps-imu-modde) <br>
[csps-cam-modde : module for camera sensors](csps-cam-modde) <br>