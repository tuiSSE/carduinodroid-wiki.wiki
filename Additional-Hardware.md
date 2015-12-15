<!--Zusätzlich zum Arduino wird für CarDuinoDroid weitere Hardware benötigt. Die Zusatzhadware wird beispielsweise benötigt, um die Motoren und die LED-Scheinwerfer des Fahrzeugs anzusteuern oder den aktuellen Ladezustand des Akkus zu überwachen. Weiterhin wurde auch eine Smartphonehalterung entwickelt, mit welcher sich das Smartphone sicher am Fahrzeug befestigen lässt.-->

In addition to the Arduino further hardware is needed for the carduinodroid. The additional hardware is used e.g. in order to control the engines and lights of the car or for monitoring the charge of the battery. Furthermore a smartphone mount was developed that allows the proper attachment of the smartphone onto the car.

<p align="center">
<a href="https://cloud.githubusercontent.com/assets/10614973/7119970/0d38e886-e20a-11e4-9241-7d737b199c34.jpg">
   <img src="https://cloud.githubusercontent.com/assets/10614944/11425860/57e56b6a-9458-11e5-9808-4ffaa26d4a55.jpg">
</a>
</p>
<br>

The boards of the additional hardware were designed using CadSoft EAGLE. 
You can find the newest version of the software here: [Eagle download-page](http://www.cadsoft.de/download-eagle/).
Moreover you can find an Eagle tutorial here: [Eagle-tutorial](http://www.cadsoft.de/fileadmin/journalist/Documents/tutorial_7.1_de.pdf).

You can have the boards produced by a PCB-manufacturer (e.g. PCB-Pool ). Which information they need depends on the manufacturer but in either case you will need the .brd-file.

These are the files you need:

* Motorsteuerung.brd    [carduinodroid-hardware: Motorsteuerung (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Motorsteuerung)
* Lichtplatine.brd   [carduinodroid-hardware: Lichtplatine (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Lichtplatine)
* LEDs.brd   [carduinodroid-hardware: LEDs (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/LEDs)
* BatteryManagement.brd [carduinodroid-hardware: BatteryManagement (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Battery_Management)

Instead you can create the boards yourself based on the circuit diagrams.


<!--Die Platinen der Zusatzhardware wurden mit Eagle entworfen. <br>
Die neueste Version der Software finden Sie hier: [Eagle Download-Page](http://www.cadsoft.de/download-eagle/).
<br>
Außerdem können Sie hier ein Tutorial zum Umgang mit Eagle finden: [Eagle-Tutorial](http://www.cadsoft.de/fileadmin/journalist/Documents/tutorial_7.1_de.pdf).

Die Platinen können Sie zum Beispiel durch einen Leiterplattenhersteller (z.B. [PCB-Pool](https://www.pcb-pool.com/) ) fertigen lassen. Welche Angabe dort gemacht werden müssen, hängt vom Anbieter ab. Im Allgemeinen benötigen die Hersteller aber in jedem Fall die .brd-Datei des Projekts.

In diesem Fall werden die folgenden Dateien benötigt:
* Motorsteuerung.brd    [CarduinoDroid-Hardware: Motorsteuerung (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Motorsteuerung)
* Lichtplatine.brd   [CarduinoDroid-Hardware: Lichtplatine (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Lichtplatine)
* LEDs.brd   [CarduinoDroid-Hardware: LEDs (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/LEDs)
* BatteryManagement.brd [CarduinoDroid-Hardware: BatteryManagement (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Battery_Management)

Alternativ können anhand der vorhandenen Schaltpläne auch Platinen per Hand erstellt werden.-->
  
<br><br>

## Motor-Board

<!--Das Motor-Board basiert auf dem Motortreiber-IC [L298N](http://www.st.com/web/en/resource/technical/document/datasheet/CD00000240.pdf) der Firma STMicroelectronics. Um die Leerlaufströme des Motors abzuleiten werden 4 Schottky-Dioden verwendet. Durch das Motor-Board kann der Antriebsmotor mit bis zu 3 Ampere versorgt werden.-->
The Motor-Board is based on the Motordriver-IC [L298N](http://www.st.com/web/en/resource/technical/document/datasheet/CD00000240.pdf) by STMicroelectronics.
In order to discharge the no-load currents 4 Schottky diodes are used. The Motor-Board allows to provide the Engine with up to 3 Ampere.

<p align="center">
<a href="https://cloud.githubusercontent.com/assets/10614973/7119970/0d38e886-e20a-11e4-9241-7d737b199c34.jpg">
   <img src="https://cloud.githubusercontent.com/assets/10614944/11426566/523f96fe-945d-11e5-82ad-84368ee27921.jpg">
</a>
</p>


<p align="center">
<a href="https://cloud.githubusercontent.com/assets/10614973/7119968/0d380704-e20a-11e4-844f-22a9943b451c.png">
   <img src="https://cloud.githubusercontent.com/assets/10614944/11426571/59640bfe-945d-11e5-8567-b6788b514740.png">
</a>
</p>
[>> carduinodroid-hardware: Motor-Board (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Motorsteuerung)

## Battery-Board

<!--Zur Ermittlung der Restkapazität der Batterie wurde das Battery-Board auf Grundlage des [DS2745](http://datasheets.maximintegrated.com/en/ds/DS2745.pdf) entwickelt. Über eine Spannungsmessung über einem Präzisionsmesswiderstand wird der momentane Stromverbrauch des Fahrzeuges ermittelt. Mit diesem Wert kann dann die Restkapazität des Akkus approximiert werden. Die Übertragung der Werte zum Arduino erfolgt über I2C.-->
In order to determine the remaining capacity of the battery the battery-board was developed based on the [DS2745](http://datasheets.maximintegrated.com/en/ds/DS2745.pdf). Performing a voltage measurement using a high precision measuring resistor the current power consumption is quantified. Based on this value the remaining capacity of the battery can be approximated. The results are transmitted to the Arduino via I2C.

<p align="center">
<a href="https://cloud.githubusercontent.com/assets/10614973/7119965/0d2686c8-e20a-11e4-8fcb-627aa6711847.jpg">
   <img src="https://cloud.githubusercontent.com/assets/10614944/11426678/0036c020-945e-11e5-89dd-8c20bb7757e6.jpg">
</a>
</p>

<p align="center">
<a href="https://cloud.githubusercontent.com/assets/10614973/7119962/0d230a7a-e20a-11e4-8347-42c5d3763001.png">
   <img src="https://cloud.githubusercontent.com/assets/10614944/11426673/f8355c38-945d-11e5-8ff6-d313902f8e0c.png">
</a>
</p>
<br>
[>> CarduinoDroid-Hardware: BatteryManagement (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Battery_Management)