Zur Lösung der Aufgabe wird verschiedene Hardware und Software benötigt.


## Hardware

Im Rahmen dieser Arbeit wird mit der Nao Version 2.1x auf einem Linux-System gearbeitet.

Für eine stabile Nutzung der Simulationssoftware Nao sind die [Hersteller-Anforderungen](https://www.cyberbotics.com/doc/guide/system-requirements?version=remidhum:reference_proto) zu beachten.

Durch Eingenversuch konnte im Rahmen dieser Arbeit bestätigt werden, dass mit einer integrierten Grafikkarte von Intel auf einem Linuxsystem Webots nicht oder nur mit vielen Fehlermeldungen gestartet ist, obwohl die neusten Treiber installiert waren.

## Software (SW)
Sowohl die Software für den Roboter, die Programmierumgebung Choregraph als auch die Simulationssoftware Webots sind beim Hersteller Alderdenbaran Robotics erhältlich. Eine Registrierung mit einer E-Mailadresse ist notwendig, um im Softwareshop die Softwarepakete und kostenlosen Testlizenzen zu erhalten. Softwarepakete gibt es sowohl für Linux, Windows als auch OS X Systeme.

* Hinweis:
Aldebaran bietet einen Webots-Download an, der nicht dem aktuellsten entspricht.
Grund hierfür, ist eine mögliche noch nicht fehlerfreie Kommunikation zwischen Choregraphe und Webots.
Dieser Hinweis stammt aus dem Webots-Forum, dort wird darauf hingewiesen, dass die Fehlerwahrscheinlichkeit geringer ist, wenn man die von Aldebaran angebotene Version installiert.

Im Rahmen dieser Arbeit wurde mit der neuesten Webots-Version (8.6.0) gearbeitet, da es am wenigsten Probleme mit der Hardware gab. Gelegentliche Naoqisim-Abstürze konnten mit reboot gelöst werden.

`WARNING: naoqisim: The process crashed some time after starting successfully.`
`WARNING: 'naoqisim' controller crashed.`

Alle Hersteller-Anleitungen von Aldebaran sind immer auch für alle Betriebssysteme.

[Choreographe Installationsanleitung](choreographeInstallation)

[Webots Installationsanleitung](webotsInstallation)


