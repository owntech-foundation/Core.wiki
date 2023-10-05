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

The number of tasks available to the user and their stack size can be set in `prj.conf` using respectively `CONFIG_OWNTECH_SCHEDULING_MAX_ASYNCHRONOUS_TASKS` and `CONFIG_OWNTECH_SCHEDULING_ASYNCHRONOUS_TASKS_STACK_SIZE`. The more tasks available, the more stacks will be configured, consuming memory. If you know precisely how many tasks of this kind your code use, it is thus a good thing to adapt the maximum number of tasks to this value in order to reduce memory usage. The default number of available tasks is **3**, and stack size is 512.

If you do not plan to use such tasks, you can set `CONFIG_OWNTECH_SCHEDULING_ENABLE_ASYNCHRONOUS_TASKS` to `n`, fully disabling the functionality and freeing associated memory.

## Available functions list

_Please refer to the_ [_API section_](#api) _below for details on how to use these functions._

All functions are available on the `scheduling` object after including `Scheduling.h`.

### Functions related to the uninterruptible synchronous task

* `int8_t defineUninterruptibleSynchronousTask(void (*periodic_task)(), uint32_t task_period_us, scheduling_interrupt_source_t int_source)`
* `void startUninterruptibleSynchronousTask(bool manage_data_acquisition)`

### Functions related to the asynchronous tasks

* `int8_t defineAsynchronousTask(task_function_t routine)`
* `void startAsynchronousTask(uint8_t task_number)`
* `void suspendCurrentTaskMs(uint32_t duration_ms)`
* `void suspendCurrentTaskUs(uint32_t duration_us)`

# API

## Uninterruptible synchronous task

First call `scheduling.defineUninterruptibleSynchronousTask()`, passing as first parameter the `void(void)` function to be run periodically, and as second parameter the period in µs. _It is not recommended to set a period under 50 µs_. A third, optional, parameter can be either `source_hrtim` or `source_tim6`. If you do use the HRTIM in your application, it is best to not provide this parameter, so that it can default to `source_hrtim`. However, if you do not the HRTIM in your application, you need to provide `source_tim6` as value to this parameter. This dedicates a timer to running the Uninterruptible synchronous task.

Check the return value of the function, if it is `-1`, there have been an error defining the task.

If the return value is `0`, you can later call `scheduling.startUninterruptibleSynchronousTask()` to launch the task. By default, launching the Uninterruptible task will also start [Data Acquisition](Modules/Data acquisition). This function has a facultative parameter, that can be set to `false` in order to instruct the module that we do not want it to manage Data Acquisition.

## Asynchronous tasks

First call `scheduling.defineAsynchronousTask()`, passing as parameter the `void(void)` function to be run in background. The return value must be saved in a variable.

Check the return value of the function, if it is `-1`, there have been an error defining the task. For example, you exceeded the allowed number of asynchronous tasks, and need to edit the `CONFIG_OWNTECH_SCHEDULING_MAX_ASYNCHRONOUS_TASKS` value in `prj.conf`.

If the return value is not `-1`, it represents the task ID. You can later call `scheduling.startUninterruptibleSynchronousTask()` with the task ID as a parameter to launch the task.

In the task main function (function passed as parameter to `defineAsynchronousTask()`), you can call `scheduling.suspendCurrentTaskMs()` or `scheduling.suspendCurrentTaskUs()` to suspend the task for a certain amount of time. This allows to reduce calls to this task when it is not mandatory for it to run permanently, as when no other task is running, asynchronous tasks are "permanently" running in background. This allows to reach a pseudo-periodic behavior. Note that the suspension time represents a minimum duration, and not an exact timing between the execution of the code before the suspension and after it. If you require precise timing, use synchronous tasks for this matter.

# Module enable and dependencies

This module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_SCHEDULING=n` in `prj.conf` to prevent the module from loading.

When enabled, this module requires the following modules to be enabled:

* [OWNTECH_TIMER_DRIVER](Modules/Timer%20driver)
* [OWNTECH_HRTIM_DRIVER](Modules/HRTIM%20driver)
* [OWNTECH_DATA_ACQUISITION](Modules/Data%20acquisition)