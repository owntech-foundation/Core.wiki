**OwnTech Data Acquisition** Zephyr Module is in charge of acquiring data from OwnTech Power Converter sensors.

[[_TOC_]]

# Overview

**NOTE: Temperature sensor implementation is still under development, do not use this channel for now.**

The Data acquisition module initializes the ADCs and DMAs to perform periodic acquisitions of the power converters sensors, and dispatches them in per-channel buffers that can be read by the user. The module also provides function to convert the raw values acquired by the sensors into values in the adequate unit.

To use the Data Acquisition module, just include `DataAcquisition.h` in your source file. From there, a `dataAcquisition` object can be used to interact with the module.

Configuration function provided by this module:

- `int8_t dataAcquisition.start()`

Functions to obtain raw acquired data:

* `uint16_t* dataAcquisition.getV1LowRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getV2LowRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getVHighRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getI1LowRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getI2LowRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getIHighRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getTempSensorRawValues(uint32_t& number_of_values_acquired)`

Functions to obtain only the latest value, already converted:
* `float32_t getV1Low()`
* `float32_t getV2Low()`
* `float32_t getVHigh()`
* `float32_t getI1Low()`
* `float32_t getI2Low()`
* `float32_t getIHigh()`
* `float32_t getTemperature()`

Functions to convert a raw value:
* `float32_t convertV1Low(uint16_t raw_value)`
* `float32_t convertV2Low(uint16_t raw_value)`
* `float32_t convertI1Low(uint16_t raw_value)`
* `float32_t convertVHigh(uint16_t raw_value)`
* `float32_t convertI2Low(uint16_t raw_value)`
* `float32_t convertIHigh(uint16_t raw_value)`
* `float32_t convertTemperature(uint16_t raw_value)`

Functions to tweak the conversion parameters:
* `setV1LowParameters(float32_t gain, float32_t offset)`
* `setI1LowParameters(float32_t gain, float32_t offset)`
* `setV2LowParameters(float32_t gain, float32_t offset)`
* `setI2LowParameters(float32_t gain, float32_t offset)`
* `setVHighParameters(float32_t gain, float32_t offset)`
* `setIHighParameters(float32_t gain, float32_t offset)`
* `setTemperatureParameters(float32_t gain, float32_t offset)`


To use this module, you first have to specify the configuration you want for the ADCs using the Hardware Configuration module. The configuration can also be done directly using the ADC Driver module if you require more advanced tweaking. After configuration has been done, you can start the module by calling `dataAcquisition.start()`.

To get acquired data, call one of the `dataAcquisition.get***RawValues()`.

# Default configuration

By default the configuration is:

* ADC 1 and ADC 2 are not in dual-mode.
* Trigger sources are
  * HRTIM1 for ADC 1
  * HRTIM1 for ADC 2
  * Software for ADC 3

All these configurations can be changed using the adequate configuration functions. Channels have to be manually configured, although the quick configuration function `hwConfig.configureAdcDefaultAllMeasurements()` can be used to select all channels for acquisition. See details below.

# API

## Configuration

### Error codes

Error codes can be returned by the configuration functions. Errors are defined in [this file](https://gitlab.laas.fr/owntech/power-api/core/-/blob/main/zephyr/modules/owntech_data_acquisition/zephyr/public_api/data_acquisition_error_codes.h). When developing an application, always check the functions return value for error codes. Configurations functions return `NOERROR` (`0`) if they went well, otherwise they will return one of these values:

* `ECHANNOTFOUND` (`-1`) **Channel not found**: you tried to enable a channel that does not exist for this ADC.

### Configuring the module

#### Quick configuration

For quick configuration, just call `configureAdcDefaultAllMeasurements()` on the `hwConfig` object. This will configure the following channels:

* ADC 1 will acquire tensions  (`v1_low`, `v2_low` and `v_high`)
* ADC 2 will acquire currents (`i1_low`, `i2_low` and `i_high`)

## Starting the module

When all ADC configuration has been done, you can call `dataAcquisition.start()` to start the module.

It is advised to only call the start function once all other modules initializations have been proceed to (e.g. at the end of the `main()`), as it will immediately start the ADCs and begin collect data.

## Obtaining values

TODO

### Raw values

TODO

### Conversion functions

TODO

### Quick access: obtain converted last acquired value

TODO

## Additional functions

For convenience, function `dataAcquisition.getChannelName()` gives you the name of an enabled channel. It can only be called after the configuration for an ADC has been provided using the `dataAcquisition.configureAdcChannels()` function.

# Available channels

Allowed values for the functions parameters are the channel numbers.

There are currently 6 channels that can be acquired by either ADC 1 or ADC 2, and 1 channel that is acquired by ADC 3.
| Channel name | Pin | ADC | Channel |
|--------------|-----|-----|---------|
| I1_LOW | PA1 | 1/2 | 2 |
| I2_LOW | PC1 | 1/2 | 7 |
| I_HIGH | PC2 | 1/2 | 8 |
| V1_LOW | PA0 | 1/2 | 1 |
| V2_LOW | PC0 | 1/2 | 6 |
| V_HIGH | PC3 | 1/2 | 9 |
| TEMP_SENSOR | PB1 | 3 | 1 |

![µC_scheme](uploads/e171db02a62e1fcfa4381144abd8bfd5/%C2%B5C_scheme.png) _Representation of the µController external pins_

# Enabling or disabling the module

This module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_DATA_ACQUISITION=n` in `prj.conf` to prevent the module from loading.