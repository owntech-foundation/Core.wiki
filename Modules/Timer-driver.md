**OwnTech Timer driver** Zephyr Module is in charge of STM32 G4 Timers.

The module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_TIMER_DRIVER=n` in `prj.conf` to prevent the driver from loading.

To use the Timer driver module, just include `"timer.h"` in your source file.

The Timer driver module allows you to control a timer on the STM32 G4 board. Currently, only the Timer 6 is supported.

Functions provided by the Timer driver module:
- `void timer_config(const struct device* dev, const struct timer_config_t* config)`
- `void timer_start(const struct device* dev, uint32_t t_usec)`
- `uint32_t timer_get_count(const struct device* dev)`

The first parameter of these functions have to be the timer object defined by Zephyr. It can be obtained using the following macros:
```C
#define TIMER6_NODELABEL DT_NODELABEL(timers6)
#define TIMER6_LABEL     DT_PROP(TIMER6_NODELABEL, label)
```
Then calling:
```C
struct device* timer6 = device_get_binding(TIMER6_LABEL);
```

The `timer_config()` function takes a parameter which is a configuration structure, defined as follows:
```C
struct timer_config_t
{
	uint32_t         timer_enable_irq : 1;
	timer_callback_t timer_callback;
};
```
This structure is used to configure the callback function called when the timer times out.
E.g.:

```
static void user_defined_isr()
{
	// Place your code here
}

void main(void)
{
	struct timer_config_t timer_cfg =
	{
		.timer_enable_irq = 1,
		.timer_callback   = user_defined_isr
	};
	timer_config(timer6, &timer_cfg);
}
```

The `timer_start()` function is used to start the timer. It takes as a parameter the duration of the timer, in µs.

Finally, the `timer_get_count()` function can be called to read the current value of the timer counter.