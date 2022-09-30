**OwnTech NGND driver** Zephyr Module is in charge of driving the Neutral-Ground switch of the Power Converter.

[[_TOC_]]

# How to use

To change the state of the Neutral-Ground switch using the NGND driver, the `ngnd.h` file must be included:
```c
#include "ngnd.h"
```
Then, the driver structure has to be obtained from Zephyr using the following function:
```c
const struct device* ngnd_driver = device_get_binding(NGND_DEVICE);
```
Finally, the driver can be used to change the switch state using the following function:
```c
void ngnd_set(const struct device* dev, int value);
```
With `dev` being the driver structure obtained previously, and `value` either 0 or 1.

## Example

```c
#include "ngnd.h"

static const struct device* ngnd_driver = NULL;

void init()
{
  ngnd_driver = device_get_binding(NGND_DEVICE);
}

void enable_ngnd()
{
  ngnd_set(ngnd_driver, 1);
}
```

# Technical information

This driver has a [Zephyr-style](https://docs.zephyrproject.org/latest/reference/drivers/index.html) implementation. It does use the standard `DEVICE_DT_DEFINE()` macro that allows it to be loaded automatically if the module is enabled and the device is activated in the device tree. However, it does not apply the board-agnostic layer used by Zephyr to allow generic driver.

# Enabling or disabling the module

The module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_NGND_DRIVER=n` in `prj.conf` to prevent the module from loading. However, even if not used directly by your code, disabling this module may lead to power converter not outputting any power.