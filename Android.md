With Version 2.0 of the carduinodroid-android application the user has more possibilities to control and steer the carduinodroid-car. The App is generally devided in three modes:

App Modes:
* [Direct Mode](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android#direct-mode)
* [Transceiver Mode](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android#transceiver-mode)
* [Remote Control Mode](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android#remote-control-mode)

###Direct Mode

In this mode you directly access the car via bluetooth. You can steer, drive and see all Arduino sensors and actors. The range is limited by bluetooth and you do not have the camera and other features provided by an android mobile attached to the carduino. Once the serial connection is established, you can drive the carduino and monitor all Arduino data.

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/AndroidApplication/Screenshot_direct%5B1%5D.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/AndroidApplication/Screenshot_direct%5B1%5D.png" height=500>
</a>
</p>

###Transceiver Mode

If the app is in transceiver mode, the android phone should be attached on the carduino. It is possible to connect to the Arduino either via USB cable with an adapter or via bluetooth. Both connections at the same time are not available. Once the serial connection is established, the transceiver mode phone can monitor all Arduino data. It is not possible to drive a carduino device with a mobile in transceiver mode. On the other side camera pictures are recorded. A mobile in remote control or by the desktop application you can drive the carduino and monitor its gathered data.

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/AndroidApplication/Screenshot_Transceiver.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/AndroidApplication/Screenshot_Transceiver.png" height=500>
</a>
</p>

###Remote Control Mode

This mode is an equivalent to the desktop application. In this mode you can connect via WLAN to a mobile in transceiver mode. All information from the transceiver mode mobile are gathered and you can drive the carduino in this mode. This device will not set up a serial connection.

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/AndroidApplication/Screenshot_remote_control%5B1%5D.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/AndroidApplication/Screenshot_remote_control%5B1%5D.png" height=500>
</a>
</p>

###Drive Activity

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/AndroidApplication/Screenshot_drive_with_description.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/AndroidApplication/Screenshot_drive_with_description.png" height=500>
</a>
</p>

###Tested devices

Carduinodroid was tested with the following devices:
* Samsung Galaxy S2
* Samsung Galaxy S6
* Google Nexus 5
* Sony xperia Z5 compact


[>> How to start...](https://github.com/tuiSSE/carduinodroid-wiki/wiki/How-to-start...#3-android-app)<br>
[>> How to edit...](https://github.com/tuiSSE/carduinodroid-wiki/wiki/How-to-edit...#2-android-app)