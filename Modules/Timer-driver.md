**OwnTech Timer driver** Zephyr Module is in charge of STM32 G4 Timers.

[[_TOC_]]

# Driver capabilities

The Timer driver module allows you to control a timer on the STM32 G4 board. Currently, only Timers 4, 6 and 7 are supported.

The following functions are provided by the Timer driver module:
- `void timer_config(const struct device* dev, const struct timer_config_t* config)`
- `void timer_start(const struct device* dev)`
- `uint32_t timer_get_count(const struct device* dev)`

# How to use

## Getting access to the driver
To use the Timer driver module, you have to include `"timer.h"` in your source file:
```c
#include "timer.h"
```
To interact with the drivers, one must obtain a pointer to the driver structure from Zephyr:
```c
const struct device* timer6 = device_get_binding(TIMER6_DEVICE);
```

Using this pointer, the user is able to interact with the driver functions. The pointer must be provided as first argument of all driver-related functions.

## timer_config()

The `timer_config()` function takes a parameter which is a configuration structure, defined as follows:
```c
struct timer_config_t
{
	// Mode selection
	uint32_t         timer_enable_irq     : 1;
	uint32_t         timer_enable_encoder : 1;
	// IRQ mode configuration
	timer_callback_t timer_irq_callback;
	uint32_t         timer_irq_t_usec;
	// Encoder mode configuration
	pin_mode_t       timer_enc_pin_mode;
};
```
This structure is used to configure the timer function. Two modes are available:
- `irq mode`: periodically call a user-defined function.
- `encoder mode`: timer is used to read an external incremental encored

To select either of these modes, set the appropriate `timer_enable_***` member of the structure to `1`, and the other to `0`.
**NOTE: behavior is undefined if both modes are enabled.**


### IRQ mode
**NOTE: this mode is currently only supported by timer 6 and timer 7.**

In IRQ mode, user has to define both `timer_irq_callback` and `timer_irq_t_usec`. The other members of the structure are ignored.
- `timer_irq_callback`: fill with a pointer to a void(void) function. This function will be called on timer timeout.
- `timer_irq_t_usec`: set the period of the timer timeout in µs. The value must be in range 2 to 6553.

### Encoder mode
**NOTE: this mode is currently only supported by timer 4.**

In encoder mode, user has to define `timer_enc_pin_mode`. The other members of the structure are ignored.

`timer_enc_pin_mode` defines the mode of the GPIO pin, and must be set to a value of the following enum:
```c
typedef enum
{
	no_pull,
	pull_up,
	pull_down
} pin_mode_t;
```
To set this parameter appropriately, refer to your encoder documentation.

## timer_start()

The `timer_start()` function is used to start the timer. The timer must have been configured first using the `timer_config()` function.

## timer_get_count()

Finally, the `timer_get_count()` function can be called to read the current value of the timer counter.

## Examples

### IRQ mode

```c
#include "timer.h"

static const struct device* timer6 = NULL;

static void user_defined_isr()
{
	// Place your code here
}

void main(void)
{
	timer6 = device_get_binding(TIMER6_DEVICE);

	struct timer_config_t timer_cfg = {0};

	timer_cfg.timer_enable_irq = 1;
	timer_cfg.timer_callback   = user_defined_isr;
	timer_cfg.timer_irq_t_usec = 50;

	timer_config(timer6, &timer_cfg);

	timer_start(timer6); // user_defined_isr() will be called every 50 µs
}
```

### Encoder mode

```c
#include "timer.h"

void main(void)
{
	static const struct device* timer4 = device_get_binding(TIMER4_DEVICE);

	struct timer_config_t timer_cfg = {0};

	timer_cfg.timer_enable_encoder = 1;
	timer_cfg.timer_enc_pin_mode   = pull_up;

	timer_config(timer4, &timer_cfg);

	timer_start(timer4);

	while(1)
	{
		uint32_t position = timer_get_count(timer4);
		// ...
	}
}
```

# Technical information

This driver has a [Zephyr-style](https://docs.zephyrproject.org/latest/reference/drivers/index.html) implementation. It does use the standard `DEVICE_DT_DEFINE()` macro that allows it to be loaded automatically if the module is enabled and the device is activated in the device tree. It also provides a board-agnostic layer that would allow, if wanted, to write Timer drivers for other boards.

The only difference with a Zephyr driver would be that it explicitly and individually checks for the presence and status of `timers6` and `timers7` nodes in the device tree instead of being fully generic and run as many drivers as there are compatible nodes.

# Enabling or disabling the module

The module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_TIMER_DRIVER=n` in `prj.conf` to prevent the driver from loading.