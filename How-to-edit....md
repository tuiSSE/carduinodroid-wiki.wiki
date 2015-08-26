<!--Möchten Sie die Software Ihres CarduinoDroids nach Ihren eigenen Wünschen anpassen, modifizieren oder sich im Rahmen des CarduinoDroid-Projektes an der Weiterentwicklung beteiligen? Hier finden Sie einen schnellen Einstieg in das Projekt. Im Folgenden wird beschrieben, wie die einzelnen Teilprojekte der CarduinoDroid-Software in den entsprechenden Entwicklungsumgebungen eingebunden und compiliert werden können.-->
Would you like to edit/upgrade the software according to your ideas or take part in the project? We provide the information needed for a quick start into the project here. On this page you find a description of how to integrate and compile all partial projects of the CarduinoDroid software in their specific IDE.

### 1. Arduino

In order to make changes in the Arduino code, you just have to install the Arduino-IDE and open the project file. After editing you can compile and transmit the code by simply clicking the "Upload"-Button.
The exact procedure is described in [How to start...](https://github.com/tuiSSE/carduinodroid-wiki/wiki/How-to-start...#2-arduino).

Caution: For a successful compilation Arduino-IDE version 1.0.6 is required!
<!--Um Änderungen am Ardoino-Code vorzunehmen, müssen Sie lediglich die Arduino-IDE installieren und darin die entsprechende Projektdatei öffnen. Nach dem Bearbeiten lässt sich der Code mit einem Klick auf den "Upload"-Button übersetzen und direkt auf den Arduino überspielen. Das genaue Vorgehen wurde bereits im [How to start...](https://github.com/tuiSSE/carduinodroid-wiki/wiki/How-to-start...#2-arduino) beschrieben.

Wichtig: Um fehlerfrei zu compilieren, wird die Arduino-IDE der Version 1.0.6 benötigt!-->


### 2. Android-App

<!--Um Änderungen an der Android-App vorzunehmen, befolgen Sie diese Schritte:-->
IN order to make changes on the Android-App, execute the following steps:

2.1 Java JDK:
* Make sure the Java Development Kit is installed on your PC. For CarduinoDroid you need at least version 7. You can find the current version [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). 

<!-- Stellen Sie sicher, dass auf Ihrem PC das Java Development Kit installiert ist. Für CarduinoDroid wird mindestens die Version 7 benötigt. Die aktuelle Version finden Sie [hier](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).-->

2.2 Install Android Studio:
* Android Studio is the official IDE for Android-Applications.
* Download the current version of Android Studio [here](https://developer.android.com/sdk/index.html) and install it on your PC. Further information on the Android Studio installation are provided [here](https://developer.android.com/sdk/installing/index.html?pkg=studio).


2.3 Start Android Studio:
* At the first start of Android Studio the "Android Studio Setup Wizard" will open. Click on "Open an existing Android Studio projekt" and open the project directory "...\carduinodroid-android\".


<p align="center">
<img src="https://cloud.githubusercontent.com/assets/10614973/7352140/1f005d64-ed0a-11e4-8386-e0a203b2c780.PNG"/>
</p>

* After this the Wizard will ask you to download and install an Android API. Choose API version 10 (2.3.3) and add it to Android Studio.
* If the Wizard doesn't ask you, you should go to Tools->Android->SDK Managerand make sure API version 10 is available. A detailed guide on installing SDK-packages is provided [here](https://developer.android.com/sdk/installing/adding-packages.html).
* You now can edit the code according to your ideas.


2.4 Execute App:
* To start the App on your phone activate debug mode on your smartphone ([Debug mode activation](http://www.kingoapp.com/root-tutorials/how-to-enable-usb-debugging-mode-on-android.htm)), connect the phone to your computer and wait until the device driver installation is complete. Then click the "Run"-Button in Android Studio.


### 3. Desktop

3.1 Java JDK:
* Make sure the Java Development Kit is installed on your PC. For CarduinoDroid you need at least version 7. You can find the current version [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). 

3.2 Install Eclipse:
* Download "Eclipse IDE for Java Developers" in the current version [here](http://eclipse.org/downloads/). In this case no installation is required. Unpack the downloaded archive.

3.3 Start Eclipse:
* Open the file "eclipse.exe" in the unpacked directory in order to start Eclipse.
* After starting choose a workspace.

3.4 Import project:
* Click on File->Import to open the Import window.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/10614973/7352136/1efe5712-ed0a-11e4-8590-4aeb901261ce.PNG"/>
</p>

* Choose General->Existing Projects into Workspace and click "Next".
* In the next window click on "Browse" and choose the project directory (root directory) "...\carduinodroid-desktop\" and complete the step by clicking on "Finish".
<!-- Wählen Sie dort General->Existing Projects into Workspace und klicken sie "Next".
* Klicken Sie im nächsten Fenster auf "Browse" und wählen Sie das Projektverzeichnis (root directory) "...\carduinodroid-desktop\" und beenden Sie diesen Schritt mit einem Klick auf "Finish".-->

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/10614973/7352138/1f0014bc-ed0a-11e4-8ca7-cc55eaba45e0.PNG"/>
</p>

3.5 Import Libraries:
* Click on File->Properties to open the properties window.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/10614973/7352139/1f005080-ed0a-11e4-83c9-14524df0b863.PNG"/>
</p>

* In the navigation bar choose "Java Build Path" and then the section "Libraries".
* Click on "Add External JARs..."
* Go to the project directory "...\carduinodroid-desktop\" and open the files "jinput.jar" and "jinput-test.jar".
* In the properties window click on "JRE System Library" -> "Native library location".
* Click on the "Edit"-Button and select the project directory "...\carduinodroid-desktop\".
* Close the properties window by clicking the "OK"-Button.

3.6 Compile the program:
* After making your changes open the "Run"-Button's drop-down-menu in the Eclipse window and choose "Run As" -> "Java Application" to open the "Select Java Application" window.
* In this window choose "Main - View" and confirm by clicking the "OK"-Button in order to compile and then start the program.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/10614973/7352137/1eff045a-ed0a-11e4-907b-d5b05a7260b3.PNG"/>
</p>


<!-- 2.2 Android Studio installieren:
* Android-Studio ist die offizielle Entwicklungsumgebung für Android-Applikationen. 
* Laden Sie die aktuelle Version des Android Studios [hier](https://developer.android.com/sdk/index.html) herunter und installieren Sie diese auf Ihrem PC. Weitere Informationen zur Installation des Android Studios finden Sie [hier](https://developer.android.com/sdk/installing/index.html?pkg=studio).-->

<!-- a2.3 Android Studio starten:
* Beim ersten Start des Programms öffnet sich der "Android Studio Setup Wizard". Klicken Sie dort auf "Open an existing Android Studio projekt" und öffnen Sie dann den Projektordner "...\carduinodroid-android\".-->

<!--  Danach werden Sie vom Wizard aufgefordert, eine Android API zu downloaden und zu installieren. Wählen Sie die API Version 10 (2.3.3) und fügen Sie diese zum Android Studio hinzu.
* Wenn sie Vom Wizard nicht zur Installation der API aufgefordert werden, sollten Sie über Tools->Android->SDK Manager sicherstellen, dass die API 10 bereits vorhanden ist. Eine detailierte Anleitung zur Installation von SDK-Packages finden sie [hier](https://developer.android.com/sdk/installing/adding-packages.html). 
* Nun können Sie nach eigenen Wünschen Änderungen am Code vornehmen.-->

<!-- a2.4 App ausführen:
* Um die App nun auf Ihrem Handy zu starten, versetzen Sie Ihr Smartphone in den Debugmodus ([Debugmode aktivieren](http://www.kingoapp.com/root-tutorials/how-to-enable-usb-debugging-mode-on-android.htm)), verbinden Sie das Smartphone mit dem Computer und warten Sie die Installation der Gerätetreiber ab und klicken Sie anschließend auf den "Run"-Button im Android Studio. -->

<!--3.1 Java JDK:
* Stellen Sie sicher, dass auf Ihrem PC das Java Development Kit installiert ist. Für CarduinoDroid wird mindestens die Version 7 benötigt. Die aktuelle Version finden Sie [hier](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).-->

<!-- 3.2 Eclipse installieren:
* Laden Sie "Eclipse IDE for Java Developers" in der aktuellsten Version [hier](http://eclipse.org/downloads/) herunter. Hier ist keine Installation notwendig. Entpacken Sie das heruntergeladene Archiv.-->

<!--3.3 Eclipse starten:
* Öffnen Sie im zuvor entpackten Verzeichnis die Datei "eclipse.exe", um Eclipse zu starten. 
* Wählen Sie nach dem Start Ihren Workspace aus.-->

<!--3.4 Projekt importieren:
* Klicken Sie auf File->Import um das Import-Fenster zu öffnen.-->

<!-- Wählen Sie dort General->Existing Projects into Workspace und klicken sie "Next".
* Klicken Sie im nächsten Fenster auf "Browse" und wählen Sie das Projektverzeichnis (root directory) "...\carduinodroid-desktop\" und beenden Sie diesen Schritt mit einem Klick auf "Finish".-->

<!--3.5 Libraries importieren:
* Klicken Sie auf File->Properties, um das Properties-Fenster zu öffnen.-->

<!-- Wählen Sie in der Navigationsleiste "Java Build Path" und anschließend den Reiter "Libraries".
* Klicken Sie auf "Add External JARs..." 
* Navigieren Sie zum Projektverzeichnis "...\carduinodroid-desktop\" und öffnen Sie die Dateien "jinput.jar" und "jinput-test.jar".
* Klicken Sie nun im Properties-Fenster auf "JRE System Library" -> "Native library location".
* Klicken Sie auf den "Edit"-Button und weisen Sie das Projektverzeichnis "...\carduinodroid-desktop\" zu.
* Schließen Sie das Properties-Fenster mit einem Klick auf den "OK"-Button.-->

<!--3.6 Programm compilieren:
* Nachdem Sie Ihre Änderungen am Programm vorgenommen haben, öffnen Sie das Drop-Down-Menü des "Run"-Buttons im Eclipse-Fenster und wählen Sie dort "Run As" -> "Java Application", um das "Select Java Application"-Fenster zu öffnen.
* Wählen Sie in diesem Fenster "Main - View" und bestätigen Sie mit "OK", um das Programm zu compilieren und anschließend zu starten.-->