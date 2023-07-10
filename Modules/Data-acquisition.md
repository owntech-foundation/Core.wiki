**OwnTech Data Acquisition** Zephyr Module is in charge of acquiring data from OwnTech Power Converter sensors.

[[_TOC_]]

# Overview

The Data acquisition module configures the DMAs to store the ADCs acquisitions of the power converters sensors, and dispatches them in per-channel buffers that can be read by the user. The module also provides functions to convert the raw values acquired by the sensors into values in the adequate unit.

To use the Data Acquisition module, include `DataAcquisition.h` in your source file. From there, a `dataAcquisition` object can be used to interact with the module.

If the Twist Shield is enabled in `CMakeLists.txt` (using `set(SHIELD twist)`), this module will provide additional functions to acquire Twist channels by name.

If you want specific ADC behavior (trigger sources, discontinuous mode, etc.), you may want to configure the ADCs using the [Hardware Configuration module](Modules/Hardware configuration#adc) first. Note that if you use the Twist channel, you can use `dataAcquisition.enableTwistDefaultChannels()` to automatically perform a standard configuration.

Then, you can enable channels that you want to acquire. Note that if you used `dataAcquisition.enableTwistDefaultChannels()`, all current/tension channels have already been enabled as part of the default configuration.

After channels have been enabled, there are two ways of starting the module, depending on your use of other OwnTech APIs. If your code uses an [uninterruptible task](Modules/Scheduling), nothing more is required, Data Acquisition will be started automatically when task is started. However, if you do not have an uninterruptible task in your code, you need to manually start the module by calling `dataAcquisition.start()`.

## Available functions list
_Please refer to the [API section](#api) below for details on how to use these functions._

Start function:

- `int8_t dataAcquisition.start()`
- `bool dataAcquisition.started()`

Functions to obtain raw acquired data:

* `uint16_t* dataAcquisition.getV1LowRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getV2LowRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getVHighRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getI1LowRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getI2LowRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getIHighRawValues(uint32_t& number_of_values_acquired)`
* `uint16_t* dataAcquisition.getTempSensorRawValues(uint32_t& number_of_values_acquired)`

Functions to obtain only the latest value, already converted:

* `float32_t getV1Low(uint8_t* dataValid = nullptr);`
* `float32_t getV2Low(uint8_t* dataValid = nullptr);`
* `float32_t getVHigh(uint8_t* dataValid = nullptr);`
* `float32_t getI1Low(uint8_t* dataValid = nullptr);`
* `float32_t getI2Low(uint8_t* dataValid = nullptr);`
* `float32_t getIHigh(uint8_t* dataValid = nullptr);`
* `float32_t getTemperature(uint8_t* dataValid = nullptr);`
* `float32_t getExtra(uint8_t* dataValid = nullptr);`
* `float32_t getAnalogComm(uint8_t* dataValid = nullptr);`

Functions to peek the latest value, already converted:

* `float32_t peekV1Low()`
* `float32_t peekV2Low()`
* `float32_t peekVHigh()`
* `float32_t peekI1Low()`
* `float32_t peekI2Low()`
* `float32_t peekIHigh()`
* `float32_t peekTemperature()`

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

After [ADC configurations](#configuration) has been performed, there are two ways of starting the module, depending on your use of other OwnTech APIs.

If your code uses an [uninterruptible task](Modules/Scheduling), nothing more is required, Data Acquisition will be launched automatically when task is started. However, if you do not have an uninterruptible task in your code, you need to manually start the module by calling `dataAcquisition.start()`.

It is advised to only call the start function once all other modules initializations have been proceed to (e.g. at the end of the `main()`), as it will immediately start the ADCs and begin collect data.

_Note: After module is started, it is not possible to change the ADC configuration any more._

## Obtaining values
There are two main ways of accessing the measures: the raw access that allows you to obtain all values and manage them manually, and the quick access that is easier to use but doesn't give you access to all values.

**WARNING: both ways of accessing the values are incompatible as quick access functions will clear the internal buffers. For each channel, choose one way of accessing the data and stick to it. Different channels are independent and can be managed differently.**

A third way of accessing the values by peeking them exists, but should be reserved to specific uses.

### Raw values
To acquire raw values, use the `uint16_t* dataAcquisition.get***RawValues(uint32_t& number_of_values_acquired)` functions.

These functions take a `uint32_t` parameter and return a pointer to a `uint16_t` buffer. The parameter value will be updated to indicate the number of values that are available in the buffer. If the value is 0, do not try to access the buffer as it may be `nullptr`.

The returned buffer can be used as an array with valid indexes ranging from `0` to `number_of_values_acquired-1`. The buffer contains all values acquired since the previous call of the same function. Values are stored in the buffer in the order they were acquired, the oldest ones at the beginning of the buffer and the latest ones at the end. Values stored in the buffer are raw, meaning they have to be converted using [conversion functions](#conversion-functions).

**WARNING: When calling `dataAcquisition.getXXXRawValues()`, any buffer previously returned by the same function is invalidated, and accessing it will return random values. However, buffers returned by another `dataAcquisition.getYYYRawValues()` function are not affected. If you require to keep trace of the values through multiple calls of the same function, you have to copy these values to another location.**

### Quick access: obtain converted last acquired value
To directly acquire the latest value of a channel, already converted to the relevant unit (Volts, Amperes or Celsius degrees), you can use the `float32_t get***()` functions. However, this interface will only give you access to the latest value of a channel, discarding all other values that may have been acquired between two calls of the function.

Theses functions are guaranteed to return a value except for the init stage where value `NO_VALUE` is returned if no acquisition has been performed yet since the start of the ADCs or if data acquisition has not been started yet.

An an optional parameter, a pointer to a `int8_t` variable can be provided. This variable will then be updated with one of the following values:
- `DATA_IS_OK`: indicates that the returned data is a newly acquired value,
- `DATA_IS_OLD`: indicates that the returned data is correct, but is not new. No new value has been acquired in this channel since the previous call of the function.
- `DATA_IS_MISSING`: indicates that the returned data is `NO_VALUE`. No value has been acquired in this channel since the Data Acquisition module has been started.

### Peeking access
Peeking functions globally work like the quick access function, but they do not empty the buffers. The peeking functions allow to access the latest data of a channel without modification to the buffers, and thus can be used in combination with a get***() function in another part of the program.

_It is not recommended to obtain data from a channel using its peek function alone, as its buffer will never clear, which can cause side effects._

## Data conversion

### Conversion functions
To convert a raw value into the relevant unit (Volts, Amperes or Celsius degrees), use the `float32_t convert***(uint16_t raw_value)` functions with the raw value as a parameter.

### Conversion settings edition
If you require to tweak the conversion functions, use the `set***Parameters(float32_t gain, float32_t offset)` functions to update the conversion parameters. The conversion function applied to the raw value is: `converted_value = raw_value × gain + offset`.

If you use the OwnTech Power Converter board, you normally do not have to change the parameters, as they have already been adjusted for the hardware sensors used on the board.

# Module enable and dependencies

This module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_DATA_ACQUISITION=n` in `prj.conf` to prevent the module from loading.

When enabled, this module requires the following modules to also be enabled:
* [OWNTECH_ADC_DRIVER](Modules/ADC driver)
* [OWNTECH_HRTIM_DRIVER](Modules/HRTIM driver)
* [OWNTECH_SCHEDULING](Modules/Scheduling)