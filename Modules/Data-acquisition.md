**OwnTech Data acquisition** Zephyr Module is in charge of acquiring data from OwnTech Power Converter ADCs.

The module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_DATA_ACQUISITION=n` in `prj.conf` to prevent the module from loading.

[[_TOC_]]

# Overview
The Data acquisition module initializes the ADCs and DMAs to perform periodic acquisitions of the power converters voltages and currents, and dispatches them in per-channel FIFOs.

To use the Data acquisition module, just include `"data_acquisition.h"` in your source file.

Main functions provided by this module are:
- `void data_acquisition_init()`
- `uint32_t data_dispatch_get_values_available_in_adc1_channel(uint8_t)`
- `uint32_t data_dispatch_get_values_available_in_adc2_channel(uint8_t)`
- `uint16_t data_dispatch_get_next_value_from_adc1_channel(uint8_t)`
- `uint16_t data_dispatch_get_next_value_from_adc2_channel(uint8_t)`

Some additional functions are also available:
- `char* data_dispatch_get_adc1_channel_name(uint8_t)`
- `char* data_dispatch_get_adc2_channel_name(uint8_t)`
- `uint32_t data_dispatch_how_many_adc1_reading_been_lost()`
- `uint32_t data_dispatch_how_many_adc2_reading_been_lost()`

All parameters for these functions are the channel numbers. Refer to section [**Available channels**](#available-channels) below for channels descriptions.

After calling the `data_acquisition_init()` function, you can check if data is available for a specific channel by calling `data_dispatch_get_values_available_in_adc1_channel()` or `data_dispatch_get_values_available_in_adc2_channel()`. If (and only if) the value returned by one of this function is greater than 0, you can call respectively `data_dispatch_get_next_value_from_adc1_channel()` or `data_dispatch_get_next_value_from_adc2_channel()` to pop the data out of the FIFO.

# Available channels

Allowed values for the functions parameters are the channel numbers.

There are currently 3 channels for each ADCs, which are:


| Measurement | Pin | ADC | Channel |
| ------      | --- | --- |  ------ |
| i1_low      | PA1 |  1  |    2    |
| i2_low      | PC1 |  1  |    7    |
| i_high      | PC2 |  1  |    8    |
| V1_low      | PA0 |  2  |    1    |
| V2_low      | PC0 |  2  |    6    |
| V_high      | PC3 |  2  |    9    |


![µC_scheme](uploads/e171db02a62e1fcfa4381144abd8bfd5/µC_scheme.png)
*Representation of the µController external pins*

# Additional functions

For convenience, functions `data_dispatch_get_adc1_channel_name()` and `data_dispatch_get_adc2_channel_name()` give you the name of the channel for a specific FIFO.

Functions `data_dispatch_how_many_adc1_reading_been_lost()` and `data_dispatch_how_many_adc2_reading_been_lost()` can be used to identify specific cases were the FIFOs weren't large enough and led to data being overwritten in the FIFOs. After returning the count of lost data, the error counters are reset. Note that:
- There is no parameter to these functions, only giving the number of lost data for an ADC regardless of the channel,
- If data is overwritten, the oldest data is always overwritten first,
- By design, there is always some amount of data that is lost at the beginning due to ADCs starting early in the initialization phase,
- You should not require these functions except if you tweak the modules (either buffers sizes or acquisition period).