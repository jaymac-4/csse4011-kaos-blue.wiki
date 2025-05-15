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