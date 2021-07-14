**OwnTech VREFBUF driver** Zephyr Module is in charge of OwnTech Power Converter VREFBUF peripheral.

The module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_VREFBUF_DRIVER=n` in `prj.conf` to prevent the driver from loading. However, this module is required for good operation of the board, and should not be disabled.

When the module is loaded, the VREFBUF peripheral of the STM32 is configured to output 2.048 V as voltage reference for ADCs and DACs.

The module does not expose any public function.

