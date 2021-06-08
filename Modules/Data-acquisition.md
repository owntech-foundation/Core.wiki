**OwnTech Data acquisition** Zephyr Module is in charge of acquiring data from ADC OwnTech Power Converter ADCs.

To use the Data acquisition module, just include `"data_acquisition.h"` in your source file.

Function provided by this module:
- `data_acquisition_init()`
- `data_dispatch_init()`
- `data_dispatch_do_dispatch()`
- `data_dispatch_get_values_available_in_adc1_channel(uint8_t)`
- `data_dispatch_get_values_available_in_adc2_channel(uint8_t)`
- `data_dispatch_get_next_value_from_adc1_channel(uint8_t)`
- `data_dispatch_get_next_value_from_adc2_channel(uint8_t)`

A sample of how to configure the Data acquisition module can be found in the [OPALIB Quick start](https://gitlab.laas.fr/owntech/power-api/opalib-quick-start/-/blob/main/src/opalib_quick_start.c).