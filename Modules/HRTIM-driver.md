**OwnTech HRTIM driver** Zephyr Module is in charge of STM32 G4 High-Resolution timer.

# Enabling or disabling the module

The module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_HRTIM_DRIVER=n` in `prj.conf` to prevent the module from loading.