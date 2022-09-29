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

Function to get an input pin:
* `uint8_t readPin(pin_t pin)`

Functions to act on an output pin:
* `void setPin(pin_t pin)`
* `void resetPin(pin_t pin)`
* `void togglePin(pin_t pin)`
* `void writePin(pin_t pin, uint8_t value)`

# API

## OwnTech GPIO API

The OwnTech GPIO API uses the STM32 naming of the pins (PA5, PB7, etc.).
All functions are provided by a `gpio` object which becomes available after including the header.

A pin first has to be configured in one of the following modes:
* `INPUT`
* `INPUT_PULLUP`
* `OUTPUT`

This is done using the `configurePin()` function.

Then, the pin can be handled using one of the acting or getting functions depending on its configuration.

Example:
```c
#include <stdio.h>
#include "GpioApi.h"
void main(void)
{
  gpio.configurePin(PA5, OUTPUT);
  gpio.configurePin(PC13, INPUT);
  while(1)
  {
    gpio.togglePin(PA5);
    uint8_t val = gpio.readPin(PC13);
    printf("Input value: %d\n", val);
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
#include <stdio.h>
#include "GpioApi.h"
void main(void)
{
  gpio_pin_configure(GPIO_A, 5, GPIO_OUTPUT_ACTIVE);
  gpio_pin_configure(GPIO_C, 13, GPIO_INPUT);
  while(1)
  {
    gpio_pin_toggle(GPIO_A, 5);
    int val = gpio_pin_get(GPIO_C, 13);
    printf("Input value: %d\n", val);
    k_msleep(1000);
  }
}
```

# Module enable and dependencies

This module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_GPIO_API=n` in `prj.conf` to prevent the module from loading.

This module does not depend on any other module.