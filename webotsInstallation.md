* Hinweise zu den Anleitungen:
   1. Hier werden alle Installationsschritte auf einem Linux-System beschrieben.
   1. Vorangestellte "$" kennzeichnen Befehle die in der Konsole ausgefürt werden müssen.
 
## Installation von Webots

Webots ist die Software zur Simulation des Nao Roboter.

Vor der Installation sollte überprüft werden, ob das System auf dem installiert werden soll, die Installationsvoraussetzungen erfüllt. Siehe hierfür die [Herstelleranforderungen](https://www.cyberbotics.com/doc/guide/system-requirements).

Es gibt eine [Anleitung zur Überprüfung der Grafikkarten-Treiber](https://www.cyberbotics.com/doc/guide/verifying-your-graphics-driver-installation?version=remidhum:reference_proto) vom Webotshersteller Cyberbotics. Es wird Empfohlen im Vorfeld zu überprüfen, ob man die nötige Grafikkarte mit den aktuellsten Treibern hat.

[Herstelleranleitung zur Installation](http://doc.aldebaran.com/2-1/software/webots/webots_index.html)

* Hinweis: Das deb-Paket lies sich nicht installieren, da Abhängigkeiten nicht erfüllt wurden.
  Es gibt verschiedene Möglichkeiten .deb-Pakete zu instalierten, siehe hierfür auch den Eintrag im [Ubuntuusers-Wiki](https://wiki.ubuntuusers.de/Paketinstallation_DEB/)

Nachfolgend wir die Installation mit dpkg beschrieben, da diese Methode unabhängig von der instllierten grafischen Softwareverwaltung für fast alle (auch ältere) Linuxsysteme üblich ist.

Installation über die Konsole mit dpkg:

`$ sudo dpkg -i webots_8.2.1_amd64.deb`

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
   webots hängt ab von mesa-common Daher sollten nach Möglichkeit Paketdateien bevorzugt werden.
Hinweis:-dev; aber:
   Paket mesa-common-dev ist nicht installiert.

  dpkg: Fehler beim Bearbeiten des Paketes webots (--install):
  Abhängigkeitsprobleme - verbleibt unkonfiguriert
  Trigger für desktop-file-utils (0.22-1ubuntu1.1) werden verarbeitet ...
  Trigger für mime-support (3.54ubuntu1.1) werden verarbeitet ...
  Fehler traten auf beim Bearbeiten von:
  webots  ``` 



* Hinweise:
  * Sollten Pakete mit dem Prefix "mesa-" fehlen, so ist dies ein guter Hinweis dafür, dass auch nach der erfolgreichen Installation von Webots und der Abhängigkeiten, Probleme auftreten könnten.
  * Mesa-Pakete sind Pakete mit OpenGL-Erweiterungen, wenn diese fehlen ist das ein indiz dafür, dass Webots wahrscheinlich Schwierigkeiten mit der Grafikkarte haben wird.
  * Es sei hier nochmal auf die [Herstelleranforderungen](https://www.cyberbotics.com/doc/guide/system-requirements) verwiesen.

Die Installation der fehlenden Pakete/Abhängigkeiten erfolgt einzeln mit dem nachfolgenden Befehl, wobei <paketname> ein Platzhalter für den Namen des zu installierenden Pakets ist.

  `$ sudo apt-get install <paketname>`

  Wenn weiterhin Abhängigkeitsprobleme bestehen, könnte sich das wie folgt äußern:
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
  E: Unerfüllte Abhängigkeiten. Versuchen Sie »apt -f install« ohne Angabe eines Pakets (oder geben Sie eine     Lösung an).
  ``` 
Dann hilft nur: `$ sudo apt-get -f install`
Nachdem nun alle Abhängigkeiten installiert sind, kann der Installationsvorgang für Webots nochmals gestartet werden:

  `$ sudo dpkg -i webots_8.2.1_amd64.deb`

Wenn keine weitere Fehlermeldung folgt, wurde das Programm erfolgreich installiert.
Es kann über die Konsole oder das Programmverzeichnis gestartet werden:

`$ webots`

* Hinweise:
  * Webots sollte im allgemeinen nicht mit `$ sudo webots` gestartet werden.
  * Sollte Webots nicht starten oder in der Webots-Konsole eine Fehlermeldung zum Lizenzserver auftreten, dann kann man webots mit `$ sudo webots` ausführen um eine (ausführlichere) Fehlermeldung zu provozieren. Es öffent sich dann auch der Wizzard zur Eingabe des Benutzerpassworts für den Lizenzserver, falls das zuvor nicht passiert ist.
  * Sollten Verbinugsschwierigkeiten zum Lizenzserver auftreten, dann gibt es verschiedene Möglichkeiten für Gründe und Lösungen:
      1. Arbeiten in einem Netz mit Proxy (z.B.: Hochschulnetz): Offiziell sollte das möglich sein und keine Probleme verursachen, jedoch aus eigener Erfahrung ist der Betrieb von Webots hinter einem Proxy nicht immer fehlerfrei.
      1. Arbeiten hinter einer Firewall: So siehe folgeden [Forumseintrag](https://www.cyberbotics.com/forum?message=6634) und die dazugehörige [Anleitung zur Firewallkonfiguration](https://www.cyberbotics.com/doc/guide/webots-license-system)
      1. Arbeiten mit der Offlinelizenz: dazu siehe das [Forum](https://www.cyberbotics.com/forum?forum=5)
      1. Das Arbeiten mit Webots in ert, wenn man weder mit Proxy noch Firewall arbeitet, dann braucht man auch keine Offlinelizenz.
inigen Hochschulnetzen kann sich schwierig gestallten, da Proxy und Firewall meistens zentral konfiguriert und verwaltet werden. Als Webots-User hat man da selten oder gar keinen Einfluss darauf.

* Empfehlung:
Probleme werden minimiert, wenn man weder mit Proxy noch Firewall arbeitet, dann braucht man auch keine Offlinelizenz.
Sollten Proxy- und Firewall-Problme mit der Offlinelizenz umgangen worden sein, können später Probleme bei der Kommunikation zwischen Webots und Choregraphe auftreten, da diese über http mit einander kommunizieren.
Hier könnte eine Installation von Webots und Choregraphe lokal auf dem selben Rechner hilfreich sein.


## Deinstallation von Webots

Hier wird Deinstallation von Webots beschrieben, da man nach der Installation feststellen könnte,
dass man womöglich mit einer anderen Webots-Version besser bedient wäre.
Vor der Installation der neuen Version muss die alte Version komplett deinstalliert werden, sonst können weitere Probleme mit Webots auftreten.
Im Hersteller-Forum wird ausdrücklich auf die Deinstallation aller Instalationen verwiesen, bevor man eine neue Installation startet.

Da Webots, wie oben beschrieben, über ein Debianpaket installiert wurde,
kann es sehr einfach über die Softwareverwaltung des Linuxsystems deinstalliert werden mit.

Ausführliche Informationen zur Deinstallation mit dpkg, finden sich im [Ubuntuusers-Wiki](https://wiki.ubuntuusers.de/dpkg/)

Meistens reicht das ausführen von `dpkg` mit der Option `--purge`:

`$ sudo dpkg --purge webots`


