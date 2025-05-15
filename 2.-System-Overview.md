This page consists of a block diagram of the system, and top-level flow charts of software implementation. 
# Diagrams
## Whole System Block Diagram
![image](https://github.com/user-attachments/assets/d2a9b870-fb8b-4ad7-a3e5-c23071ce7a2d)

## Base Node
![image](https://github.com/user-attachments/assets/3c70de91-d692-4009-bc77-715e82067330)

## General Node
![image](https://github.com/user-attachments/assets/303f7979-03d9-4bfd-b43c-fa1203c8a0b7)

## Display Node
![image](https://github.com/user-attachments/assets/a3da02c4-edee-4831-9c52-0dfe228155b0)

## User Action Node
![image](https://github.com/user-attachments/assets/f2874fe0-fe67-4ece-b7e2-f70677322680)

# Sensor Integration
Three sensors will be used in the development of this project. 
## User Action Node
An accelerometer will be used to collect x, y, and z acceleration to estimate any form of rotation or tilt. A base value will be measured and alterations around this within a certain bound will trigger an action, in this case a shot from the player. This will be integrated to the Thingy52 using the LIS2DH12 device and Zephyr's sensor API. The data will be sent to the base node. 
## AWR1843BOOST (Radar Sensor)
Automotive radar sensing (x, y, z, and velocity) will be collected in short intervals. This data will be passed through a bounding box filter to obtain only values within the grids. The data will be collected and filtered on a tracking node where the relevant data values will be sent to the base node to be processed with reference to the tracking nodes. 
## Ultrasonic Sensor
Each tracking node will have an ultrasonic sensor connected. The sensor will trigger and echo every 0.1s, sending the distance result to the base node for processing. The ultrasonic sensor emits a high-frequency sound wave, and calculates a distance value based on the time taken for the echo to return. The distance value is read by the tracking node and sent to the base node for processing. 

# Wireless Network Communication
## Bluetooth: iBeacon Protocol
The iBeacon protocol is used to send data to the base node for processing. This includes relevant distance from a tracked object in the grid area and the distance value from the attached ultrasonic sensor. Separate sensor data is sent in separate packets. The sensor values will be sent within a 0.2s period for fast movement updates. The iBeacon protocol is also used to communicate the remaining lives from the base node to the user action node in order to update the RGB LED colour indicator. 
## iBeacon Advertising Format
An iBeacon message is 31 bytes -> (bt_data_flags (preamble and length), type of packet, company id, iBeacon type, iBeacon length, UUID, five data bytes).
The final five bytes will hold the relevant data being sent. The radar values require two bytes for the x value and two bytes for the y data. The ultrasonic data requires two bytes, therefore it needs to be sent in a separate packet. 
## MQTT
The MQTT packet format will be used by the base node to communicate with the display node. This includes all relevant display information such as:
* Game state (paused/playing)
* Actor locations (player, enemies, and bullets)
* Current score
* Number of lives

This data will be sent every 0.1s to ensure smooth gameplay and visuals. 
### MQTT Packet Format
MQTT header (includes connection info, client ID, QoS level), followed by JSON string payload. The JSON string contains game-related data: [{screen type: (0 or 1)}, {player location: (x, y)}, {enemy locations: ((x1, y1), (x2, y2), …)}, {shot locations: ((x1, y1, d1 (direction)), (x2, y2, d2), …)}, {score: #}, {lives: #}]
## HTTPS
HTTPS requests will be used by the base node to communicate with the TagoIO dashboard. The data sent will be the statistics from the game including: 
* Total distance moved
* Average velocity
* Current position
* Number of lives
* Number of shots fired
* Game state (paused/playing)
### HTTPS Request Format
HTTP header (includes content type, authorization token), followed by the JSON payload. The JSON string contains game-related data such as: [{variable: “distance”, value: #, unit: ”m”, time: “<timestamp>”}, {variable: “velocity”, value: #, unit: ”m/s”, time: “<timestamp>”}, {variable: “player_x”, value: #, unit: ”m”, time: “<timestamp>”}, {variable: “player_y”, value: #, unit: ”m”, time: “<timestamp>”},  {variable: “score”, value: #, unit: ”points”, time: “<timestamp>”}, {variable: “lives”, value: #, unit: ”lives”, time: “<timestamp>”}, {variable: “shots fired”, value: #, unit: ”shots”, time: “<timestamp>”}, {variable: “game status”, value: on/off, unit: ””, time: “<timestamp>”}]
## Message Protocol Diagram
![image](https://github.com/user-attachments/assets/b671766f-cf04-4308-baf6-849d35162d73)

# Algorithms
## Bounding Box Filter
A bounding box filter will be implemented on each of the tracking nodes to filter radar signals from outside of the predefined rectangle area. Essentially, the filter ensures movement detected by the radar outside the grid is ignored. 
## Least Squares
The least squares algorithm will be used to combine the three sets of a radar data into a 2D localised estimate of the current position of the user action node. Locational radar data (x and y values) will be used from each node to make the minimal error estimation, reducing noise and finding a best fit. 
## Kalman Filter
A Kalman filter will be used as data fusion with the least squares approximation as well as the location data of the ultrasonic sensors. This will ensure the most accurate estimation of location. 