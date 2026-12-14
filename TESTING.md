Project Testing and Troubleshooting

Project Title

Remote Health Monitoring Using IoT and Cloud Integration

Testing Activities

The project was tested to assess the operation of its major hardware and software components.

* Temperature Sensor: Checked the LM35 sensor readings.
* Heart Rate and SpO2 Sensor: Checked the MAX30100 sensor readings and sensor response.
* LCD Display: Checked whether readings appeared on the local display.
* Wi-Fi Connectivity: Tested communication through the ESP8266 module.
* Blynk Cloud Integration: Checked whether sensor readings were transmitted to the Blynk dashboard.

Challenges Encountered

1. Wi-Fi disconnection: The ESP8266 occasionally lost its connection.
2. Unstable sensor readings: The MAX30100 sometimes produced inconsistent readings.
3. Power fluctuations: Voltage instability affected component operation.
4. Cloud synchronisation delays: Some readings took time to appear on the dashboard.

Troubleshooting Approaches

* Improved Wi-Fi reconnection handling.
* Allowed sensor warm-up time and ensured proper finger placement.
* Used capacitors and voltage regulation to improve power stability.
* Adjusted data transmission intervals.

Project Status

This document describes the testing activities, challenges and troubleshooting approaches recorded during the academic project.

The project is an educational prototype, not a clinically validated medical device.
