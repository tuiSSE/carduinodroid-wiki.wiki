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



###Drive

###Settings

###Screensaver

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

The serial service trys to connect via a serial connection to the Arduino. There are two possibilities to connect: USB and bluetooth. Since the process of a serial connection is not dependent on the type of serial, an abstract class `SerialConnection` implements the general setup of the connection. The derived classes `SerialBluetooth` and `SerialUsb` implenent the stack specifics `find()`, `connect()`, `send()`, `receive()` and `close()`.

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

###CarduinoDroidFrameHandler

##Utilities

<p align="center">
<a href="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/utilities.png">
   <img src="https://raw.githubusercontent.com/tuiSSE/carduinodroid-wiki/master/classdiagram/utilities.png">
</a>
</p>