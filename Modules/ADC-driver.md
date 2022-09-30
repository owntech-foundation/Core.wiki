**OwnTech ADC driver** Zephyr Module is in charge of STM32 G4 ADC peripheral.

# Driver capabilities

This driver is able to configure ADC 1, 2 and 3 to acquire measures on the Twist boards (current, tension and temperature).

# Available channels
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

# Technical information

This driver does not follow a [Zephyr-style](https://docs.zephyrproject.org/latest/reference/drivers/index.html) implementation for now.

A more generic implementation will be adopted in the future.

# Enabling or disabling the module

This module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_ADC_DRIVER=n` in `prj.conf` to prevent the module from loading.