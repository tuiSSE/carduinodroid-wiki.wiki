Zusätzlich zum Arduino wird für CarDuinoDroid weitere Hardware benötigt. Die Zusatzhadware wird beispielsweise benötigt, um die Motoren und die LED-Scheinwerfer des Fahrzeugs anzusteuern oder den aktuellen Ladezustand des Akkus zu überwachen. Weiterhin wurde auch eine Smartphonehalterung entwickelt, mit welcher sich das Smartphone sicher am Fahrzeug befestigen lässt.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/10614973/7119970/0d38e886-e20a-11e4-9241-7d737b199c34.jpg" width="300px" />
</p>
<br>

Die Platinen der Zusatzhardware wurden mit Eagle entworfen. <br>
Die neueste Version der Software finden Sie hier: [Eagle Download-Page](http://www.cadsoft.de/download-eagle/).
<br>
Außerdem können Sie hier ein Tutorial zum Umgang mit Eagle finden: [Eagle-Tutorial](http://www.cadsoft.de/fileadmin/journalist/Documents/tutorial_7.1_de.pdf).

Die Platinen können Sie zum Beispiel durch einen Leiterplattenhersteller (z.B. [PCB-Pool](https://www.pcb-pool.com/) ) fertigen lassen. Welche Angabe dort gemacht werden müssen, hängt vom Anbieter ab. Im Allgemeinen benötigen die Hersteller aber in jedem Fall die .brd-Datei des Projekts.

In diesem Fall werden die folgenden Dateien benötigt:
* Motorsteuerung.brd    [CarduinoDroid-Hardware: Motorsteuerung (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Motorsteuerung)
* Lichtplatine.brd   [CarduinoDroid-Hardware: Lichtplatine (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Lichtplatine)
* LEDs.brd   [CarduinoDroid-Hardware: LEDs (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/LEDs)
* BatteryManagement.brd [CarduinoDroid-Hardware: BatteryManagement (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Battery_Management)

Alternativ können anhand der vorhandenen Schaltpläne auch Platinen per Hand erstellt werden.
  
<br><br>

## Motor-Board

Das Motor-Board basiert auf dem Motortreiber-IC [L298N](http://www.st.com/web/en/resource/technical/document/datasheet/CD00000240.pdf) der Firma STMicroelectronics. Um die Leerlaufströme des Motors abzuleiten werden 4 Schottky-Dioden verwendet. Durch das Motor-Board kann der Antriebsmotor mit bis zu 3 Ampere versorgt werden.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/10614973/7119970/0d38e886-e20a-11e4-9241-7d737b199c34.jpg" width="400px" />
</p>


<p align="center">
<img src="https://cloud.githubusercontent.com/assets/10614973/7119968/0d380704-e20a-11e4-844f-22a9943b451c.png" width="400px" />
</p>
<br>

[>> CarduinoDroid-Hardware: Motor-Board (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Motorsteuerung)

## Battery-Board

Zur Ermittlung der Restkapazität der Batterie wurde das Battery-Board auf Grundlage des [DS2745](http://datasheets.maximintegrated.com/en/ds/DS2745.pdf) entwickelt. Über eine Spannungsmessung über einem Präzisionsmesswiderstand wird der momentane Stromverbrauch des Fahrzeuges ermittelt. Mit diesem Wert kann dann die Restkapazität des Akkus approximiert werden. Die Übertragung der Werte zum Arduino erfolgt über I2C.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/10614973/7119965/0d2686c8-e20a-11e4-8fcb-627aa6711847.jpg" width="400px" />
</p>

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/10614973/7119962/0d230a7a-e20a-11e4-8347-42c5d3763001.png" width="400px" />
</p>
<br>
[>> CarduinoDroid-Hardware: BatteryManagement (Repository)](https://github.com/tuiSSE/carduinodroid-hardware/tree/master/Battery_Management)