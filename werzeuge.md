Zur Lösung der Aufgabe werden verschiedne Werkzeuge benötigt.

## Software (SW)
Sowohl die Software für den Roboter als auch die Simulationssoftware sind beim Hersteller Aldebaran Robotics erhältlich.
Eine Registrierung mit einer E-Mailadresse ist nötig, um im Softwareshop die kostenlosen Softwarepakete zu erhalten.
Softwarepakete gibt es sowohl für Linux, Windows als auch OS X Systeme.
Alle Hersteller-Anleitungen sind immer auch für alle Betriebssysteme.

Im Rahmen dieser Arbeit wird mit der Nao Version 2.1x auf einem Linux-System gearbeitet.

### Hersteller-Anleitung 
Die Anleitung sind sehr ausführlich und gut dokumentiert, daher wird hier auf deren Anleitungen verwiesen.

#### Choreographe

1. [Anleitung zur Registreirung](http://doc.aldebaran.com/2-1/dev/community_software.html#retrieving-software)


2. Anleitung zur Installation

  1. Öffne eine Konsole

  1. Wechsle in das Downloads-Verzeichnis
  ```
  cd /home/user/Downloads
  ```
  1. Führe die Anleitung aus:
  [Anleitung zur Installation](http://doc.aldebaran.com/2-1/getting_started/installing.html)

  * Hinweis
  Sollte folgende Fehlermeldung auftreten, dann fehlen die nötigen Rechte zur Installation.

  ```
  $ sudo choregraphe-suite-2.1.4.13-linux64-setup.run
  sudo: choregraphe-suite-2.1.4.13-linux64-setup.run: command not found
  ```
 
  Nachfolgender Befehl setzt die Rechte der Datei choregraphe-suite-2.1.4.13-linux64-setup.run auf executabele

  ```
  $ chmod +x choregraphe-suite-2.1.4.13-linux64-setup.run
  ```

  Der folgende Konsolenbefehl führt das Programm "choregraphe-suite-2.1.4.13-linux64-setup.run" aus.
  ```
  $ sudo ./choregraphe-suite-2.1.4.13-linux64-setup.run
  ``` 
  Nun öffnet sich der Installations Wizzard.
  Es gibt die Möglichkeit ohne Lizenez-Key die Installtation fort zu setzen.
  So erhällt man eine 90-Tag-Testversion der Software.

#### Webots/Simulators
[Überischtseite Simulators](http://doc.aldebaran.com/2-1/simulators/simulator_index.html)

##### Installation Webbots

Ist die Software zur Simulation des Nao Roboter.
[Herstelleranleitung zur Installation](http://doc.aldebaran.com/2-1/software/webots/webots_index.html)

* Hinweis: Das deb-Paket lies sich nicht installieren, da Abhängigkeiten nicht erfüllt wurden.
  Installation über die Konsole:
  ``` 
  $ sudo dpkg -i webots_8.2.1_amd64.deb
  ``` 
  Darauf erfolgt, entweder eine erfolgreiche Installation oder eine Auflistung der fehlenden Pakete.
  Das könnte so aussehen:
  ```
  $ sudo dpkg -i webots_8.2.1_amd64.deb
  Vormals nicht ausgewähltes Paket webots wird gewählt.
  (Lese Datenbank ... 153208 Dateien und Verzeichnisse sind derzeit installiert.)
  Vorbereitung zum Entpacken von webots_8.2.1_amd64.deb ...
  Entpacken von webots (8.2.1) ...
  dpkg: Abhängigkeitsprobleme verhindern Konfiguration von webots:
   webots hängt ab von libav-tools; aber:
   Paket libav-tools ist nicht installiert.
   webots hängt ab von libgl1-mesa-dev; aber:
   Paket libgl1-mesa-dev ist nicht installiert.
   webots hängt ab von mesa-common-dev; aber:
   Paket mesa-common-dev ist nicht installiert.

  dpkg: Fehler beim Bearbeiten des Paketes webots (--install):
  Abhängigkeitsprobleme - verbleibt unkonfiguriert
  Trigger für desktop-file-utils (0.22-1ubuntu1.1) werden verarbeitet ...
  Trigger für mime-support (3.54ubuntu1.1) werden verarbeitet ...
  Fehler traten auf beim Bearbeiten von:
  webots

  ```
  Installation der Pakete erfolgt einzeln mit:
  ``` 
  sudo apt-get install <paketname>
  ``` 
  Wenn weiterhin Abhängigkeitsprobleme bestehen, könnte sich das wiefolgt äußer:
  ``` 
  Paketlisten werden gelesen... Fertig
  Abhängigkeitsbaum wird aufgebaut.       
  Statusinformationen werden eingelesen.... Fertig
  Probieren Sie »apt-get -f install«, um dies zu korrigieren:
  Die folgenden Pakete haben unerfüllte Abhängigkeiten:
  libav-tools : Hängt ab von: libavdevice53 (>= 6:9.1-1) soll aber nicht installiert werden
               Hängt ab von: libavfilter3 (>= 6:9.1-1) soll aber nicht installiert werden
               Hängt ab von: libavresample1 (>= 6:9.1-1) soll aber nicht installiert werden
               Hängt ab von: libswscale2 (>= 6:9.1-1) soll aber nicht installiert werden
  webots : Hängt ab von: libgl1-mesa-dev
          Hängt ab von: mesa-common-dev
  E: Unerfüllte Abhängigkeiten. Versuchen Sie »apt-get -f install« ohne Angabe eines Pakets (oder geben Sie eine     Lösung an).
  ``` 
Dann hilft nur: ```  apt-get -f install ```
Dannacht muss der Installationsprozess für Webots nochmals gestartet werden:
```
  $ sudo dpkg -i webots_8.2.1_amd64.deb
```
Wenn keine weitere Fehlermeldung folgt, wurde das Programm erfolgreich installiert.
Es kann über die Konsole oder das Programmverzeichnis gestartet werden.
