# Overview

The project, titled "Speed Limit Assist," is focused on developing a prototype system to help drivers maintain appropriate speeds on highways. It will utilize a forward-facing camera connected (over a custom camera driver) to a Raspberry Pi (acting as a server) to capture frame data, which is then transmitted to another Raspberry Pi (the client) via G-streamer. This client Raspberry Pi will use OpenCV libraries for feature extraction. If the speed limit is exceeded, it will display a warning message, including the speed limit, through a custom I2C driver. Additionally, the client monitors the vehicle's speed and can assume control of the vehicle's acceleration to adhere to the speed limit. Control is returned to the driver when they press a designated button.

# Block Diagram

![](https://github.com/cu-ecen-aeld/final-project-Suhas-Reddy-S/blob/main/FinalPojectBlockDiagram.jpeg)

# Motivation

The motivation for this project is driven by our interest to delve into Advanced Driver Assistance Systems (ADAS) that prioritize the safety of drivers and passengers, with a particular focus on utilizing Embedded Linux. It offers a valuable chance to acquire knowledge and skills in developing Buildroot modules for custom drivers for the camera module and I2C display, as well as for socket server and client communication.

# Goals

* Build custom images for Raspberry Pi 3 model B using Buildroot target build system.
* Develop custom driver to interface camera with Raspberry Pi 3 model B to acquire data frames.
* Setup G-streamer for streaming video feed from server to client.
* Develop a socket server client application to establish communication between the server and client raspberry Pis.
* Utilize OpenCv on Client Raspberry Pi for feature extraction and detection speed limit from the sign board.
* Develop custom I2C driver to interface the display for warning signal. 
* Interfacing buzzer, button, and motor with client Raspberry pi using GPIO.

# Stretched Goal

* Use Yocto to Build image for Client Raspberry Pi

# Target Build System

* Buildroot

# Hardware Platform

### Components to be used
* 2 x Raspberry Pi 3 model B for server and client.
* Hue USB camera from E-store
* I2C display
* DC motor
* Buzzer
* Button

# Open Source Projects

* [Buildroot - BusyBox](https://git.busybox.net/buildroot/?h=2022.02.x)
* [G-Streamer](https://github.com/buildroot/buildroot/tree/2022.02.x/package/gstreamer1)
* [Cameradriver](https://www.linuxtv.org/downloads/legacy/video4linux/v4l2dwgNew.html)
* [OpenCv](https://github.com/opencv/opencv)
* [I2Cdriver](https://www.kernel.org/doc/html/latest/i2c/writing-clients.html)

# Previously Discussed Content

* Buildroot Bringup
* Socket server application
* Linux Device Driver

# New Content

* Building custom image for Raspberry Pi using Buildroot.
* G-streamer
* Custom I2C driver
* Custom Camera driver
* Implementing Client
* GPIO for Buzzer, Button and Motor

# Shared Material

* Hue Camera borrowed from E-store for RTES ECEN 5623

# Source Code Organization

* [Server](https://github.com/cu-ecen-aeld/final-project-krishnasuhagiya29)
* [Client](https://github.com/cu-ecen-aeld/final-project-Suhas-Reddy-S)
* [Driver](https://github.com/krishnasuhagiya29/final-project-assignment-krishna-suhas)

# Group Overview

* Project will be done by group of 2

## Team project members

* Krishna Suhagiya
- Server Raspberry Pi 3B Bring-up.
- Interfacing Camera.
- Set-Up G-Streamer sever.
- OpenCv application for feature extraction.

* Suhas Srinivasa Reddy
- Client Raspberry Pi 3B Bring-up.
- Interfacing OLED diaplay via I2C.
- Interfacing motor, button and buzzer.
- Application to control motor speed, buzzer output. 

# Schedule Page

[Project Schedule](https://github.com/users/krishnasuhagiya29/projects/1/views/1)
