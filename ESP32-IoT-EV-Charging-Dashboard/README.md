IoT-Based Smart EV Charging Station

A Cloud-Connected Multi-Bay EV Charging Monitoring and Control System

1. Project Introduction

The IoT-Based Smart EV Charging Station is a cloud-connected monitoring and control system designed to manage multiple EV charging bays.

The system uses ESP32 controllers to collect charging parameters and communicate with the ThingsBoard IoT platform using MQTT. It provides real-time monitoring, remote relay control, and warning alerts through a centralized dashboard.

The project implements three independent charging bays using Wokwi simulation.

2. Problem Statement

As the number of electric vehicles increases, managing multiple charging stations becomes more challenging.

Traditional charging systems may lack:

- Centralized monitoring of multiple charging bays.
- Real-time visibility of electrical parameters.
- Remote charging control.
- Automatic warning notifications for abnormal conditions.

This project addresses these challenges through an IoT-based monitoring and control solution.

3. Project Objectives

- Monitor three EV charging bays independently.
- Collect voltage, current, power, and temperature readings.
- Transmit real-time telemetry using MQTT.
- Visualize charging information through ThingsBoard.
- Enable remote relay ON/OFF control using RPC.
- Generate warning alerts during overload conditions.

4. System Architecture

The system consists of three independent ESP32-based charging bay nodes connected to the ThingsBoard cloud platform.

Monitoring communication:

Sensors → ESP32 → MQTT → ThingsBoard → Dashboard

Remote control communication:

ThingsBoard Dashboard → RPC → ESP32 → Relay

Each charging bay independently collects and publishes its telemetry data.

5. Hardware Components

The following components are used in the simulated system:

- ESP32 development board (three simulated nodes).
- Voltage sensing module.
- Current sensing module.
- Temperature sensor.
- Relay module.
- Status LEDs.
- Wokwi virtual simulation environment.

6. Software and Technologies

Technology| Purpose
C/C++| Embedded programming
ESP32| Main controller
Arduino Framework| Embedded development
VS Code| Development environment
PlatformIO| Build and project management
Wokwi| Hardware simulation
MQTT| Communication protocol
ThingsBoard Cloud| IoT monitoring platform

7. MQTT Communication

MQTT is used to transfer telemetry data from the ESP32 nodes to ThingsBoard.

Each charging bay publishes:

- Bay ID
- Voltage
- Current
- Power
- Temperature
- Charging status
- Throttle level
- Load decision
- Overload status

MQTT provides lightweight communication between the simulated ESP32 nodes and the cloud platform.

8. Three Charging Bays Monitoring

The project contains three independent charging bays:

- BAY1
- BAY2
- BAY3

Each bay collects and publishes its own telemetry information.

The centralized dashboard provides an overview of all three bays, allowing their operating conditions to be monitored from one location.

9. ThingsBoard Dashboard

ThingsBoard Cloud is used for centralized monitoring and visualization.

Dashboard functionality includes:

- Real-time telemetry visualization.
- Individual bay monitoring.
- Combined charging station overview.
- Voltage, current, power, and temperature monitoring.
- Charging status and load decision display.
- Warning alarm monitoring.

10. RPC Functionality

Remote Procedure Calls (RPC) enable control of the charging bay relays through ThingsBoard.

Implemented RPC method:

"setRelayState"

Example commands:

- "true" – Switch relay ON.
- "false" – Switch relay OFF.

The ESP32 receives the RPC request, changes the relay state, and sends a response.

11. Warning Alerts and Alarms

The system includes overload warning detection through ThingsBoard alarm functionality.

When the configured overload condition is detected, a warning alarm is generated.

The alarm dashboard allows users to monitor active and cleared warning alarms.

12. Results and Conclusion

The project demonstrates:

- Three independent ESP32 charging bay simulations.
- Real-time telemetry communication using MQTT.
- Centralized monitoring through ThingsBoard Cloud.
- Remote relay control using RPC.
- Warning alarm generation and monitoring.

The project demonstrates how embedded systems and IoT technologies can be integrated to develop a remotely monitored EV charging station.

13. Future Scope

- Integration with physical EV charging hardware.
- Mobile application development.
- User authentication and billing.
- Energy consumption and cost analysis.
- Automatic load balancing.
- Historical data analysis.
- Renewable energy integration.

14. Technologies and Skills Demonstrated

- Embedded C/C++ programming.
- ESP32 and Arduino development.
- MQTT communication.
- IoT cloud integration.
- ThingsBoard dashboards.
- RPC-based remote control.
- Alarm and warning systems.
- Multi-node monitoring.

---

Developed by: Y. Vishnu Vardhan

Department: Electronics and Communication Engineering

University: VIT-AP University
