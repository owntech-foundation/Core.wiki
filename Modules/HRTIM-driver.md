**OwnTech HRTIM driver** Zephyr Module is in charge of STM32 G4 High-Resolution timer that is used to drive the power converter.

This module is particularly low-level, and user should preferably interact with the power converter using the [Hardware configuration API](Modules/Hardware%20configuration).

# Enabling or disabling the module

The module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_HRTIM_DRIVER=n` in `prj.conf` to prevent the module from loading.

# Getting started

<iframe src="http://jal.pythonanywhere.com/" width=800 height=1200>