# IIoT Smart Energy & Utility Telemetry Pipeline

## 📌 Project Overview
In this project, we needed to stream data from various types of Schneider Electric power, gas, and air flow meters to our web dashboards. Using my expertise in Node-RED, I mapped the specific data registers required for each device. For modern power meters, I established direct connections using Modbus TCP/IP. For legacy power meters and all gas/air flow meters, I routed the connections through a Modbus TCP gateway, polling each device via its unique Slave ID. After preparing and standardizing the register payloads, I developed two parallel data distribution scenarios for the web dashboards: the first publishing through OPC UA, and the second utilizing MQTT.

## ⚙️ Key Engineering Challenges Solved
* **Dual-Protocol Ingestion:** Engineered a Node-RED pipeline capable of polling both direct **Modbus TCP/IP** devices (Schneider PM7400 & PM5700) and legacy **Modbus RTU** devices (Schneider PM2100, gas, and air flow meters) sitting behind a serial-to-TCP gateway.
* **Network & Gateway Optimization:** Sequenced Modbus polling requests within Node-RED to prevent overwhelming the serial gateway buffer while maintaining high-resolution telemetry.
* **Web Dashboard Integration (Dual-Path):** Engineered two distinct data delivery scenarios to feed the company web dashboards. The first scenario exposes the structured telemetry via a local **OPC UA Server**, while the second scenario formats the data into JSON and publishes it to a **Dockerized RabbitMQ (MQTT)** broker.

## 🔄 Node-RED Flow Design
1- Direct Forward through OPCUA.png
2- Direct Forward through MQTT.png
3- Meters connected to gateway and Forward Data through OPCUA.png

### 1. Direct Modbus TCP Polling (PM7400 / PM5700)
![Direct Modbus Flow](Direct Forward through MQTT.png)
*This flow handles direct IP-based Modbus polling, extracting the required registers and routing the payloads.*

### 2. Multi-Slave Gateway Polling (PM2100 & Gas/Air Flow)
![Gateway Flow](Meters connected to gateway and Forward Data through OPCUA.png)
*This flow sequences requests to a single Gateway IP, iterating through multiple Slave IDs to extract data from daisy-chained serial meters without packet collision.*

## 🛠️ Tech Stack & Protocols
* **Edge Runtime:** Node-RED
* **Industrial Hardware:** Schneider Electric PM7400, PM5700, PM2100, Gas & Air Flow Meters, Modbus Gateways
* **Protocols:** Modbus TCP/IP, Modbus RTU, OPC UA, MQTT
* **IT Infrastructure:** MQTT, RabbitMQ, Docker, Portainer
