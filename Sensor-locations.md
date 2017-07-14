# Unsorted

* Anemometer
* Celiometer - calculate, or implement Binocular Fisheye Cloud Photogrammetry?
* Microwave proximity sensor - TBC (unlikely)
* Pluviometer - TBC (pending decision on disdrometer implementation)

# Photonics Module

Sky facing photonics & heliotrope.

* Binocular Fisheye Cloud Photogrammetry
    * TBC
* Diluculumphotometer
    * likely on heliotropic platter
* Emitters
    * ring of IR / white LEDs
* Fulmenometer (optical)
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
* Rangefinder
    * on heliotropic platter
    * must be capable of scanning horizontal plane around sensor array
    * must be capable of scanning area above sensor array
* Thermometer
* UV Radiometer (sky facing)

# Air Quality Module

Gas & PM sensing, processing, telemetry. Note: Processing & telemetry could be separated in to separate module if required.

* CPU, RAM & Telemetry
* Dosimeter (beta, gamma, muon)
* Dry-bulb thermometer
* Fulmenometer (EM)
* Gas Spectrophotometer
* GPS
* Nephelometer
    * TBC
* SDR
    * TBC
* Thermometer

# Ground Facing Module

* IMU - accelerometer, gyroscope, magnetometer
    * affected by motors in photronics heliotrope
* Barometer
* Bolometer
    * affected by motors in photronics heliotrope
    * affected by EMI from processor and telemetry
* Disdrometer
    * TBC - possibly a rear-facing IR TOF camera
* Dosimeter (alpha)
* Emitters
    * neopixel ring
    * rear-facing IR for disdrometer?
* Flagrometer
    * needs to be away from Stevenson Screen heat plume
    * possibly allow adjustment of sensor positions?
* Fulmenometer (sonic)
    * TBC
* Hygrometer
* Leaf Wetness
    * TBC
* Pyrgeometer
    * ensure no incident sunlight from sky during sunrise/sunset
* Scintillometer
    * TBC
* Sonorometer
    * one or several mics? ideally ultrasound capable
* Speaker/Sounder
    * Likely piezoelectric buzzer
* Thermometer & Thermopile
* UV Radiometer (ground facing)
    * ensure no incident sunlight from sky during sunrise/sunset

# Calculated Metrics

* Albedometer - derived from Pyranometer/Pyrgeometer
* Altimeter - derived from GPS/IMU
* Atmometer
* Clinometer - from IMU
* Forest fire weather index
* Heat Index
* Mixing Ratio
* Rospunctometer - from Hygrometer/Thermometer
* Theodolite - from GPS/IMU
* Wet-bulb temperature
* Wind Chill Index