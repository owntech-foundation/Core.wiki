**OwnTech Hardware Configuration** Zephyr Module is in charge of configuring the drivers for use with the OwnTech power converter board.

[[_TOC_]]

# Overview

This module provides an easy-to-use, usage-based API to use peripherals by automatically configuring lower level drivers. It provides a high level interface for the following peripherals:

* ADC
* DAC
* HRTIM
* LED
* NGND
* Incremental encoder
* Extra UART

Moreover, the library automatically sets up static configuration required by the OwnTech board. The following configuration is applied:
* VREFBUF is set to 2.048 V
* DAC 2 is set to output 1.024 V on PA6

# API

## ADC
- `void configureAdcTriggerSource(uint8_t adc_number, uint32_t trigger_source)`
- `void configureAdcDiscontinuousMode(uint8_t adc_number, uint32_t dicontinuous_count)`
- `void adcConfigureDma(uint8_t adc_number, bool use_dma)`
- `void adcEnableChannel(uint8_t adc_number, uint8_t channel)`
- `void adcDisableChannel(uint8_t adc_number, uint8_t channel)`
- `uint32_t adcGetEnabledChannelsCount(uint8_t adc_number)`
- `void adcTriggerSoftwareConversion(uint8_t adc_number, uint8_t number_of_acquisitions)`
- `void adcStart()`
- `void adcStop()`

## DAC
- `void initDac1Dac3CurrentMode()`

## NGND
- `void setNgndOn()`
- `void setNgndOff()`

## LED
- `void setLedOn()`
- `void setLedOff()`
- `void setLedToggle()`

## Incremental Encoder
- `void startLoggingIncrementalEncoder()`
- `uint32_t getIncrementalEncoderValue()`

## Power converter
Initialization functions:
- `void initInterleavedBuckMode()`
- `void initInterleavedBoostMode()`
- `void initFullBridgeBuckMode()`
- `void initFullBridgeBoostMode()`
- `void initIndependentMode(bool leg1_buck_mode, bool leg2_buck_mode)`

Duty cycle functions:
- `void setInterleavedDutyCycle(float32_t duty_cycle)`
- `void setFullBridgeDutyCycle(float32_t duty_cycle)`
- `void setLeg1DutyCycle(float32_t duty_cycle)`
- `void setLeg2DutyCycle(float32_t duty_cycle)`

On functions:
- `void setInterleavedOn()`
- `void setFullBridgeOn()`
- `void setLeg1On()`
- `void setLeg2On()`

Off functions:
- `void setInterleavedOff()`
- `void setFullBridgeOff()`
- `void setLeg1Off()`
- `void setLeg2Off()`

## Extra UART
- `void extraUartInit()`
- `char extraUartReadChar()`
- `void extraUartWriteChar(char data)`

# Module enable and dependencies

This module is loaded by default. The user explicitly has to set `CONFIG_OWNTECH_HARDWARE_CONFIGURATION=n` in `prj.conf` to prevent the module from loading.

WARNING: Disabling this module will turn off the automatic configuration required for proper calibration of the OwnTech Twist board. Only proceed if you know what you're doing, or you're working on a different board.

When enabled, this module requires the following modules to be enabled:
* [OWNTECH_ADC_DRIVER](Modules/ADC driver)
* [OWNTECH_DAC_DRIVER](Modules/DAC driver)
* [OWNTECH_HRTIM_DRIVER](Modules/HRTIM driver)
* [OWNTECH_NGND_DRIVER](Modules/NGND driver)
* [OWNTECH_TIMER_DRIVER](Modules/Timer driver)