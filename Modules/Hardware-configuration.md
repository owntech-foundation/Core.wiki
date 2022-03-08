**OwnTech Hardware Configuration** Zephyr Module is in charge of configuring the drivers for use with the OwnTech power converter board.

# Overview

This module provides an easy-to-use, usage-based API to use peripherals by automatically configuring lower level drivers. It provides an interface for the following peripherals:

* DAC
* NGND
* LED
* Incremental encoder
* HRTIM
* Extra UART

Moreover, the library automatically sets up static configuration required by the OwnTech board. The following configuration is applied:
* VREFBUF is set to 2.048V
* DAC 2 is set to output a 1.024V on PA6

# API

TODO

# Module enable and dependencies

This module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_HARDWARE_CONFIGURATION=n` in `prj.conf` to prevent the module from loading.

When enabled, this module requires the following modules to be enabled:

* OWNTECH_DAC_DRIVER
* OWNTECH_NGND_DRIVER
* OWNTECH_TIMER_DRIVER
* OWNTECH_HRTIM_DRIVER