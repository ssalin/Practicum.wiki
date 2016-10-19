##Project Proposal:

BluDAQ is a Bluetooth-enabled environmental monitor and automation system perfect for home or business applications. Monitor any location with a user-friendly application, set alerts, or configure automated tasks. BluDAQ is equipped with several user-configurable onboard relays for controlling 120V AC and DC appliances. A built-in rechargeable battery makes wireless monitoring easy and convenient. 

###Features:
* Bluetooth connectivity
* Easy-to-use application for monitoring and automation
* Rechargeable built-in battery
* (2x) User-accessible SPST relays
* Programmable automation tasks
* Sensors:
    +     Motion Sensor
    +     Temperature Sensor
    +     Humidity Sensor
    +     Pressure Sensor
    +     Light Sensor


###Project Summary:

Utilizing an ATMega328 microcontroller, the device will gather data from a variety of sensors and make it available to the user via a serial interface or UART. The hardware component of the design is a combination automation controller and data acquisition system. The device will utilize Bluetooth for live data streaming from the controller, as well as options for configuring the automation controller. Using the EEPROM in the microcontroller the device will be able to run automation tasks while not connected to the Bluetooth host application, triggering the relays based off of a value from one or more sensors. The power of the device will be handled by a charge controller, allow for the device to be powered by a USB connection and manage the battery. Ideally, the software application would host a variety of operating system tasks allowing for sensors to trigger more complex actions and notifications. 

## BluDAQ Configuration Proposal:

![](https://github.com/ssalin/Practicum/blob/Master/Documentation/Images/BluDAQ%20-%20Block%20Diagram.png)
###Practicum Requirements Synopsis:

**Processing Module:** ATMega328/P Microcontroller

**Inputs:**
* Bluetooth (Serial / UART)
* Push Button
* Sensor Array (I2C)
    * Temperature
    * Humidity 
    * Pressure
* Photodiode
* PIR Motion Sensor
* Battery Monitor
	

**Outputs (Transducers):**
* Bluetooth (Serial / UART)
* LEDs (Status / Power)
* SPST Relay
