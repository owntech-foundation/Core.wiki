**OwnTech Scheduling** Zephyr Module is in charge of scheduling user tasks.

[[_TOC_]]

# Overview

This module allows for three tasks to be scheduled:
* The control task, periodic, implemented as an interrupt;
* The application task, implemented as a thread;
* The communication task, implemented as a thread.

# API

TODO

# Module enable and dependencies

This module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_SCHEDULING=n` in `prj.conf` to prevent the module from loading.

When enabled, this module requires the following module to be enabled:

* [OWNTECH_TIMER_DRIVER](Modules/Timer driver)