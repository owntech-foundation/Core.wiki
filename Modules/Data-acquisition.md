**OwnTech Data Acquisition** Zephyr Module is in charge of acquiring data from OwnTech Power Converter sensors.

[[_TOC_]]

# Overview

**NOTE: Temperature sensor implementation is still under development, do not use this channel for now.**

The Data acquisition module configures the DMAs to store the ADCs acquisitions of the power converters sensors, and dispatches them in per-channel buffers that can be read by the user. The module also provides functions to convert the raw values acquired by the sensors into values in the adequate unit.

To use the Data Acquisition module, include `DataAcquisition.h` in your source file. From there, a `dataAcquisition` object can be used to interact with the module.

Before starting this module, you first have to [configure the ADCs](#Configuration). After configuration has been done, you can start the module by calling `dataAcquisition.start()`.

## Available functions list
_Plase refer to the [API section](#API) below for details on how to use these functions._

Start function:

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

# Configuration

## Default configuration

By default the ADC configuration is:

* ADC 1 and ADC 2 are not in dual-mode.
* Trigger sources are
  * HRTIM1 for ADC 1
  * HRTIM1 for ADC 2
  * Software for ADC 3

All these default configurations can be changed using the configuration functions of the [Hardware Configuration module](Modules/Hardware configuration) or the ADC module.

ADC channels have to be manually configured, but the quick configuration function `hwConfig.configureAdcDefaultAllMeasurements()` can be used to select all channels for acquisition. The quick configuration sets the following channels:
* ADC 1 will acquire tensions (`v1_low`, `v2_low` and `v_high`)
* ADC 2 will acquire currents (`i1_low`, `i2_low` and `i_high`)

Refer to the [Hardware Configuration module](Modules/Hardware configuration) documentation for more details about ADC configuration.

_NOTE: The ADCs configuration can also be done directly using the [ADC Driver module](Modules/ADC driver) if you require more advanced tweaking._

# API

## Starting the module

When [ADC configurations](#Configuration) has been performed, you can call `dataAcquisition.start()` to start the module.

It is advised to only call the start function once all other modules initializations have been proceed to (e.g. at the end of the `main()`), as it will immediately start the ADCs and begin collect data.

_Note: After module is started, it is not possible to change the ADC configuration any more._

## Obtaining values

### Raw values
TODO

### Quick access: obtain converted last acquired value
TODO

## Data conversion

### Conversion functions
TODO

### Conversion settings edition

# Module enabling and dependencies

This module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_DATA_ACQUISITION=n` in `prj.conf` to prevent the module from loading.

When enabled, this module requires the following module to also be enabled:
* OWNTECH_ADC_DRIVER