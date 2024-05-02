# Overview

This page provide's an overview of Tommy Ramirez's contribution to the AESD Final Project: IoT Sensor Data Monitoring and Visualization System

# Video Outline
[Demo Video](https://drive.google.com/file/d/1bXtGRX7xLZMXPtIuwq4p4ZW6mePI8F9w/view?usp=sharing)

The video demonstrates:
* Setup of i2c driver (issues present in running code)
* Connection between raspberry pi database and local terminal using aesdsocket
* Show updating UI representation of Database with dummy data

## Challenges
My most difficult challenge when implementing this project were:
* Challenge 1: Time management due to other classes.
* Challenge 2: Testing i2c required a long process from making the code change to uploading the code to building on buildroot to flashing the image on the sd card (made aware of better method from Dan Walkes).
* Challenge 3: Not understanding how to fix connection error that occurred after the demo with no software or hardware changes. 

## Lessons Learned
The most important topics I learned from this project were:
* Lesson 1: i2c driver implementation and validation/troubleshooting with buildroot
* Lesson 2: operating buildroot on a Raspberry Pi
* Lesson 3: More time needs to be dedicated toward integration with better communication on how
