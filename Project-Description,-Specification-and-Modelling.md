# Doorbell Camera
## Introduction

Embedded systems are microcontroller-based systems dedicated specifically to a particular application. In other words, these systems perform only one task at a time and have limited resources. They are widely used in various fields, from industries to people's everyday lives. Thanks to technological advancements and cost reduction, it is possible to develop increasingly complex and efficient systems with lower power consumption.

The project presented in this report aims to develop a surveillance system where a camera is installed at the door of a house or apartment. This system consists of a camera that is activated whenever someone presses the doorbell or when any movement is detected near the door. The captured images are recorded in stop-motion format, i.e., with multiple photos instead of a video, to save storage space. The system user can access all the images through a smartphone app. The implemented solution utilizes hardware subsystems: Arduino, Raspberry Pi, and Android, which communicate with each other to achieve the project's objectives.

## Requirements

This section describes the functional and non-functional requirements proposed for the correct and expected operation of the surveillance system.

### Functional requirements:

* The camera must be automatically activated when motion is detected or when the doorbell is pressed.

* There should be a red indicator light to indicate that the camera is recording.

* The images should be recorded in stop-motion format to save storage space.

* The user should be notified on the smartphone when the doorbell is pressed.

* The user should be able to request a live video stream.

* The user should be able to view and delete the stored stop-motion recordings on the camera.

* The system should stop recording after 5 minutes of inactivity.

### Non-functional requirements:

* The presence detection at the door should take less than 3 seconds.

* The recording should start within 3 seconds after motion detection or doorbell press.

* The request for video streaming from the smartphone should have a delay of less than 10 seconds.

* Presence should be detected at a minimum distance of 50 cm.

* The system should be user-friendly and easy to install for non-technical users.

* The camera should be reliable and weather-resistant.

* The system should be secure and protect the recordings from unauthorized access.

* The camera and recording system should consume minimal energy.

## Architecture

The system architecture consists of the following hardware subsystems: Arduino, Raspberry Pi, and Android, which communicate with each other to achieve the project's objectives.

The Raspberry Pi acts as the central server of the system. It stores, deletes, and loads the recordings on an SD card, sends real-time video and other notifications to the Android application, initiates/stops recording, and connects to Arduino through a USB cable to receive signals from the motion sensor or interactions with the doorbell.

The Arduino is responsible for processing the signals received from the motion sensor and the doorbell module. It activates the LED whenever it receives a signal from either of the two sensors.

The smartphone runs the Android application, which allows the user to manage the recordings, view or delete videos, and display the images captured by the camera in real-time.

### Hardware Architecture

![image3](https://github.com/Francisco261199/SE-2023/assets/71708647/42e564c4-7674-4c37-8569-0e51c4477aec)

### Software Architecture

![image1](https://github.com/Francisco261199/SE-2023/assets/71708647/1c0d4349-cd03-4052-b412-0c547f40813c)

### Finite-State Machine

![image8](https://github.com/Francisco261199/SE-2023/assets/71708647/667a4eca-9ab4-4653-9e1a-6fa426862d98)
