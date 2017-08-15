* Hinweise zu den Anleitungen:
   1. Hier werden alle Installationsschritte auf einem Linux-System beschrieben.
   1. Vorangestellte "$" kennzeichnen Befehle die in der Konsole ausgefürt werden müssen.


## Anleitung zur Registrierung und Installation von Choregraphe

1. [Anleitung zur Registreirung](http://doc.aldebaran.com/2-1/dev/community_software.html#retrieving-software)

Nach Download von Choreographe:

2. Anleitung zur Installation

  1. Öffne eine Konsole

  1. Wechsle in das Verzeichnis, in dem der Download liegt. Bsp.: /home/user/Downloads

  `$ cd /home/user/Downloads`

  1. Führe die Anleitung aus:
  [Anleitung zur Installation](http://doc.aldebaran.com/2-1/getting_started/installing.html)
 
 Die Hersteller-Anleitung sind sehr ausführlich und gut dokumentiert, daher wird hier auf diese Anleitungen verwiesen.

#### Choreographegen Rechte zur Installation.

Sollte nach ausführen von

`$ sudo choregraphe-suite-2.1.4.13-linux64-setup.run`

nachfolgende Meldung in der Konsole erscheinen,$ chmod +x choregraphe-suite-2.1.4.13-linux64-setup.run so ist die .run noch nicht ausführbar.

 ` sudo: choregraphe-suite-2.1.4.13-linux64-setup.run: command not found`
 
  Nachfolgender Befehl setzt die Rechte der Datei choregraphe-suite-2.1.4.13-linux64-setup.run auf executabele, dh. die .run wird ausführbar.

  `$ chmod +x choregraphe-suite-2.1.4.13-linux64-setup.run`

  Der folgende Konsolenbefehl führt das Programm "choregraphe-suite-2.1.4.13-linux64-setup.run" aus.

  `$ sudo ./choregraphe-suite-2.1.4.13-linux64-setup.run`
  Nun öffnet sich der Installations Wizzard.* Hinweis:
Ein vorangestelltes "$" markiert Konsolenbefehle.
Da die Anle

![Installationswizzard Choreographe wurde gestartet](https://github.com/xi2420/NaoRoboter/blob/master/Screenshots/Choreographe/Bildschirmfoto1_choreographe.png)
  
  Mit Betätigung der Schaltfläche 'next' öffnet sich das Fenster zur Bestätigung der Nutzungsbedingungen.
  Wie im nachfolgenden Bild zu sehen, müssen die Bedingungen akzeptiet und über die Schaltfäche 'next' bestätigt werden.

![Installationswizzard Choreographe accept agreement](https://github.com/xi2420/NaoRoboter/blob/master/Screenshots/Choreographe/Bildschirmfoto2_choreographe.png)

  Es gibt die Möglichkeit ohne Lizenez-Key die Installtation fort zu setzen, dies geschieht durch die Auswahl 'Evaluationmode, if you have no license key'

![Installationswizzard Choreographe without license key](https://github.com/xi2420/NaoRoboter/blob/master/Screenshots/Choreographe/Bildschirmfoto3_choreographe.png)

![Installationswizzard Choreographe installation](https://github.com/xi2420/NaoRoboter/blob/master/Screenshots/Choreographe/Bildschirmfoto4_choreographe.png)

Nach Beedingung der Installation kann mit 'finish' Choreographe gestartet werden.

![Installationswizzard Choreographe Installation finished](https://github.com/xi2420/NaoRoboter/blob/master/Screenshots/Choreographe/Bildschirmfoto5_choreographe.png)

![starting Choreographe without license key, 90 days testversion](https://github.com/xi2420/NaoRoboter/blob/master/Screenshots/Choreographe/Bildschirmfoto6_choreographe.png)

nload von Choreographe: 2. Anleitung zur Installation

## Anleitung zur Deinstallation von Choregraphe

Wenn im Installationswizzar* Hinweis:
Ein vorangestelltes "$" markiert Konsolenbefehle.
Da die Anled kein eigener Installtionspfad angegeben wurde, findet man im Verzeichnis `/opt/Aldebaran Robotics/Choregraphe Suite 2.1/` eine ausführbare Datei `uninstall*`, mit der Choregraph deinstalliert werden kann.

Dazu wechselt man beispielsweise in das Verzeichnis:

  `$ cd /opt/Aldebaran\ Robotics/Choregraphe\ Suite\ 2.1/`

Und führt dann `uninstall*` aus:

  `$ ./uninstall`


