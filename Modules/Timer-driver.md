**OwnTech Timer driver** Zephyr Module is in charge of STM32 G4 Timers.

The module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_TIMER_DRIVER=n` in `prj.conf` to prevent the driver from loading.

[[_TOC_]]

# Driver capabilities

The Timer driver module allows you to control a timer on the STM32 G4 board. Currently, only Timer 6 and 7 are supported.

The following functions are provided by the Timer driver module:
- `void timer_config(const struct device* dev, const struct timer_config_t* config)`
- `void timer_start(const struct device* dev, uint32_t t_usec)`
- `uint32_t timer_get_count(const struct device* dev)`

# How to use

## Getting access to the driver
To use the Timer driver module, you have to include `"timer.h"` in your source file:
```c
#include "timer.h"
```
Zephyr uses device-tree macros to interact with drivers. The correct macro must be declared and used to obtain a pointer to the driver structure from Zephyr:
```c
#define TIMER6_LABEL DT_PROP(DT_NODELABEL(timers6), label)

const struct device* timer6 = device_get_binding(TIMER6_LABEL);
```

Using this pointer, the user is able to interact with the driver functions. The pointer must be provided as first argument of all driver-related functions.

## timer_config()

The `timer_config()` function takes a parameter which is a configuration structure, defined as follows:
```c
struct timer_config_t
{
	uint32_t         timer_enable_irq : 1;
	timer_callback_t timer_callback;
};
```
This structure is used to configure the callback function called when the timer times out.

## timer_start()

The `timer_start()` function is used to start the timer. It takes as a parameter the duration of the timer, in µs. The allowed values for duration is an integer within range [ 1 : 6553 ].

## timer_get_count()

Finally, the `timer_get_count()` function can be called to read the current value of the timer counter.

# Example of use

```c
#include "timer.h"

#define TIMER6_LABEL DT_PROP(DT_NODELABEL(timers6), label)

static const struct device* timer6 = NULL;

static void user_defined_isr()
{
	// Place your code here
}

void main(void)
{
	timer6 = device_get_binding(TIMER6_LABEL);

	struct timer_config_t timer_cfg =
	{
		.timer_enable_irq = 1,
		.timer_callback   = user_defined_isr
	};
	timer_config(timer6, &timer_cfg);

	timer_start(timer6, 50); // user_defined_isr() will be called every 50 µs
}
```