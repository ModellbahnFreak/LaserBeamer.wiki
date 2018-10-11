To use this application, you have to follow those steps:

**Please Note: Due to little Time, the development of the `LaserClient`-Application lacks behind the `LaserBeamer`-Tool. It _might_ not work as described here <br>**

1. Download the jar-file of the [Server (LaserBeamer)](https://github.com/ModellbahnFreak/LaserBeamer/raw/master/build/LaserBeamer.jar), the software which shows the effects. Save it on the PC which is connected to the video projector (beamer).
2. Download the jar-file of the [Client (LaserClient)](https://github.com/ModellbahnFreak/LaserClient/raw/master/build/LaserClient.jar), which controls the Server. Save it on the PC you want to use to control the Effects.
3. Download and install _Java_ version 8 (1.8) or 9.
4. To launch the applications you have two options:
     1. Locate the JAR-file in your file browser and double click it.
     2. Open a console window (e.g. Windows: cmd.exe) and enter the following command:<br>
       `java -jar Path/To/The/JarFile/LaserBeamer.jar`<br>
       Where you replace "Path/To/The/JarFile" with the path to where you saved the jar file (e.g. "C:\Users\Public\Downloads").<br>
    Repeat the above steps for the `LaserBeamer.jar` on the one PC and the `LaserClient.jar` on the other machine.
5. On the Client application click on `Optionen` and enter the IP-Address of the Server PC into the `IP` text field.
6. Click `Speichern` and then `Verbinden`. At the top of the window you should now see somthing like `Status: Verbunden`.
7. On the Server aplication click into the black window and press the `f` key to enable fullsceen mode.