**OwnTech Communication** Zephyr Module is in charge of communication over CAN.

[[_TOC_]]

# Overview

TODO

## Available functions list
_Plase refer to the [API section](#api) below for details on how to use these functions._

TODO

# Configuration

TODO

# API

TODO

# Module enable and dependencies

This module has to be explicitly activated. The user has to set `CONFIG_OWNTECH_COMMUNICATION=y` in `prj.conf` to load the module. Moreover, the module relies on a third-party module that has to be downloaded. Activate the `download_thingset.py` extra script in `src/owntech.ini` when you enable this module.

When enabled, this module requires the following module to also be enabled:
* [OWNTECH_DATA_ACQUISITION](Modules/Data acquisition)