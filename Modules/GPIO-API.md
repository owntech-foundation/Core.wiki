**OwnTech GPIO API** Zephyr Module provides an easy-to-use API to interact with GPIOs.

[[_TOC_]]

# Overview

To use a GPIO PIN, the pin must first be configured using the `configurePin()` function.

Then, it is possible to interact with the pin to set it to a specific value or toggle its value.

To use the GPIO API module, include `GpioApi.h` in your source file. From there, a `gpio` object can be used to interact with the module.

It is also possible to use Zephyr GPIO API directly after including `GpioApi.h`.

## Available functions list

_Please refer to the [API section](#api) below for details on how to use these functions._

Configuration function:

- `void configurePin(pin_t pin, gpio_flags_t flags)`

Functions to act on a pin:

* `void setPin(pin_t pin)`
* `void resetPin(pin_t pin)`
* `void togglePin(pin_t pin)`
* `void writePin(pin_t pin, uint8_t value)`

# API

## OwnTech GPIO API

The OwnTech GPIO API uses the STM32 naming of the pins (PA5, PB7, etc.).
All functions are provided by a `gpio` object which becomes available after including the header.

A pin first have to be configured in one of the following modes:
* `INPUT`
* `INPUT_PULLUP`
* `OUTPUT`

This is done using the `configurePin()` function.

Then, the pin can be handled using one of the acting functions.

Example:
```c
#include "GpioApi.h"
void main(void)
{
  gpio.configurePin(PA5, OUTPUT);
  while(1)
  {
    gpio.togglePin(PA5);
    k_msleep(1000);
  }
}
```

## Zephyr GPIO API

Including `GpioApi.h` provides the ability to directly use [Zephyr GPIO API](https://docs.zephyrproject.org/apidoc/latest/group__gpio__interface.html) without having to obtain the device tree objects.

The header allows to use `GPIO_A`, `GPIO_B`, `GPIO_C` and `GPIO_D` with the Zephyr GPIO functions, notably:
* `int gpio_pin_get(const struct device *port, gpio_pin_t pin)`
* `int gpio_pin_set(const struct device *port, gpio_pin_t pin, int value)`
* `int gpio_pin_toggle(const struct device *port, gpio_pin_t pin)`

For example:
```c
#include "GpioApi.h"
void main(void)
{
  gpio_pin_configure(GPIO_A, 5, GPIO_OUTPUT_ACTIVE);
  gpio_pin_configure(GPIO_B, 7, GPIO_INPUT);
  while(1)
  {
    gpio_pin_toggle(GPIO_A, 5);
    int val = gpio_pin_get(GPIO_B, 7);
    k_msleep(1000);
  }
}
```

# Module enable and dependencies

This module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_GPIO_API=n` in `prj.conf` to prevent the module from loading.

This module does not depend on any other module.