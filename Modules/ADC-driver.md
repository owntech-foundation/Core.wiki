**OwnTech ADC driver** Zephyr Module is in charge of STM32 G4 ADC peripheral.

# Driver capabilities

TODO


# Technical information

This driver does not follow a [Zephyr-style](https://docs.zephyrproject.org/latest/reference/drivers/index.html) implementation for now.

A more generic implementation will be adopted in the future.

# Enabling or disabling the module

This module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_ADC_DRIVER=n` in `prj.conf` to prevent the module from loading.