<p align="center">
<img src="https://cloud.githubusercontent.com/assets/10614944/11817079/99dd02b2-a353-11e5-8dbd-966e3dca239e.jpg" width="500px" />
</p>

##### Table of Contents  
* [Overview](#overview)  
* [Key Features](#key-features)
* [Getting Started](#getting-started)
* [Development Team](#development-team)
* [Learn more about CarDuinoDroid](#learn-more-about-carduinodroid)
  
# Overview
Carduinodroid is a first-person-view-vehicle developed as part of a project at Ilmenau University of Technology. The car can be controlled like a computer game from the cockpit view by using our software. This is possible due to the combination of a standard RC car, an Arduino-microcontroller-board and an Android-smartphone.

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/IntroImage.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/IntroImage.png">
</a>
</p>

# Key Features
* The central part of this project is the use of a customary RC car with an android mobile phone as a substitute for an expensive drone
* The control of the hardware is simplified via an Arduino module. For the control of the drive motors, a circuit board is used, but this project already provides the fundamental concepts and plans.
* The Control center of the drone is made of household objects and the Android versio should be higher then 4.1. A prefabricated Android application allows via 3 different modes (Remote, Transceiver and Direct) a full access to the hardware of the mobile phone and the RC cars.
* The remote control can be done via the provided Android (Remote) or another desktop application. 

[>> Read more](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Overview) 

# Getting Started

The team of the Ilmenau University of Technology provides a basic set of software to all interested users. With an android phone (Version >4.1), your own RC car and our guide to create a motor controller, you will be ready in a short time to drive around. 

### First Step

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/Applikationen.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/Applikationen.png">
</a>
</p>
<br>

Decide if you want to control the RC car via 2 android phones only or if you want to use your computer as a remote station. 
* [>> Android Application](https://github.com/tuiSSE/carduinodroid-android)
* [>> Desktop Application](https://github.com/tuiSSE/carduinodroid-desktop)

### Second Step

<p align="center">
<a href="https://cloud.githubusercontent.com/assets/10614973/7119970/0d38e886-e20a-11e4-9241-7d737b199c34.jpg">
   <img src="https://cloud.githubusercontent.com/assets/10614944/11425860/57e56b6a-9458-11e5-9808-4ffaa26d4a55.jpg">
</a>
</p>
<br>
Create with our guide a board for motor controlling and connect this with an Arduino Uno. Finally our software only needs to be uploaded on the Arduino.

* [Arduino Software](https://github.com/tuiSSE/carduinodroid-arduino)
* [Motor Controller Board](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Additional-Hardware)

### Third Step

Connect an Android phone via USB or Bluetooth to the Arduino and decide either to use another android phone or our desktop application to control the drone. (Direct Connection via Bluetooth is possible as well) 

### Fourth Step

Have Fun like this one out of france: 

<p align="center">
[![](https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/VimeoVideo.png)](https://vimeo.com/67519531)
</a>

<script src="http://vjs.zencdn.net/4.0/video.js"></script>

<video id="pelican-installation" class="video-js vjs-default-skin" controls
preload="auto" width="683" height="384" poster="/static/screencasts/pelican-installation.png"
data-setup="{}">
<source src="/static/screencasts/pelican-installation.mp4" type='video/mp4'>
</video>

# Development Team

CarDuinoDroid was initially created by a software project of the [Systems and Software Engineering Group](https://www.tu-ilmenau.de/en/systems-and-software-engineering-group/) at the Ilmenau University of Technology in 2012. For many years, more student projects have enhanced the ability of these drone. After 2015 the complete software of the drone was renewed to ease interested users entering an own development.

# Learn more about CarDuinoDroid

Any deeper understanding questions we will try to answer with the following links. If you both like our project and have a lot of fun with it, so you can start your own work on it!

* [Start with the electrical part](https://github.com/tuiSSE/carduinodroid-wiki/wiki/How-to-start...)
* [Create your own hardware](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Additional-Hardware)
* [Start with the software development](https://github.com/tuiSSE/carduinodroid-wiki/wiki/How-to-edit...)
* [Understand the Android Application Structure](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure)
* [Serial Protocol for USB and Bluetooth](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Serial-Protocol)
* [IP Protocol based on JSON](https://github.com/tuiSSE/carduinodroid-wiki/wiki/IP-Protocol-(JSON))
* [Android Camera in the Background](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Working-with-the-Android-Camera)