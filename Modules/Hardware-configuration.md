**OwnTech Hardware Configuration** Zephyr Module is in charge of configuring the drivers for use with the OwnTech power converter board.

# Overview

This module provides an easy-to-use, usage-based API to use peripherals by automatically configuring lower level drivers. It provides an interface for the following peripherals:

* DAC
* NGND
* LED
* Incremental encoder

# API

TODO

# Module enable and dependencies

This module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_HARDWARE_CONFIGURATION=n` in `prj.conf` to prevent the module from loading.

When enabled, this module requires the following modules to be enabled:

* OWNTECH_DAC_DRIVER
* OWNTECH_NGND_DRIVER
* OWNTECH_TIMER_DRIVER