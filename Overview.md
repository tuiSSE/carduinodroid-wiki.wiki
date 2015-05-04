
## Fahrzeug

Basis des CarduinoDroid ist ein handelsübliches Modellfahrzeug im Maßstab 1:10. Beim diesem Projekt wurde ein Carson Streetbreaker FD eingesetzt.
Auch andere Modelle mit vergleichbaren Spezifikationen können zum Bau eines CarduinoDroids genutzt werden.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/10614973/7180457/495a69ae-e442-11e4-9b6d-f93870212e2d.jpg" width="400px" />
</p>

[>> weitere Infos zum Fahrzeug](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Car)



## Arduino

Arduino ist eine Open-Source-Entwicklungsplattform für eingebettete Systeme. Durch die einfache Handhabung und geringen Kosten ist Arduino mittlerweile weit verbreitet und besonders bei Neueinsteigern beliebt.

<p align="center">
<img src="http://arduino.cc/en/uploads/Main/ArduinoUno_R3_Front.jpg" width="400px" />
</p>

Im CarduinoDroid kommt ein [Arduino Uno](http://arduino.cc/en/Main/ArduinoBoardUno) zum Einsatz. Dieser wandelt die vom Smartphone empfangenen Steuerbefehle in elektrische Signale um und gibt diese an die Aktoren des Fahrzeugs (Lenkung und Antrieb) weiter.
Analog dazu wertet der Arduino Messwerte der Sensoren aus und leitet die Ergebnisse zum Smartphone weiter.


[>> weitere Infos zum Arduino](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Arduino)<br>

## Zusatzhardware

Zusätzlich zum Arduino wird für CarDuinoDroid weitere Hardware benötigt. Die Zusatzhadware wird beispielsweise benötigt, um die Motoren und die LED-Scheinwerfer des Fahrzeugs anzusteuern oder den aktuellen Ladezustand des Akkus zu überwachen. Weiterhin wurde auch eine Smartphonehalterung entwickelt, welche 

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/10614973/7119970/0d38e886-e20a-11e4-9241-7d737b199c34.jpg" width="300px" />
</p>
<br><br>

[>> weitere Infos zur Zusatzhardware](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Zusatzhardware)


## Android

Ein wichtiger Bestandteil von CarDuinoDroid ist das Android-Smartphone. Es sorgt für die Übertragung der Sensordaten und des Kamerabildes zum PC und leitet gleichzeitig alle Steuerbefehle vom PC zum Arduino weiter.  Vorausgesetzt wird Android-Version 3.2 oder höher.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/10614973/7294182/0a4f5daa-e9ab-11e4-934b-e2d41e77c730.png" width="150px" />
</p>

[>> weitere Infos zum Android-Smartphone](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Android)<br>

##Desktop

Die Benutzerschnittstelle zum CarDuinoDroid bildet die Desktop-Applikation. Der Nutzer hat darüber die Möglichkeit das Fahrzeug mit der Tastatur oder per Gamepad zu steuern und das Live-Bild der Smartphone-Kamera so wie alle wichtigen Fahrzeugdaten (Batterie, Temperatur) zu beobachten.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/10614973/7453208/2e3987a8-f267-11e4-9055-d0a62a7953d0.PNG" width="650px" />
</p>

[>> weitere Infos zur Desktop-Applikation](https://github.com/tuiSSE/carduinodroid-wiki/wiki/Desktop)

##Voraussetzungen

Wenn Du Dich für das Projekt interessierst und Dir Deinen eigenen CarduinoDroid bauen möchtest, solltest Du Folgendes mitbringen:

* Erfahrung im Bereich Modellbau
* Erfahrung im Bereich Elektronik
* Erfahrung im Bereich Platinenfertigung und Bestückung