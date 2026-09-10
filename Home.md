Welcome to the aeld-final-project wiki!
Overview

The goal of this project is to build an embedded Linux edge gateway for an Intelligent Transport System (ITS). The system will simulate a Cellular V2X (Vehicle-to-Everything) communication node. It will read simulated hardware sensor data (e.g., vehicle speed, traffic density) via a custom Linux kernel character driver, serialize this telemetry data, and securely transmit it over a simulated telecommunications network to a central broker using MQTT (Message Queuing Telemetry Transport) and TCP/IP sockets.

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/bc738886-2ad7-4e65-b9cd-0cc319c75fbc" />

Target Build System

The Yocto Project (Poky)
Hardware Platform

QEMU Emulator (qemux86-64).
I plan to source the hardware (virtual emulator) myself. No physical boards need to be borrowed from the department.
Open Source Projects Used

    Mosquitto (Eclipse): An open-source message broker that implements the MQTT protocol. Used to simulate the messaging backbone. [Reference Link](https://mosquitto.org/)

    cJSON: A lightweight JSON parser in C to format the sensor data for network transmission. [Reference Link](https://github.com/DaveGamble/cJSON)

Previously Discussed Content

    Yocto Build System (Assignment 6): Creating a custom meta-layer (meta-its-gateway) and writing BitBake recipes to compile out-of-tree modules and applications.

    Kernel Character Drivers (Assignments 8/9): A custom kernel module implementation mirroring aesdchar, utilizing circular buffers, ioctl, and llseek.

    Multithreaded Network Servers (Assignments 4/5): POSIX threads, socket programming, and Mutexes to handle concurrent network connections and data processing.

New Content

    Integrating a third-party IoT/Telecommunication messaging protocol broker (MQTT/Mosquitto) directly into a Yocto image build.

    Writing a C-based MQTT client application that acts as a bridge between kernel-space hardware data and an external network broker.

    JSON serialization of low-level C structs for standard network transmission.

Shared Material

N/A
Source Code Organization

    Main Submission Repository (Documentation/Wiki) will be hosted at: https://github.com/scaryhound/aeld-final-project

    Yocto Meta-Layer (meta-its-gateway) will be hosted in a repository at: (https://github.com/scaryhound/meta-its-gateway)

    Application and Driver code will be hosted in a repository at: https://github.com/scaryhound/its-sensor-driver

Sprint update: Completed core Yocto build, kernel module integration, and verified MQTT daemon functionality.
