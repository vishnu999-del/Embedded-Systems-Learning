System Architecture

Monitoring Data Flow

Sensors → ESP32 Nodes → MQTT → ThingsBoard Cloud → Dashboard

Remote Control Flow

ThingsBoard Dashboard → RPC Request → ESP32 Node → Relay

System Components

- ESP32 Node 1 – BAY1
- ESP32 Node 2 – BAY2
- ESP32 Node 3 – BAY3
- MQTT Communication
- ThingsBoard Cloud
- Centralized Monitoring Dashboard

Simulation Environment

Wokwi is used to simulate the three independent ESP32 charging bay nodes.
