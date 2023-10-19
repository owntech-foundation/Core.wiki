With the power API, you can initialize a leg with the configuration from the device tree defined in the 'zephyr\\boards\\shields\\twist\\pwm_leg.dtsi'.

```c
    power.initLegMode(LEG1, PWMx1, VOLTAGE_MODE); // initialize leg1 in voltage mode and control output 1
    power.initLegMode(LEG1, PWMx2, VOLTAGE_MODE); // initialize leg1 in voltage mode and control output 2
    power.initLegMode(LEG1, PWMx1, CURRENT_MODE); // initialize leg1 in current mode and control output 1
    power.initLegMode(LEG1, PWMx2, CURRENT_MODE); // initialize leg1 in current mode and control output 2
```

If you have a twist, ownverter or O2 board you can also use these functions to initialize the converter in buck or boost mode :

```c
    power.initLegBuck(LEG1, VOLTAGE_MODE); // initialize leg1 in buck voltage mode
    power.initLegBuck(LEG1, CURRENT_MODE); // initialize leg1 in buck current mode
    power.initLegBoost(LEG1); // initialize leg1 in boost voltage mode
```

The input parameter is the name of the leg as specified in the device tree (for this example, the name of the leg is LEG1).

You can also set your legs to work interleaved :

```c
    power.initAllBuck(VOLTAGE_MODE); // initialize all legs in buck voltage mode
    power.initAllBuck(CURRENT_MODE); // initialize all legs in buck current mode
    power.initAllBoost(); // initialize all legs in boost voltage mode
```

When the legs have been initialized, you can use the following functions to start, stop the PWM and control the duty_cycle :

```c
    power.setLegDutyCycle(LEG1, 0.5); // set duty cycle for a leg
    power.setAllDutyCycle(0.5); // set duty cycle for all legs
    power.startLeg(LEG1); // start a leg
    power.startAll(); // start all legs
    power.stopLeg(LEG1); // stop a leg
    power.stopAll(); // stop all legs
```
