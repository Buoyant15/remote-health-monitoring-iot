Project Components

Project Title

Remote Health Monitoring Using IoT and Cloud Integration

Hardware Components

Component	Purpose
Arduino Uno	Main microcontroller for processing sensor data.
ESP8266 Wi-Fi Module	Provides wireless internet connectivity.
LM35 Temperature Sensor	Measures body temperature.
MAX30100 Sensor	Measures heart rate and blood oxygen saturation (SpO2).
I2C LCD Display	Displays readings locally.
Connecting Wires	Establish electrical connections between components.
Power Supply	Provides power to the system.

Software and Platforms

* Arduino IDE – Used for programming the microcontroller.
* Blynk IoT – Used for cloud integration and remote monitoring.
* Embedded C/C++ – Used to develop the system firmware.

System Overview

The Arduino Uno receives readings from the connected sensors. The ESP8266 provides Wi-Fi connectivity, allowing the system to transmit readings to the Blynk cloud dashboard.

The LCD displays readings locally, while the Blynk dashboard allows users to view the transmitted information remotely.

Note

This documentation describes the components used in the project implementation. The system is an academic prototype and is not intended to replace professional medical equipment.
