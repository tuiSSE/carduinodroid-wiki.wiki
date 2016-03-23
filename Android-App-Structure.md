Version 2.0 of the android app is structured as shown in the following class diagram.

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/tuisse.carduinodroid_android.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/tuisse.carduinodroid_android_preview.png">
</a>
</p>

 The app can be divided into several parts:
* [Activities](#activities)
 * [Status](#status)
 * [Drive](#drive)
 * [Settings](#settings)
 * [Screensaver](#screensaver)
* [Services](#services)
 * [Watchdog](#watchdog)
 * [Serial](#serial)
 * [Ip](#ip)
 * [Camera](#camera)
* [data](#data)
 * [DataHandler](#datahandler)
 * [Carduino](#carduino)
 * [SerialFrameHandler](#serialframehandler)
 * [CarduinoDroid](#carduinodroid)
 * [IpFrameHandler](#ipframehandler)
* [Utilities](#utilities)

##Activities

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/activities.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/activities_preview.png">
</a>
</p>

The application has four activites. The activities provide a feasable user interface to the controller of the carduinodroid system. The main activities are the [Status](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#status) and [Drive](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#drive) activities. The [Settings](#settings) activity provides a main relay to do settings  and the [Screensaver](#screensaver) activity displays the carduinodroid logo for demonstration purposes.

###Status

The status activity is the first activity the user sees after opening the app. It consists of a app-bar with buttons to open the [Settings](#settings) activity and an exit button to close the app. On the main frame the user can see the current mode setup with icons and a further description. The user can edit some frequently used setup features like the LAN adress or can get to the standard bluetooth menu. All icons and buttons are just diaplayed, if needed for the current mode.

###Drive

The drive activity is the main control activity. Here every user input is gathered and sent to the [data](#data) structure of the app. If the app is run as transceiver, the drive activity displays all information but the user can not control the car.

###Settings

The settings activity is separated into several frames. A menu frame relays to the general settings frame and the serial settings frame. All setting items have a description based on the actual setting.

###Screensaver

The sceeensaver activity has an image as a display element and a `CommunicationStatusChangeListener` which colors the image red for an error or yellow on a connection attemt. The image is white, if the communication status is normal. The screensaver closes if a touch event happens to the ui.

##Services

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/services.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/services_preview.png">
</a>
</p>

Android services are background tasks without any user interface. The carduinodroid system heavily depends on those tasks regarding system stability and providing a constant message stream to other carduinodroid components.

###Watchdog

The watchdog service is the only instance which starts and stopps other services. It checks the other services on faulty states and stops or restarts them if neccesary. The watchdog service itself is started when the [status](#status) activity is restarted. It is only stopped if the user wants to edit the settings via the [settings](#settings) activity or a special close and exit the app button is pressed. If the watchdog service is stopped it makes shure, all other services are stopped, too. The watchdog service also sets the communication status of the carduinodroid system. This status is derived from all other states and shows the general status of the system.

###Serial

The serial service trys to connect via a serial connection to the Arduino. There are two possibilities to connect: USB and bluetooth. Since the process of a serial connection is not dependent on the type of serial, an abstract class `SerialConnection` implements the general setup of the connection. The derived classes `SerialBluetooth` and `SerialUsb` implenent the stack specifics `find()`, `connect()`, `send()`, `receive()` and `close()`. The serial service has at any time only one instance of eigther bluetooth or usb. The serial service has two threads, one `SerialSendThread` and a `SerialReceiveThread`. They call the `send()` and `receive()` functions of the instanciated `SerialConnection` class. 

###Ip

The Central part for the whole data communication and transmission is represented by this Class. All the Sockets, SocketServer and Connections are build up here. After they are established Threads will held the Connections and manage the data sending and receiving with the disconnection.

[Working with the JSON and IP Connection](https://github.com/tuiSSE/carduinodroid-wiki/wiki/IP-Protocol-(JSON))

###Camera

An important part of the CarduinoDroid Application is the background usage of the camera to create a picture stream (some kind of MJPEG stream) because it has the smallest possible delay. The Camera service will instantiate the CameraControl if a Start Command is send and there is no object. 

[Working with the Android Camera](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Working-with-the-Android-Camera)

##data

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/data.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/data_preview.png">
</a>
</p>

The database of the whole app is encapsuled into a separate class, so every part of the application has the same datastructure. All functions are labled `syncronized` to allow multitreading which is needed. The data packet has a guard class `DataHandler` which hold all other classes and grants access depending on the application mode. The FrameHandlers `SerialFrameHandler` and `IpFrameHandler` are able to generate serial or JSON frames from the data provided by the data classes `CarduinoDroid` and `Carduino` and in the opposite direction.

###DataHandler

The `DataHandler` is the main class of the `data` packet. This class structures all the other classes and main app settings. It is instanciated once on creation directly in the CarduinodroidApplication. The `ControlMode`, one of the most central states of the app is located in `DataHandler`. If the `ControlMode` changes, the [CarduinodDroid](#CarduinoDroid) and [Carduino](#Carduino) structures are resetted properly.

###Carduino

This class holds just the actual state of the Arduino data of the carduinodroid system. All data sent and received from an Arduino are held here. Getters and Setters check the proper usage and range of the variables. Also the serial status variable is instanciated here. Several enums code the states.

###SerialFrameHandler

In this class the serial protocol assembly and disassembly process is done. The public functions are called by the SerialConnection class functions `send()` and `receive()`. The serial frames are compliant to the [serial protocol](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Serial-Protocol)

###CarduinoDroid

Here is all ip data stored including the `IpState` and other information. All data which is transferred from/to a transceiver android to a desktop application or remote control android is strored. Several enums code the states.

###IpFrameHandler

This Class is used for the preparation of all the transmission data between remote and
transceiver. One part contains the Creation of a certain transmission protocol based on JSON.
Both sides need to use the same type of JSON and to check this factor a Header is introduced in
all of the packages. The Header contains of version, data mask and the status of the data socket. The objects must be compliant to the [JSON protocol](https://github.com/tuiSSE/carduinodroid-wiki/wiki/IP-Protocol-(JSON)).

##Utilities

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/utilities.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/utilities_preview.png">
</a>
</p>

Global constants and utility functionality is loacated here. The constants interface is grouped into several other interfaces which all defines global app settings like the intent strings or delay times.
