**OwnTech Data Acquisition** Zephyr Module is in charge of acquiring data from Spin board ADCs and sensors located on shields.

[[_TOC_]]

# Overview

The Data acquisition module configures the DMAs to store the ADCs acquisitions for the Spin board, and dispatches them in per-channel buffers that can be read by the user. The module also provides functions to convert the raw values acquired by the sensors into values in the adequate unit. If using a shield such as Twist, channels are automatically made available for configuration and conversions functions are automatically calibrated using the device tree.

To use the Data Acquisition module, include `DataAcquisition.h` in your source file. From there, a `dataAcquisition` object can be used to interact with the module.

To enable the Twist Shield channels, use `set(SHIELD twist)` `CMakeLists.txt`. From there, this module will provide additional functions to acquire and convert Twist channels by name.

If you want specific ADC behavior (trigger sources, discontinuous mode, etc.), you may want to configure the ADCs using the [Hardware Configuration module](Modules/Hardware configuration#adc) first. Note that if you use the Twist channel, you can use `dataAcquisition.enableTwistDefaultChannels()` to automatically perform a standard configuration.

Then, you can enable channels that you want to acquire. Note that if you used `dataAcquisition.enableTwistDefaultChannels()`, all current/tension channels have already been enabled as part of the default configuration.

After channels have been enabled, there are two ways of starting the module, depending on your use of other OwnTech APIs. If your code uses an [uninterruptible task](Modules/Scheduling), nothing more is required, Data Acquisition will be started automatically when task is started. However, if you do not have an uninterruptible task in your code, you need to manually start the module by calling `dataAcquisition.start()`.

## Available functions list
_Please refer to the [API section](#api) below for details on how to use these functions._

Start function:

* `int8_t dataAcquisition.start()`
* `bool dataAcquisition.started()`

Enable acquisitions:
* `int8_t enableAcquisition(uint8_t adc_num, uint8_t pin_num)`
* `int8_t enableShieldChannel(uint8_t adc_num, channel_t channel_name)` (only available if Twist shield is enabled)

Functions to obtain raw acquired data:

* `uint16_t* getRawValues(uint8_t adc_num, uint8_t pin_num, uint32_t& number_of_values_acquired)`
* `uint16_t* getRawValues(channel_t channel, uint32_t& number_of_values_acquired)` (only available if Twist shield is enabled)

Functions to obtain only the latest value, already converted:

* `float32_t getLatest(uint8_t adc_num, uint8_t pin_num, uint8_t* dataValid)`
* `float32_t getLatest(channel_t channel, uint8_t* dataValid)` (only available if Twist shield is enabled)

Functions to peek the latest value, already converted:

* `float32_t peek(uint8_t adc_num, uint8_t pin_num)`
* `float32_t peek(channel_t channel)` (only available if Twist shield is enabled)

Functions to convert a raw value:

* `float32_t convert(uint8_t adc_num, uint8_t pin_num, uint16_t raw_value)`
* `float32_t convert(channel_t channel, uint16_t raw_value)` (only available if Twist shield is enabled)

Functions to tweak the conversion parameters:

* `void setParameters(uint8_t adc_num, uint8_t pin_num, float32_t gain, float32_t offset)`
* `void setParameters(channel_t channel, float32_t gain, float32_t offset)` (only available if Twist shield is enabled)

Function to trigger measures from an ADC with no automatic trigger:
* `void triggerAcquisition(uint8_t adc_num)`

Function to automatically configure all channels for the Twist shield:
* `void enableTwistDefaultChannels()` (only available if Twist shield is enabled)

# Configuration

## Default configuration for the Twist shield

After using the `enableTwistDefaultChannels()` function, the ADC configuration is:
* ADC 1 and ADC 2 are not in dual-mode.
* ADC 1 and ADC 2 are in discontinuous mode
* Trigger sources are
  * HRTIM1 for ADC 1
  * HRTIM1 for ADC 2
  * Software for ADC 3
* ADC 1 will acquire `I1_LOW`, `V1_LOW` and `V_HIGH`
* ADC 2 will acquire `I2_LOW`, `V2_LOW` and `I_HIGH`

All these default configurations can still be changed using the configuration functions of the [Hardware Configuration module](Modules/Hardware configuration) or the ADC module, but this has to be done *before* DataAcquisition is started.

### Available channels for Twist

The available channels names that can be passed as a parameter when using the Twist shield are:
* `V1_LOW`
* `V2_LOW`
* `V_HIGH`
* `I1_LOW`
* `I2_LOW`
* `I_HIGH`
* `TEMP_SENSOR`
* `EXTRA_MEAS`
* `ANALOG_COMM`

The table below shows how long the process of data dispatch is, depending on the number of channels enabled and the number of ADC declared. In the results, if 2 ADCs are declared, none of them are empty.
| Channels \ ADC | 2 | 1 |
| ------ | ------ | ------ |
| 6 | ~12.8 µs | ~7.9 µs |
| 5 | ~12.8 µs | ~7.7 µs |
| 4 | ~12.8 µs | ~7.9 µs |
| 3 | ~12.8 µs | ~7.7 µs |
| 2 | ~12.8 µs | ~7.9 µs |
| 1 | X | ~1.2 µs |


## Manual configuration

Refer to the [Hardware Configuration module](Modules/Hardware configuration) documentation for more details about ADC configuration.

_NOTE: The ADCs configuration can also be done directly using the [ADC Driver module](Modules/ADC driver) if you require more advanced tweaking._

# API

## Starting the module

After [ADC configurations](#configuration) has been performed, there are two ways of starting the module, depending on your use of other OwnTech APIs.

If your code uses an [uninterruptible task](Modules/Scheduling), nothing more is required, Data Acquisition will be launched automatically when task is started. However, if you do not have an uninterruptible task in your code, you need to manually start the module by calling `dataAcquisition.start()`.

In that case, it is advised to only call the start function once all other modules initializations have been proceed to (e.g. at the end of the `main()`), as it will immediately start the ADCs and begin collect data.

_Note: After module is started, it is not possible to change the ADC configuration any more._

## Obtaining values
There are two main ways of accessing the measures: the raw access that allows you to obtain all values and manage them manually, and the quick access that is easier to use but doesn't give you access to all values.

**WARNING: both ways of accessing the values are incompatible as quick access functions will clear the internal buffers. For each channel, choose one way of accessing the data and stick to it. Different channels are independent and can be managed differently.**

A third way of accessing the values by peeking them exists, but should be reserved to specific uses.

### Raw values
To acquire raw values, use the `uint16_t* dataAcquisition.getRawValues()` functions.

Without a shield, the only available version of this function requires to pass the ADC number and PIN number to identify the channel. With an enabled shield, these parameters can be replaced by the channel name.

These functions take a `uint32_t number_of_values_acquired` parameter. This parameter value will be updated to indicate the number of values that are available in the buffer. If the value is 0, do not try to access the returned buffer as it may be `nullptr`.

The returned buffer can be used as an array with valid indexes ranging from `0` to `number_of_values_acquired-1`. The buffer contains all values acquired since the previous call of the same function. Values are stored in the buffer in the order they were acquired, the oldest ones at the beginning of the buffer and the latest ones at the end. Values stored in the buffer are raw, meaning they have to be converted using [conversion functions](#conversion-functions).

**WARNING: When calling `dataAcquisition.getRawValues()`, any buffer previously returned by the same function for the same channel is invalidated, and accessing it will return random values. However, buffers returned by the same function for other channels are not affected. If you require to keep trace of the values through multiple calls of the same function, you have to copy these values to another location.**

### Quick access: obtain converted last acquired value
To directly acquire the latest value of a channel, already converted to the relevant unit (Volts, Amperes or Celsius degrees), you can use the `float32_t getLatest()` functions. However, this interface will only give you access to the latest value of a channel, discarding all other values that may have been acquired between two calls of the function.

Without a shield, the only available version of this function requires to pass the ADC number and PIN number to identify the channel. With an enabled shield, these parameters can be replaced by the channel name.

An an optional parameter, a pointer to a `uint8_t` variable can be provided. This variable will then be updated with one of the following values:
- `DATA_IS_OK`: indicates that the returned data is a newly acquired value,
- `DATA_IS_OLD`: indicates that the returned data is correct, but is not new. No new value has been acquired in this channel since the previous call of the function.
- `DATA_IS_MISSING`: indicates that the returned data is `NO_VALUE`. No value has been acquired in this channel since the Data Acquisition module has been started.

Theses functions are guaranteed to return a value except for the init stage where value `NO_VALUE` is returned if no acquisition has been performed yet since the start of the ADCs or if data acquisition has not been started yet.

### Peeking access
Peeking functions globally work like the quick access function, but they do not empty the buffers. The peeking functions allow to access the latest data of a channel without modification to the buffers, and thus can be used in combination with a getLatest() function in another part of the program.

_It is not recommended to obtain data from a channel using its peek function alone, as its buffer will never be cleared, which can cause side effects._

## Data conversion

### Conversion functions
To convert a raw value into the relevant unit (Volts, Amperes or Celsius degrees), use the `float32_t convert()` functions with the raw value as a parameter.

### Conversion settings edition
If you require to tweak the conversion functions, use the `setParameters()` functions to update the conversion parameters. The conversion function applied to the raw value is: `converted_value = raw_value × gain + offset`.

If you use the Twist shield, you normally do not have to change the parameters, as they have already been adjusted for the hardware sensors used on the board.

# Module enable and dependencies

This module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_DATA_ACQUISITION=n` in `prj.conf` to prevent the module from loading.

When enabled, this module requires the following modules to also be enabled:
* [OWNTECH_ADC_DRIVER](Modules/ADC driver)
* [OWNTECH_HRTIM_DRIVER](Modules/HRTIM driver)
* [OWNTECH_SCHEDULING](Modules/Scheduling)