Version 2.0 of the android app is structured as shown in the following class diagram.

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/tuisse.carduinodroid_android.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/tuisse.carduinodroid_android.png">
</a>
</p>

 The app can be divided into several parts:
* [Activities](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#activities)
 * [Status](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#status)
 * [Drive](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#drive)
 * [Settings](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#settings)
 * [Screensaver](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#screensaver)
* [Services](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#services)
 * [Watchdog](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#watchdog)
 * [Serial](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#serial)
 * [Ip](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#ip)
 * [Camera](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#camera)
* [data](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#data)
 * [DataHandler](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#datahandler)
 * [Carduino](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#carduino)
 * [CarduinoFrameHandler](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#carduinoframehandler)
 * [CarduinoDroid](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#carduinodroid)
 * [CarduinoDroidFrameHandler](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#carduinodroidframehandler)
* [Utilities](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#utilities)

##Activities

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/activities.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/activities.png">
</a>
</p>

The application has four activites. The activities provide a feasable user interface to the controller of the carduinodroid system. The main activities are the [Status](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#status) and [Drive](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#drive) activities. The [Settings](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#settings) activity provides a main relay to do settings  and the [Screensaver](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#screensaver) activity displays the carduinodroid logo for demonstration purposes.

###Status

The status activity is the first activity the user sees after opening the app. It consists of a app-bar with buttons to open the [Settings](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#settings) activity and an exit button to close the app. On the main frame the user can see the current mode setup with icons and a further description. The user can edit some frequently used setup features like the LAN adress or can get to the standard bluetooth menu. All icons and buttons are just diaplayed, if needed for the current mode.

###Drive

The drive activity is the main control activity. Here every user input is gathered and sent to the [data](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#data) structure of the app. If the app is run as transceiver, the drive activity displays all information but the user can not control the car.

###Settings

The settings activity is separated into several frames. A menu frame relays to the general settings frame and the serial settings frame. All setting items have a description based on the actual setting.

###Screensaver

The sceeensaver activity has an image as a display element and a `CommunicationStatusChangeListener` which colors the image red for an error or yellow on a connection attemt. The image is white, if the communication status is normal. The screensaver closes if a touch event happens to the ui.

##Services

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/services.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/services.png">
</a>
</p>

Android services are background tasks without any user interface. The carduinodroid system heavily depends on those tasks regarding system stability and providing a constant message stream to other carduinodroid components.

###Watchdog

The watchdog service is the only instance which starts and stopps other services. It checks the other services on faulty states and stops or restarts them if neccesary. The watchdog service itself is started when the [status](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#status) activity is restarted. It is only stopped if the user wants to edit the settings via the [settings](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android-App-Structure#settings) activity or a special close and exit the app button is pressed. If the watchdog service is stopped it makes shure, all other services are stopped, too. The watchdog service also sets the communication status of the carduinodroid system. This status is derived from all other states and shows the general status of the system.

###Serial

The serial service trys to connect via a serial connection to the Arduino. There are two possibilities to connect: USB and bluetooth. Since the process of a serial connection is not dependent on the type of serial, an abstract class `SerialConnection` implements the general setup of the connection. The derived classes `SerialBluetooth` and `SerialUsb` implenent the stack specifics `find()`, `connect()`, `send()`, `receive()` and `close()`. The serial service has at any time only one instance of eigther bluetooth or usb. The serial service has two threads, one `SerialSendThread` and a `SerialReceiveThread`. They call the `send()` and `receive()` functions of the instanciated `SerialConnection` class. 

###Ip

###Camera

##data

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/data.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/data.png">
</a>
</p>

###DataHandler

###CarduinoFrameHandler

###CarduinoDroid

Here are 

###CarduinoDroidFrameHandler

##Utilities

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/utilities.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/utilities.png">
</a>
</p>