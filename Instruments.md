### Accelerometer (3-axis)

* Likely a BNO055

### [Albedometer](https://www.esr.org/outreach/glossary/albedo.html)

* Determines albedo by comparing values between the Pyranometer and Pyrgeometer
    * Could potentially make life easier by just having two dedicated thermopile sensors?
* Must ensure that solar radiation does not affect the Pyrgeometer during sunset and sunrise

### Altimeter

* Deduce from barometer or GPS?

### [Anemometer](https://en.wikipedia.org/wiki/Anemometer)

* Measures wind speed and direction
* Probably use 3 or 4 barometers to detect air pressure on different sides of sensor array
    * Would be better to use ultrasonic or microwave for better harsh weather survival
* Will probably need housing behind hydrophobic membranes, or use IP67 MEMS chips
* If possible, also detect vertical wind speed - to determine [Eddy covariance flux](https://en.wikipedia.org/wiki/Eddy_covariance), which can be used for Atmometer calculations

### [Atmometer](https://en.wikipedia.org/wiki/Atmometer)

* Measures rate of evaporation to atmosphere
* Can be [estimated mathematically](https://en.wikipedia.org/wiki/Evapotranspiration#Estimating_evapotranspiration)
* Useful to determine how much watering is needed for crops

### [Barometer](https://en.wikipedia.org/wiki/Barometer)

* Measures atmospheric pressure
* Also investigate QNH = atmospheric pressure adjusted to sea level

### [Bhangmeter](https://www.wikiwand.com/en/Bhangmeter)

* Detects nuclear denotations (optical, x-ray, infrasound, etc)
* We extend concept to detect anything that makes a bang (car backfire, lightning, gunshot...)

### [Bolometer](https://en.wikipedia.org/wiki/Bolometer)

* Measures incident EM radiation
* Variants can be used to measure microwave radiation
* See also: Radiometer

### [Ceilometer](https://en.wikipedia.org/wiki/Ceilometer)

* Measures height of cloud base
* Can possibly be roughly [derived from dew point](http://www.answers.com/Q/How_to_calculate_cloud_size_and_height_from_the_ground)
    * [cloud base from dew point & temp](https://www.easycalculation.com/weather/cloud-base.php)
    * [cloud alt & temp from dew point & temp](https://www.easycalculation.com/weather/cloud.php)

### [Clinometer](https://en.wikipedia.org/wiki/Inclinometer)

* Measures angle above/below horizon
* Useful for initial setup, and also hand-held use
* Uses the IMU

### [Diluculumphotometer](http://makezine.com/projects/twilight-photometer/)

* Operates during twilight (sunrise, sunset)
* Measures particulate at different layers of atmosphere just above earth shadow
* Can more info be gained via the spectrometer?

### [Dosimeter](https://en.wikipedia.org/wiki/Dosimeter)

* Measures ionising radiation
    * alpha; sensor must be exposed to external environment
    * beta; sensor must not be obstructed by metals
    * gamma; sensor must not be obstructed by dense materials
    * muons; doesn't matter where sensor is
* Note: Upper UV wavelengths are also ionising, see UV radiometer below

### [Dry-bulb temperature](https://en.wikipedia.org/wiki/Dry-bulb_temperature)

* `Tdb`, can be measured using a normal thermometer freely exposed to the air but shielded from radiation and moisture.

### Flagrometer

* A photometer specifically tuned to light frequencies and heuristics of flames
* Can optically detect fire up to (unknown) range, quicker than particulate sensors
* Some false-positive issues

### [Forest fire weather index](https://en.wikipedia.org/wiki/Forest_fire_weather_index)

* Useful for detecting risk of forest fires

### Fulmenometer

* Detects approximate direction and range of CG/GC lightning strikes
* Unreliable for detecting IC/CC lightning
* Must not be EM shielded
* Maybe also do optical lightning flash check?

### GPS

* Likely a MTK3339 v3 or above

### Gyroscope (3-axis)

* Likely a BNO055

### [Heat Index](https://en.wikipedia.org/wiki/Heat_index)

* [Calculate](https://www.easycalculation.com/weather/Heat-index.php)

### Heliophotometer

* Determines duration and intensity of sunlight
* [bright sunshine hours](http://www.weatherstations.co.uk/imsun_sensor.htm) - test every 36 seconds for specific criteria:
    * Sunshine duration is defined by WMO as the time during which the direct solar radiation exceeds the level of 120 W/m².
* Global solar intensity
* Could be derived from Pyranometer and/or Heliospectrometer

### Heliospectrometer

* Spectrometer that points at sun
* Determines amount of optically active aerosol particles and gaseous constituents in atmosphere
* Ideally also monitor PAR - Photosynthetic Active Radiation
* Will likely incorporate Pyranometer

### Heliotrope 

* Movable platter of sensors that tracks the sun
* Needs to be x and y axis movement, eg. to track [Analemma](https://en.wikipedia.org/wiki/Analemma)
* [Azimuth (Sun) Tracker](https://en.wikipedia.org/wiki/Solar_tracker)
* Determines location of the sun and points instruments at it, like sunflowers face the sun
* Will require moving parts unless better solution can be found :/
* May require [Monochromators](https://en.wikipedia.org/wiki/Monochromator)
* Required for: Heliophotometer, Heliospectrometer, Pyrheliometer and Pyranometer

### [Hygrometer](https://en.wikipedia.org/wiki/Hygrometer)

* Also known as psychrometer, humidity
* Measures water vapour (humidity) in atmosphere
* Sensor requires access to atmosphere (ie. no hydrophobic membrane)

### [Infragrammeter](https://infragram.org/)

* Replaces red channel of normal photo with NIR
    * Why not replace green channel? That way, the greener a plant, the more growth. ;)
* Shows plant growth easily ([video](https://www.youtube.com/watch?v=ZVbC3UxlX8c))

### Magnetometer (3-axis)

* Likely a BNO055

### [Mixing Ratio](https://en.wikipedia.org/wiki/Humidity#Specific_humidity)

* ~Specific Humidity
* Calculate [saturated & actual](https://www.easycalculation.com/weather/mixing-ratio.php)

### [Nitorometer](http://makezine.com/projects/surveying-light-pollution/)

* Measure light pollution at night

### [Oktameter](https://www.wikiwand.com/en/Okta)

* Qualifies cloud cover
* During daytime, thermopiles can be used (apparently these work at night too?!)
* At night, a Seebeck TEG sandwiched between two metal plates could be used

### [Pyranometer](https://en.wikipedia.org/wiki/Pyranometer)

* Measures solar radiation
* Likely components would result in wider range of wavelengths examined (Solar Spectral Flux Radiometer)
* See also: Heliophotometer, Heliospectrometer

### [Pyrgeometer](https://en.wikipedia.org/wiki/Pyrgeometer)

* Like a Pyranometer, but ground facing
* Must ensure sunlight at sunrise and sunset doesn't interfere with it
* See also: Abledometer

### [Pyrheliometer](https://en.wikipedia.org/wiki/Pyrheliometer)

* Measures direct beam solar irradiance
* Points directly at sun
* Likely part of the Heliospectrometer

### [Rospunctometer](https://en.wikipedia.org/wiki/Dew_point)

* Determines dew point
* Can be [derived from RH and temperature](http://iridl.ldeo.columbia.edu/dochelp/QA/Basic/dewpoint.html)
    * [Alternative calculation](https://www.weather.gov/media/epz/wxcalc/wetBulbTdFromRh.pdf) (PDF)
    * [Code](https://www.easycalculation.com/weather/dewpoint-wetbulb-calculator.php)

### [Soundmeter](https://en.wikipedia.org/wiki/Noise_dosimeter)

* Measures acoustic [noise pollution](https://en.wikipedia.org/wiki/Health_effects_from_noise)
* A specialised [sound level meter](https://en.wikipedia.org/wiki/Sound_level_meter)

### Spectrophotometer

* Determines composition of target substance - there will be two of them:
    * Liquids/Solids - a sensor at top of array that can be pointed (when handheld) at target substance
        * Just re-use the heliospectrophotometer with an IR light source next to it?
    * Gas (air) - a sensor inside array that inspects air flowing through the sensor
* Need to work out how to calibrate

### [Theodolite](https://en.wikipedia.org/wiki/Theodolite)

* Measures azimuth, horizon and elevation.
* Useful when mounting sensor in fixed location, or hand-held mode
* Uses IMU sensors

### [Thermograph](https://www.wikiwand.com/en/Thermographic_camera)

* Infrared images

### Thermometer

* Measures heat
* There will be a whole bunch of these, often built in to other sensors

### UV Radiometer

* Measures UVA and UVB
* Likely need sky and ground facing sensors

### [Wet-bulb temperature](https://en.wikipedia.org/wiki/Wet-bulb_temperature)

* Can be [calculated](https://www.weather.gov/media/epz/wxcalc/wetBulbTdFromRh.pdf) (PDF)
    * [Code](https://www.easycalculation.com/weather/dewpoint-wetbulb-calculator.php)
* [Info about WBT](http://www.weather.gov/tsa/wbgt)

### [Wind Chill Index](https://en.wikipedia.org/wiki/Wind_chill)

* Useful for predicting frostbite risk


# Still pondering

Not sure if initial version will have these as they are difficult to implement and/or power...
### 24 GHz Radar

* Like an omnidirectional PIR, but with radar, rage = ~4m
* Can't "see" through glass
* Useful for animal detection (but current options can't directionally locate)

### Binocular Fisheye Cloud Photogrammetry

* Can determine height and velocity of clouds using two fisheye cameras
    * Cameras need to be >300m apart based on existing research = problem
* Compares two fisheye sky images to determine altitude
* Compares images after short delay to determine velocity

### [Disdrometer](https://en.wikipedia.org/wiki/Disdrometer)

* Measures drop size, distribution/spacing and velocity of hydrometeors (rain, hail, etc).
* See also: Pluviometer

### [Leaf Wetness](https://en.wikipedia.org/wiki/Leaf_wetness)

* Sensors found so far are quite big (most the size and shape of a leaf, or bigger)
* The whole concept of leaf wetness is borken. Instead of trying to make leaf-shaped sensors, there should be a standard (simple!) generic sensor (maybe with a few angles and textures) to measure evaporation, and then work out how that relates to different plants on a species by species basis.

### [Microwave proximity sensor](https://www.dfrobot.com/product-1403.html)

* Detects microwave-reflective objects up to 16 metres away
* Works in harsh conditions, including zero visibility

### [Nephelometer](https://en.wikipedia.org/wiki/Nephelometer)

* Determine amount of particulate suspended in the air
* Would need special (often large in size and power consumption) sensor for PM10 and PM2.5
* Could potentially use TOF camera for larger particles?
* [PM Sensor](https://www.dfrobot.com/product-1272.html)
* [Dust sensor](https://www.dfrobot.com/product-867.html)

### [Pluviometer](https://en.wikipedia.org/wiki/Rain_gauge)

* Also known as: Ombrometer, Udometer, Rain guage
* Measures precipitation intensity by weight
* Could use something akin to Pythagoras cup (which is is actually a [Tantalus cup](http://makezine.com/projects/build-tantalus-cup-hidden-siphon-prank-friends/)), or determine based on readings from disdrometer?

### [Scintillometer](https://en.wikipedia.org/wiki/Scintillometer)

* Measures changes in refractive index of the atmosphere (Cn2)
* With additional sensors can calculate sensible heat flux and latent heat flux (evapotranspiration)
* Could potentially use TOF camera to remove need for remote receiver?

### [SDR](https://www.rs-online.com/designspark/10-things-you-can-do-with-software-defined-radio) (Software Defined Radio)

* Probably do this as later upgrade or addon?
    * will need FPGA
    * will chew power and generate lots of heat
    * will need lots of active telemetry
* General radio spectrum scanning
* Aircraft tracker: Mode-S / ADS-B / MLAT signal reader
* Ship tracker: AIS
* Are there simpler ways to do aircraft and ship tracking?

> Note: Ground-based sensors listed below could potentially be merged in to one device to minimise power, processing and telemetry complexity

### [Seismometer](https://en.wikipedia.org/wiki/Seismometer)

* Measures earth movements (eg. earthquakes)
* Ideally requires a [Geophone](https://www.sparkfun.com/products/11744)
* Probably want this as separate add-on module?
    * Use accelerometer as rudimentary seismometer if not present?

### Soil Atmometer

* Add-on remote sensor
* A tube with humidity/pressure/temp sensors to determine actual evaporation from soil

### Soil moisture sensor

* Add-on remote sensor
* Measures soil moisture

### Soil pH meter

* Add-on remote sensor
* Measure soil pH

> Note: Following liquid sensors could be combined in to single unit?

### [Liquid turbidity sensor](https://www.dfrobot.com/product-1394.html)

* Measures particulate in liquids

### Liquid pH sensor

* Add-on remote sensor
* Measure liquid pH

### [Liquid flow sensor](https://www.dfrobot.com/product-1531.html)

* Measures rate of flow of liquid

### Liquid level sensor

* Including [non-contact](https://www.dfrobot.com/product-1493.html)