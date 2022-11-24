**OwnTech Scheduling** Zephyr Module is in charge of scheduling user tasks.

[[_TOC_]]

# Overview

This module allows for two kinds of tasks to be scheduled:

* An uninterruptible synchronous task;
* Various asynchronous tasks.

In any case, tasks must NOT contain an infinite loop (such as `while(1)`): tasks are executed either periodically by the API (synchronous tasks), or run in background in a loop managed by the API itself (asynchronous tasks).

## Uninterruptible synchronous task

This task is run periodically and is intended at containing all priority control code.

It is implemented as an interrupt triggered by a timer and will run with absolute priority over any other tasks.

Only one task of this kind can be defined.

## Asynchronous tasks

These tasks are run in background when no other task is running.

They are implemented as threads, each one requiring a stack, thus consuming memory.

The number of tasks available to the user and their stack size can be set in `prj.conf` using respectively `CONFIG_OWNTECH_SCHEDULING_MAX_ASYNCHRONOUS_TASKS` and `CONFIG_OWNTECH_SCHEDULING_ASYNCHRONOUS_TASKS_STACK_SIZE`. The more tasks available, the more stacks will be configured, consuming memory. If you know precisely how many tasks of this kind your code use, it is thus a good thing to adapt the maximum number of tasks to this value in order to reduce memory usage. The default number of available tasks is 3, and stack size is 512.

If you do not plan to use such tasks, you can set `CONFIG_OWNTECH_SCHEDULING_ENABLE_ASYNCHRONOUS_TASKS` to `n`, fully disabling the functionality and freeing associated memory.

## Available functions list

All functions are available on the `scheduuling` object after including `Scheduling.h`.

### Functions related to the uninterruptible synchronous task

* `int8_t defineUninterruptibleSynchronousTask(void (*periodic_task)(), uint32_t task_period_us)`
* `void startUninterruptibleSynchronousTask()`

### Functions related to the asynchronous tasks

* `int8_t defineAsynchronousTask(task_function_t routine)`
* `void startAsynchronousTask(uint8_t task_number)`
* `void suspendCurrentTaskMs(uint32_t duration_ms)`
* `void suspendCurrentTaskUs(uint32_t duration_us)`

# Module enable and dependencies

This module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_SCHEDULING=n` in `prj.conf` to prevent the module from loading.

When enabled, this module requires the following module to be enabled:

* [OWNTECH_TIMER_DRIVER](Modules/Timer%20driver)