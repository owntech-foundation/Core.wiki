**OwnTech HRTIM driver** Zephyr Module is in charge of STM32 G4 High-Resolution timer that is used to drive the power converter.

This module is particularly low-level, and user should preferably interact with the power converter using the [Hardware configuration API](Modules/Hardware%20configuration).

# Enabling or disabling the module

The module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_HRTIM_DRIVER=n` in `prj.conf` to prevent the module from loading.

# Getting started

```hwConfig.pwmSetFrequency(200000);
hwConfig.pwmSetModulation(PWMA, Lft_aligned);
hwConfig.pwmSetDeadtime(PWMA,  250,  250);
hwConfig.pwmSetModulation(PWMC, Lft_aligned);
hwConfig.pwmSetDeadtime(PWMC,  250,  250);
hwConfig.pwmSetDutyCycle(PWMA, 0.5);
hwConfig.pwmSetPhaseShift(PWMA,  0);
hwConfig.pwmInit(PWMA);
hwConfig.pwmStart(PWMA);
hwConfig.pwmSetDutyCycle(PWMC, 0.5);
hwConfig.pwmSetPhaseShift(PWMC,  180);
hwConfig.pwmInit(PWMC);
hwConfig.pwmStart(PWMC);
```


| header | header |
| ------ | ------ |
| ![newplot_8_](uploads/de6ba223087296888bff484b4548ef26/newplot_8_.png)      | ![newplot_8_](uploads/de6ba223087296888bff484b4548ef26/newplot_8_.png)       |
|        |        |
