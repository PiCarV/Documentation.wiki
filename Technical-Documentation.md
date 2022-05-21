This is complex documentation made for people who need to modify or update low level parts of the project. Or for people who are interested in learning how all the components work together.

# Pi Car V Software

The repository containing the software for the Pi Car can be found [here](https://github.com/PiCarV/Car-Software)

## Methodology 
Previous versions of the Pi Car software handled all processing onboard. This had some advantages such as low latency however it was limited by the slow processing power and lack of RAM of the Raspberry Pi. Another problem with the previous software was that it needed to be connected to a WiFi network which can cause problems with universities secure WiFi. This new software sets out to solve the 2 former problems.

## Architecture  
The new software that runs on the Raspberry Pi has 4 fundamental services that work together to get full functionality of the Pi Car these are.

- The Socket Server
- The Driver
- The Hotspot Service
- The Mjpeg-Streamer
 
### Socket Server
This Program written in TypeScript communicates using WebSockets on port 3000. When a command is sent to the Pi Car the Server broadcasts the command to the Driver and also sends back the command so we can listen in and record data from the PiCar

## Driver
Written in Python this interfaces with the Servo Motors and H-Bridge to control the car. It receives commands by listening to the Socket Server.

# Communicating with the Car

