**OwnTech DAC driver** Zephyr Module is in charge of STM32 G4 DAC peripheral.

The module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_DAC_DRIVER=n` in `prj.conf` to prevent the module from loading.

[[_TOC_]]

# Driver capabilities

The DAC driver module allows you to control DACs on the STM32 G4 board. Currently, only DAC 1, DAC 2 and DAC 3 are supported.

The following functions are provided by the DAC driver module:
```c
void dac_set_const_value(const struct device* dev, uint8_t channel, uint32_t value)
void dac_set_function(const struct device* dev, uint8_t channel, const dac_function_config_t* function_config)
void dac_function_update_reset(const struct device* dev, uint8_t channel, uint32_t reset_data)
void dac_function_update_step(const struct device* dev, uint8_t channel, uint32_t step_data)
void dac_pin_configure(const struct device* dev, uint8_t channel, const dac_pin_config_t* pin_config)
void dac_start(const struct device* dev, uint8_t channel)
void dac_stop(const struct device* dev, uint8_t channel)
```

# How to use

## Getting access to the driver
To use the DAC driver module, you have to include `"dac.h"` in your source file:
```c
#include "dac.h"
```
Zephyr uses pointers to structures to interact with drivers. The pointer can be obtained using the following functions:
```c
const struct device* dac1 = device_get_binding(DAC1_LABEL);
const struct device* dac2 = device_get_binding(DAC2_LABEL);
const struct device* dac3 = device_get_binding(DAC3_LABEL);
```

Using one of these pointers, the user is able to interact with the driver functions of the specific peripheral. The pointer must be provided as first argument of all driver-related functions.

