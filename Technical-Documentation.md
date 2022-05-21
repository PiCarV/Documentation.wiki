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
 
The Diagram below shows how these components work together.
![Block Diagram](https://github.com/PiCarV/Documentation/blob/main/Images/Overview.png)

### Socket Server
This Program written in TypeScript communicates using WebSockets on port 3000. When a command is sent to the Pi Car the Server broadcasts the command to the Driver and also sends back the command so we can listen in and record data from the PiCar

### Driver
Written in Python this interfaces with the Servo Motors and H-Bridge to control the car. It receives commands by listening to the Socket Server.

### Hotspot Service
This program written in Python is responsible for creating a hotspot and runs every time the Raspberry Pi is started. When the Pi boots up the first thing the program does is stop the HostAPD. HostAPD is used for creating hotspots on the Raspberry Pi. Next the program sets the WiFi Country Code as this needs to be set for the WiFi to start. Then the code grabs the raspberry Pi's mac address and takes the last 6 characters. Then we write a new HostAPD configuration file with a custom SSID using the mac Address to generate a random but consistent name so that people can distinguish multiple Pi Cars. Finally we start the HostAPD service so the hotspot can be created.

### Mjpeg-Streamer
The Mjpeg Streamer is a program you can find [here](https://github.com/pikvm/ustreamer). The raspberry pi simply starts this every time it boots up.

# Setting Up The Raspberry Pi
To setup the Raspberry Pi's perfectly every time we create a custom Image that can be burnt onto an SD Card. This is accomplished through running a python script called `setup.py` in the Car Software repository. This script creates 2 docker containers one contains a Raspberry Pi emulator that gets configured using a software called Ansible. This runs what are known as playbooks. A playbook is just a list of commands that are executed one after another until the raspberry pi is setup. Finally the Ansible script converts the Raspberry Pi emulator into a bootable raspberry Pi image.

