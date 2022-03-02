**OwnTech Data Acquisition** Zephyr Module is in charge of acquiring data from OwnTech Power Converter sensors.

[[_TOC_]]

# Overview

**NOTE: Temperature sensor implementation is still under development, do not use this channel for now.**

The Data acquisition module initializes the ADCs and DMAs to perform periodic acquisitions of the power converters sensors, and dispatches them in per-channel buffers that can be read by the user. The module also provides function to convert the raw values acquired by the sensors into values in the adequate unit.

To use the Data Acquisition module, just include `DataAcquisition.h` in your source file. From there, a `dataAcquisition` object can be used to interact with the module.

Configuration functions provided by this module:

- `int8_t dataAcquisition.setAdc12DualMode(uint8_t dual_mode)`
- `int8_t dataAcquisition.configureAdcChannels(uint8_t adc_number, const char* channel_list[], uint8_t channel_count)`
- `int8_t dataAcquisition.configureAdcTriggerSource(uint8_t adc_number, uint32_t trigger_source)`
- <span dir="">`int8_t configureAdcDefaultAllMeasurements()`</span>
- `int8_t dataAcquisition.start()`

Functions to obtain raw acquired data:

* `uint16_t* dataAcquisition.getV1LowRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getV2LowRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getVHighRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getI1LowRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getI2LowRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getIHighRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getTempSensorRawValues(uint32_t& number_of_values_acquired)`

TODO: Conversion functions; quick access functions.

An additional function is also available:

- `const char* dataAcquisition.getChannelName(uint8_t adc_number, uint8_t channel_rank)`

To use this module, you first have to specify the configuration you want for the ADCs using the configuration functions. After configuration has been done, you can start the module by calling `dataAcquisition.start()`.

To get acquired data, call one of the `dataAcquisition.get***RawValues()`.

# Default configuration

By default the configuration is:

* ADC 1 and ADC 2 are not in dual-mode.
* Trigger sources are
  * HRTIM1 for ADC 1
  * HRTIM1 for ADC 2
  * Software for ADC 3

All these configurations can be changed using the adequate configuration functions. Channels have to be manually configured, although the quick configuration function `configureAdcDefaultAllMeasurements()` can be used to select all channels for acquisition. See details below.

# API

## Configuration

### Error codes

Error codes can be returned by the configuration functions. Errors are defined in [this file](https://gitlab.laas.fr/owntech/power-api/core/-/blob/main/zephyr/modules/owntech_data_acquisition/zephyr/public_api/data_acquisition_error_codes.h). When developing an application, always check the functions return value for error codes. Configurations functions return `NOERROR` (`0`) if they went well, otherwise they will return one of these values:

* `ECHANNOTFOUND` (`-1`) **Channel not found**: you tried to enable a channel that does not exist for this ADC.
* `EALREADYSTARTED` (`-2`) **Already started**: you tried to call a configuration function after the module has been started.
* <span dir="">`ECHANUNCONF`</span> (`-3`) **Channel unconfigured:** you called the start function without configuring any channel first.

### Configuring the module

#### Quick configuration

For quick configuration, just call `configureAdcDefaultAllMeasurements()` on the `dataAcquisition` object.This will configure the following channels:

* ADC 1 will acquire tensions  (`v1_low`, `v2_low` and `v_high`)
* ADC 2 will acquire currents (`i1_low`, `i2_low` and `i_high`)

#### Custom configuration

**TODO**

Available functions:

* `int8_t dataAcquisition.setAdc12DualMode(uint8_t dual_mode)`
* `int8_t dataAcquisition.configureAdcChannels(uint8_t adc_number, const char* channel_list[], uint8_t channel_count)`
* `int8_t dataAcquisition.configureAdcTriggerSource(uint8_t adc_number, uint32_t trigger_source)`

Please refer to `dataAcquisition.h` while this section is being built.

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