<!--Hier erfahren Sie, wie Sie Ihren eigenen CarduinoDroid bauen und in Betrieb nehmen. Bevor Sie damit beginnen sollten Sie sicher stellen, dass Sie die [Voraussetzungen](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Voraussetzungen) erfüllen. -->

This page shows you how to build your own carduinodroid and put it into operation. Before starting make sure to fulfill the given [requirements](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Requirements).

### 1. Electrical setup

<!--Beginnen sollten Sie mit dem elektrischen Aufbau des CarduinoDroid. Hierfür benötigen Sie ein Modellfahrzeug Ihrer Wahl (siehe Spezifikationen: [Modellfahrzeug](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Car)), einen Arduino Uno, zwei ([HC-SR04 Ultraschall-Module](http://www.amazon.de/Ultraschall-HC-SR04-Abstand-Messung-Wandler/dp/B00BIZQWYE))) und die spezielle Zusatzhardware.-->

The electrical setup of the carduinodroid should be the start. For this you need a model car of your choice (see specifications: [Car](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Car)), a Arduino Uno, two
([HC-SR04 Ultrasonic-Modules](http://www.amazon.de/Ultraschall-HC-SR04-Abstand-Messung-Wandler/dp/B00BIZQWYE))) and the [[additional hardware|Additional-Hardware]].

<!--Die Platinen der Zusatzhardware wurden mit CadSoft EAGLE entworfen. <br>
Die neueste Version der Software finden Sie hier: [Eagle Download-Page](http://www.cadsoft.de/download-eagle/).
<br>
Außerdem können Sie hier ein Tutorial zum Umgang mit Eagle finden: [Eagle-Tutorial](http://www.cadsoft.de/fileadmin/journalist/Documents/tutorial_7.1_de.pdf).-->
The boards of the additional hardware were designed using CadSoft EAGLE. <br>
You can find the newest version of the software here: [Eagle Download-Page](http://www.cadsoft.de/download-eagle/).

<!--Die Platinen können Sie zum Beispiel durch einen Leiterplattenhersteller (z.B. [PCB-Pool](https://www.pcb-pool.com/) ) fertigen lassen. Welche Angabe dort gemacht werden müssen, hängt vom Anbieter ab. Im Allgemeinen benötigen die Hersteller aber in jedem Fall die .brd-Datei des Projekts.-->
You can have the boards produced by a PCB-manufacturer (e.g. [PCB-Pool](https://www.pcb-pool.com/) ). Which information they need depends on the manufacturer but in either case you will need the .brd-file.

<!--In diesem Fall werden die folgenden Dateien benötigt:-->
These are the files you need:
* Motorsteuerung.brd    [>>CarduinoDroid-Hardware: Motorsteuerung (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Motorsteuerung)
* Lichtplatine.brd   [>>CarduinoDroid-Hardware: Lichtplatine (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Lichtplatine)
* LEDs.brd   [>>CarduinoDroid-Hardware: LEDs (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/LEDs)
* BatteryManagement.brd [>>CarduinoDroid-Hardware: BatteryManagement (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Battery_Management)

<!--Alternativ können anhand der vorhandenen Schaltpläne auch Platinen per Hand erstellt werden.-->
Instead you can create the boards yourself based on the circuit diagrams.
For this, may take a look at the following table about the Arduino-Pin-Mapping.


|Arduino-Pin |Eagle-Pin |Description               |Connected to|
|------------|----------|--------------------------|------------|
|D2          |D0-7 3    |Direction-Input A2 and B2 |IC1 Input2; IC1 Input3|
|D3~         |D0-7 4    |Enable motor              |IC1 EnableA; IC1 Enable B|
|D4          |D0-7 5    |Trigger US-Sensor1        |USSENSOR1 3|
|D5~         |D0-7 6    |Servo signal              |SERVO 3|
|D6~         |D0-7 7    |Trigger US-Sensor2        |USSENSOR2 3|
|D7          |D0-7 8    |Echo US-Sensor 1          |USSENSOR1 4|
|D8          |D8-13 1   |Echo US-Sensor 2          |USSENSOR2 4|
|D9(~)       |D8-13 2   |Direction-Input A1 and B1 |IC1 Input1; IC1 Input4|
|D10(~)      |D8-13 3   |LED red                   |LEDs 1|
|D11~        |D8-13 4   |Enable lights             |LIGHT3|
|D12         |D8-13 5   |LED green                 |LEDs 2|
|D13         |D8-13 6   |LED yellow                |LEDs 3|
|GND         |D8-13 7   |GND                       |see schematics|
|A4 SDA      |Analog 5  |I2C SDA                   |I2C1 1;I2C2 1|
|A5 SCL      |Analog 6  |I2C SCL                   |I2C1 2;I2C2 2 |
|Vin         |Power 1   |Power supply 9,6V         |LIGHT1; IC1 VS|
|GND         |Power 2   |GND                       |see schematics|
|GND         |Power 3   |GND                       |see schematics|
|5V          |Power 4   |Power supply 5V           |USSENSOR1 2; USSENSOR2 2; IC1 VCC; SERVO 2|
|RESET       |Power 6   |Arduino reset             |RESET 4|


### 2. Arduino

<!--Nachdem der elektrische Aufbau abgeschlossen ist, folgt nun die Programmierung des Arduinos. In diesem Schritt wird die Arduino-Software mit Hilfe der Arduino IDE auf das Arduino-Board überspielt. Führen Sie die folgenden Schritte in der angegebenen Reihenfolge aus.-->
Having finished the electrical setup you can start programming the Arduino. Using the Arduino-IDE the Arduino-Software will be transmitted to the Arduino-Board.
Execute the following steps in the given order.

<!--2.1 Arduino IDE downloaden: [Arduino Software](http://www.arduino.cc/en/Main/OldSoftwareReleases#1.0.x)

Wichtig: Momentan nur mit Arduino IDE 1.0.6 funktionsfähig!

2.2 Arduino IDE installieren!

2.3 Arduino-Sketch ("CarDuino.ino") herunterladen: [Arduino-Sketch (Repository)](https://github.com/tuiSSE/carduinodroid-arduino)

Wichtig: Die Datei "CarDuino.ino" muss sich in einem Ordner mit dem Namen "CarDuino" befinden, da sonst die Arduino IDE einen Fehler meldet.

2.4 Sketch uploaden!

* Arduino Uno per USB-Kabel mit dem PC
* Starten Sie die Arduino IDE und öffnen sie die Datei "CarDuino.ino"
* Klicken Sie auf den Upload-Button in der Toolbar der Arduino IDE
* Der Vorgang ist beendet wenn in der Informationsleiste "Upload abgeschlossen steht" 

Eine ergänzende Anleitung zur Programmierung des Arduinos findet man auch auf der Arduino Projektseite: 
[>> http://www.arduino.cc/en/Guide/Windows](http://www.arduino.cc/en/Guide/Windows)-->

2.1 Download the Arduino IDE: [Arduino Software](http://www.arduino.cc/en/Main/OldSoftwareReleases#1.0.x)

Caution: At this point only working with Arduino IDE 1.0.6!

2.2 Install Arduino IDE!

2.3 Download Arduino-Sketch ("carduinodroid-arduino.ino"): [Arduino-Sketch (Repository)](https://github.com/tuiSSE/carduinodroid-arduino)

Caution: The file "carduinodroid-arduino.ino" must be in a directory named "carduinodroid-arduino", or else  the Arduino IDE will report an error.

2.4 Upload sketch!

* Connect Arduino Uno with the PC using an USB-cable.
* Start Arduino IDE and open the file "carduinodroid-arduino.ino".
* Click the Upload-Button at the toolbar of the Arduino IDE.
* The process is done when the information bar displays "Upload done".

You can find an additional guide on programming the Arduino on the Arduino-Web-Page: 
[>> http://www.arduino.cc/en/Guide/Windows](http://www.arduino.cc/en/Guide/Windows)

### 3. Android-App

<!--Als nächstes folgt die Installation der Android-App.

3.1 Herunterladen der Android-App:  [Android-App (Repository)](https://github.com/tuiSSE/carduinodroid-android/tree/master/bin) 

3.2 Übertragen der Datei "carduinodroid-android.apk" auf Ihr Android-Smartphone übertragen.

3.3 Start der Installation durch Ausführen der apk-Datei (Akzeptieren Sie die benötigten Berechtigungen der App!)

Wichtig: Stellen Sie sicher, dass bei Ihrem Android-Phone die Einstellung "Unbekannte Quellen" aktiviert ist, da die Installation sonst nicht durchgeführt werden kann. Sie finden diese Option unter Einstellungen - Allgemein - Sicherheit.

3.4 Starten Sie die App durch Antippen des Symbols im App-Drawer.
Sie sollten nach erfolgreichem Start der App folgendes Bild sehen:-->

The next step is the Installation of the Android-App

3.1 Download the Android-App:  [Android-App (Repository)](https://github.com/tuiSSE/carduinodroid-android/tree/master/bin) 

3.2 Send the file "carduinodroid-android.apk" to your Android-Smartphone.

3.3 Start the installation by executing the apk-file (Accept the needed authorizations for the app!)

Caution: Make sure that the option "unknown sources" is activated on your Android-Phone, or else the installation can't be completed. You can find it under Properties -> General -> Security.

3.4 Start the app by pressing the symbol in the App-Drawer.
If it is working you should see the following screen:

<p align="center">
<a href="https://cloud.githubusercontent.com/assets/10614973/7294182/0a4f5daa-e9ab-11e4-934b-e2d41e77c730.png">
   <img src="https://cloud.githubusercontent.com/assets/10614944/11425951/e507112e-9458-11e5-9180-3292f3ddffc2.png">
</a>
</p>

### 4. Desktop

<!--Wichtig: Zum Benutzen der Desktop-Software benötigen Sie Java auf Ihrem PC. <br>
Die aktuelle Version finden Sie hier: [Java-Download](https://www.java.com/de/download/).

4.1 Herunterladen der Desktop-Applikation: [Desktop-Software (Repository)](https://github.com/tuiSSE/carduinodroid-desktop)

Wichtig: Laden Sie auf jeden Fall den kompletten Projektorder herunter!

4.2 Ausführen der Datei "carduinodroid.jar" zum Starten der Desktop-Software

Wichtig: führen Sie die Software unbedingt im Projektordner aus, da sonst nicht alle benötigten Dateien zur Verfügung stehen!

Wurde die Software erfolgreich gestartet, sehen Sie folgende Benutzeroberfläche:-->

Caution: You need Java on your PC in order to execute the desktop-software. <br>
You can find the current version here: [Java-Download](https://www.java.com/de/download/).

4.1 Download the Desktop-Application: [Desktop-Software (Repository)](https://github.com/tuiSSE/carduinodroid-desktop)

Caution: You have to download the complete project directory!

4.2 Execute the file "carduinodroid-desktop.jar" to start the desktop software.

Caution: Execute the software while it is in the project directory, or else some of the necessary will be missing!

If the software started successfully you will see the following user interface:

<p align="center">
<a href="https://cloud.githubusercontent.com/assets/10614973/7453208/2e3987a8-f267-11e4-9055-d0a62a7953d0.PNG">
   <img src="https://cloud.githubusercontent.com/assets/10614944/11426079/ca8974a8-9459-11e5-9b19-78752f48f44f.png">
</a>
</p>



### 5. Startup

<!--* Auto einschalten
* Smartphone an Arduino anschließen
* CarduinoDroid-App auf dem Smartphone starten
* Desktop-Programm starten und die IP-Adresse, die in der App angezeigt wird, im Reiter "Einstellungen" eingeben und auf "Verbinden" klicken.

Wichtig: Smartphone und PC müssen dabei mit dem selben Netzwerk verbunden sein.-->

* Start the car
* Connect Smartphone to Arduino
* Start Carduinodroid-App on your smartphone
* Start Desktop-Software and type in the IP-address displayed in the app in the section "Properties". Then click "Connect".

Caution: Smartphone and PC must be connected to the same network.