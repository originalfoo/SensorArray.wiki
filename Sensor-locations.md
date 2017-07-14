# Unsorted

* Anemometer
* Bolometer - air quality or ground facing
* Celiometer - calculate or implement Binocular Fisheye Cloud Photogrammetry
* Dosimeter - alpha sensor will need to be ground facing, rest could be air quality?
* Fulmenometer - either photonics or air quality
* Sonorometer - either photonics or ground facing
* Microwave proximity sensor - TBC
* Pluviometer - TBC (depends on disdrometer)

# Photonics Module

Sky facing photonics & heliotrope.

* Binocular Fisheye Cloud Photogrammetry
    * TBC
* Diluculumphotometer
    * likely on heliotropic platter
* Heliophotometer
    * on heliotropic platter
* Heliospectrometer
    * on heliotropic platter
* Nitorometer
    * on heliotropic platter
* Pyranometer
    * likely on heliotropic platter
* Pyrheliometer
    * on heliotropic platter
* Thermometer
* UV Radiometer (sky facing)

# Air Quality Module

Gas & PM sensing, processing, telemetry. Note: Processing & telemetry could be separated in to separate module if required.

* CPU, RAM & Telemetry
* Dry-bulb thermometer
* Gas Spectrophotometer
* GPS
* Nephelometer
    * TBC
* SDR
    * TBC
* Thermometer

# Ground Facing Module

* IMU - accelerometer, gyroscope, magnetometer
    * needs to be away from heliotrope motors in photonics module
* Barometer
* Disdrometer
    * TBC
* Flagrometer
    * needs to be away from Stevenson Screen heat plume
    * possibly allow adjustment of sensor positions?
* Hygrometer
* Leaf Wetness
    * TBC
* Pyrgeometer
    * ensure no incident sunlight from sky during sunrise/sunset
* Scintillometer
    * TBC
* Thermometer & Thermopile
* UV Radiometer (ground facing)

# Calculated Metrics

* Albedometer - derived from Pyranometer/Pyrgeometer
* Altimeter - derived from GPS/IMU
* Atmometer
* Clinometer
* Forest fire weather index
* Heat Index
* Mixing Ratio
* Rospunctometer
* Theodolite
* Wet-bulb temperature
* Wind Chill Index