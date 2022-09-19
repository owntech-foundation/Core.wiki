**OwnTech Communication** Zephyr Module is in charge of communication. For now, only communication over CAN is implemented.

[[_TOC_]]

# Overview

To use the Communication module, you must first activate if. Refer to the [Module enable and dependencies](#module-enable-and-dependencies) section below for that matter.

Once the module is activated, you can include `CanCommunication.h` in your source file. From there, a `canCommunication` object can be used to interact with the module.

## Available functions list

_Plase refer to the_ [_API section_](#api) _below for details on how to use these functions._

### Functions available on the `canCommunication` object

Accessors:

* `uint16_t getCanNodeAddr()`
* `bool getCtrlEnable()`
* `float32_t getCtrlReference()`
* `uint16_t getBroadcastPeriod()`
* `uint16_t getControlPeriod()`

Mutators:

* `void setCanNodeAddr(uint16_t addr)`
* `void setCtrlEnable(bool enable)`
* `void setCtrlReference(float32_t reference)`
* `void setBroadcastPeriod(uint16_t time_100_ms)`
* `void setControlPeriod(uint16_t time_100_ms)`

# Configuration

TODO

# API

TODO

# Module enable and dependencies

This module has to be explicitly activated. The user has to set `CONFIG_OWNTECH_COMMUNICATION=y` in `prj.conf` to load the module. Moreover, the module relies on a third-party module that has to be downloaded. Activate the `download_thingset.py` extra script in `src/owntech.ini` when you enable this module.

When enabled, this module requires the following module to also be enabled:

* [OWNTECH_DATA_ACQUISITION](Modules/Data%20acquisition)