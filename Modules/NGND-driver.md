**OwnTech NGND driver** Zephyr Module is in charge of OwnTech Power Converter Neutral-Ground switch.

The module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_NGND_DRIVER=n` in `prj.conf` to prevent the module from loading. However, even if not use directly by your code, disabling this driver may lead to power converter not outputting any power.

[[_TOC_]]

# Overview

The NGND driver drives the Neutral-Ground switch of the Power Converter.

# How to use

To change the state of the Neutral-Ground switch using the NGND driver, the `ngnd.h` file must be included:
```c
#include "ngnd.h"
```
Then, the driver structure has to be obtained from Zephyr using the following function:
```c
const struct device* ngnd_driver = device_get_binding(NGND_LABEL);
```
Finally, the driver can be use to change the switch state using the following function:
```c
void ngnd_set(const struct device* dev, int value);
```
With `value` either 0 or 1.

# Example of use

```c
#include "ngnd.h"

static const struct device* ngnd_driver = NULL;

void init()
{
  ngnd_driver = device_get_binding(NGND_LABEL);
}

void enable_ngnd()
{
  ngnd_set(ngnd_driver, 1);
}
```