###Background
Originally developed through several separate proposals for the practicum project, the Bluetooth Data Acquisition system, or BluDAQ, was resulting amalgam of several ideas related to networkable devices, environmental monitoring, and automation. The current mobile and IoT (internet of things) trend is heavily focused on sensors and data usability. The overall focus of the practicum project was then to develop something that would be both current and useful outside of the scope of the practicum.

###Objective
The objective of this project is to design and build a stand-alone Bluetooth-enabled environmental monitoring device that can be used to sense motion, temperature, humidity, pressure, and light. Additionally, a user-friendly application must allows for easy monitoring and notifications of these sensors. The software must also allow the user to create automated tasks that drive the several relays included in the device for controlling appliances. The device will be wireless and may include a built-in rechargeable battery. The BluDAQ system will allow for easy and effective wireless monitoring and automation.

###Need Statement
* There exist a plethora of networkable sensors, but they tend to be specialized and contain a limited variety of sensors.
* Automation systems are too costly for simple tasks
    +     This limits their presence in retail markets for consumer goods
* Modern data acquisition systems tend to lack extensibility and user focus
    +     User interfaces tend to be over simplified or too technical
    +     Limited device connectivity support
    +     Use of proprietary communication standards limits development and usefulness 

###Engineering Requirements
Below are individual requirements by category for the system:

* **Functionality**
    +    The device should be easy to set up.
    +    The device should have a case to protect the motherboard.
        +        The case may be waterproof
        +        The case should be ergonomic
        +        The case should be aesthetically pleasing
    +    The system should be able to detect motion within 6 m from the device.
    +    The device must be interfaceable.
    +    The system should be able to detect temperature in the range of -40 to 85 οC. 
    +    The system should be able to detect humidity in the range of 0 to 100% relative humidity.
    +    The system should be able to detect pressure in the range of 300 to 1100 hPa.
    +    The system should be able to detect light in the range of 400 to 500nm wavelength.
    +    The system must be able to operate wirelessly with the use of a battery.
        +        The battery should be rechargeable. 
        +        If the battery is not rechargeable it should be a commonly available battery type (AA, AAA, 9v, etc.).

* **Performance**
    +    The system must implement wireless communications with less than a 5 second response time.
    +    The humidity sensor accuracy tolerance must be ±3% relative humidity.

* **Economic**
    +    The cost for developing the system (parts) should not exceed $200.
    +    The total cost for manufacturing should not exceed $50 per unit.

* **Energy**
    +    The operating lifetime for a rechargeable battery should be no less than 120 hours.
    +    The system must have a peak current draw of 1A (per USB spec).

* **Environmental**
    +    The device should be manufactured lead-free (RoHS).

* **Health and Safety**
    +    The system must not expose humans to unhealthy levels of electromagnetic radiation.
    +    The system must not have exposed electrical contacts.
    +    The device must not catch fire or explode under reasonable operating conditions.

* **Legal**
    +    The system must use a pairing mechanism to prevent unauthorized or unwarranted access.

* **Maintainability**
    +    The system design must allow user replacement of the battery should it fail

* **Manufacturability**
    +    25% of components must be surface mount.
    +    There should be testing pads or jumpers for debugging.
    +    The system must be manufactured on a two-layer PCB with dimensions of no greater than 16 in^2 with no side of length less than 1 inch or greater than 12 inches.
    +    The system must be manufactured using surface mount components that are no smaller than an 0603 package.
    +    The system must be not be manufactured using any BGA, µBGA, or LGA packaged component. 

* **Operational**
    +    The system should be able to operate in the temperature range of -40℃ to 85℃.

* **Political**
    +    The product should not be built in sweatshops or with child labor.
    +    Components should be free of conflict resources.