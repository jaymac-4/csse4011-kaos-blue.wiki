# Kaos-Blue CSSE4011 
## Project Overview
Extending practical 3, team Kaos-Blue will create a Galaga style game, where the user controls the game with physical movement in a grid. 
## Wiki Summary
The wiki holds the following pages:
1.  Project Description
2.  System Overview
3.  DIKW Pyramid
4.  Key Performance Indicators
## Team Members
### Michael Begg – 47423882
Michael is responsible for processing the tracking node data and building the core game logic, as well as developing the user action node. This includes gathering all relevant data for the MQTT messages to the display node and the HTTPS updates to the TagoIO dashboard. This will involve applying data fusion techniques, including Kalman filtering and least squares, to refine the tracking data. The user action node will detect tilt and button presses, display the remaining lives through a colour indicator, and send/receive this info via Bluetooth to/from the base node.

### Thomas Butler – 47427844 
Thomas is responsible for developing the tracker nodes that will track the player and report the recorded position. This includes the radar and ultrasonic sensors, then sending this data over existing Bluetooth protocols. The AWR1843 mmWave boost radar is an unknown device and will need to be developed and integrated. MQTT from base to display board and the MQTT protocol will also be developed and implemented separate to the tracker nodes.

### Jayden Mackenzie - 47450301
Jayden is responsible for the graphics and sound effects of the game. This will be achieved with the M5Core2, utilising the onboard ILI9342C screen with the LVGL library for the graphics and the NS4168 speaker for the sound effects. Jayden will also work as an assistant to the game functionality, create the poster for the final project, and maintain this wiki. 

# GANTT Chart
![image](https://github.com/user-attachments/assets/9d8ac3aa-99a6-4f4a-8fc9-8b5b4dccc48d)