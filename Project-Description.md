# Description and Scenario
The goal of Kaos-Blue is to develop an interactive game based around tracking the real-time movements of a player physically moving in a grid. The game will function similar to Galaga, a space shooter where the player moves around, shooting upwards against rows of spaceships shooting down at the player. The goal of the game is to destroy as many enemy ships as possible to gain points, whilst also avoiding being destroyed yourself and losing all of your lives. 

To achieve this functionality, a grid will be created using three tracking nodes, an NRF52840 and two B-L475E_IOT boards. These boards will be connected to a singular AWR1843 mmWave boost radar, as well as one ultrasonic sensor each, aligned in a triangle. The player will hold two devies, a user action node (Thingy52) and a display node (M5Core2) which have the following roles. 
* User Action Node: Using an accelerometer, the Thingy52 will be used for the shoorting motion, using the rotation or tilt of the device to trigger shots from the player's spaceship. The button on the Thingy52 will be used for starting and stopping the game, as well as returning to the main screen. The life count (out of three) will be displayed using the device's RGB LED. The RGB will be green for three lives, yellow for two lives, and red for one life. 
* Display Node: The M5CORE2 will display the graphical interface showing player and enemy locations and attacks, lives remaining, and the current score. The screen will update with new game information in real time. 
A speaker connected to the base node will be acting as an actuator for the project, conveying relevant sound effects for losing a life, firing a shot, destroying an enemy spaceship, and starting/stopping the game. A dashboard will be used to monitor statistics of the player, such as: tracking the total distance moved, average velocity, number of shots fired as well as the current position, score and number of lives. 
* Total distance moved
* Average velocity
* Number of shots fired
* Current position
* Current score
* Number of lives
* Game state, paused/playing