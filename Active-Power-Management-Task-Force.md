# Active Power Management TF
Shepard: Jon Pattison
## Background
At the microcontroller (MCU) level there are several ways to reduce power usage. Some methods for reducing power consumption are:
* Slow down the clocks, especially the main clock for the core (CPU and main logic) of the device.
* Reduce the supply voltage to the core of the device.
* Stop the main clock.
* Turn off power to the core.
* Turn off power to the clock generator(s).
* Turn off clocks to unused peripherals and peripheral bus controllers.
* Turn off power to unused peripherals.
* Put memory into a low-power (RAM data retained) “not instantly accessible” mode.
* Turn off power to unused sections of memory.
* Turn off power to the entire device except an external “wake-up” pin.

Each of these methods has consequences. The most significant consequence is that it can take up to several 10s of microseconds to recover or respond to an IRQ or event. Sometimes this is tolerable, other times it is not.

Most MCUs have some sort of “sleep modes”. These sleep modes invoke some combination of the methods above. Typically these modes progressively turn off clocks/power to  sets of major functions of the device (ie. [CPU], [CPU+Main Logic], [CPU+Main Logic+Clock Gen], etc.). These sleep modes don’t generally address Active Mode clock speed and core voltage or turning off clocks and/or power to unused parts of the device. All of this is also passive - the application has to manage power on its own by setting each of these parameters when appropriate. This leads to non-portable application code - power management has to be implemented in the application for each specific MCU.

Understanding how the sleep modes and power reduction methods are implemented for each MCU, how all of the methods interact and affect a specific MCU, and how to architect power management into the application is an arduous task that the application programmer shouldn’t have to go through.

## Requirements
Some of the requirements for an implementation of Active Power Management (APM) are:
* Easy for application developers to implement without understanding intimate hardware details. This implies that the API is generic across different hardware.
* Must be “automatic” from the application’s point of view. The application should not have to actively invoke each power saving method.
* Must be able to exclude the APM code from the application without side effects.
* Extensible so additional methods can be implemented in the application.
* Minimal program size impact.
* Minimal RAM usage.
* Negligible MCU performance impact.

## Proposed Interface

    #define APMF_IS_DEVICE                 1
	#define APMF_RESPONSE_TIME_DONT_CARE   2
	#define APMF_FREQUENCY_EXACT           4
	#define APMF_FREQUENCY_DONT_CARE       8
	#define APMF_FREQUENCY_MAX            16
	
	/* Indicates requirements to the APM system. The flags
	* have the following meanings: APMF_IS_DEVICE - the apm_id
	* field identifies a peripheral device. If APMF_IS_DEVICE is 
	* not set then apm_id is a thread pid. APMF_FREQUENCY_EXACT
	* signifies that the frequency_hz parameter contains the exact
	* frequency that this process or device requires.
	* APMF_FREQUENCY_DONT_CARE indicates that the frequency_hz
	* parameter should be ignored. The APMF_FREQUENCY_MAX flag 
	* indicates that this process or device needs the fastest
	* clock frequency available. The max_response_time parameter
	* indicates the maximum tolerable wakeup delay time for this 
	* process or device in microseconds.
	* If the PMF_RESPONSE_TIME_DONT_CARE flag is set then
	* max_response_time is ignored.
	*
	* apm_set_requirements() can be called by any thread or device
	* driver at any time.
	*/

    void apm_set_requirements(apm_flags_t flags, apm_pid_t apm_id, uint32_t frequency_hz, uint16_t max_response_time);

	/* An optional parameter is passed to the xtimer_usleep_until()
	* function to indicate sensitivity to wake-up delay.
	* max_response_time indicates tolerable wake-up delay in
	* microseconds.
	*/
	
	void xtimer_usleep_until(uint32_t *last_wakeup, uint32_t usecs, uint16_t max_response_time = 0);
	
	/* This function gives the application (or maybe device driver)
	* the ability to turn a peripheral on or off. In cases where the
	* peripheral power can’t be turned off, but the clock to the
	* device can be gated, the peripheral clock will be stopped or
	* started as appropriate.
	*
	* The return value of this function is the previous power state
	* for the device.
	*/
	
	#define APMF_POWER_OFF  0
	#define APMF_POWER_ON   1
	
    int apm_set_device_power(apm_flags_t flags, apm_deviceid_t deviceid);

## Request for Comment

Please express your interest in this subject with an email to punchcard60@homesw.net.
