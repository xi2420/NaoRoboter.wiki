Zur Lösung der Aufgabe wird verschiedene Hardware und Software benötigt.


## Hardware

Im Rahmen dieser Arbeit wird mit der Nao Version 2.1x auf einem Linux-System gearbeitet.

Für eine stabile Nutzung der Simulationssoftware Nao sind die [Hersteller-Anforderungen](https://www.cyberbotics.com/doc/guide/system-requirements?version=remidhum:reference_proto) zu beachten.
Wer von den offiziell unterstützten Hardware-Software-Kombinationen abweicht muss mit Problemen rechnen.
Gute Hinweise liefert das [Cyberbotics-Forum](https://www.cyberbotics.com/forum).

Es lohnt sich das [Cyberbotics-Forum](https://www.cyberbotics.com/forum) im Vorfeld zu besuchen, um bekannte Fehler zu vermeiden.
User mit Webots-Lizenzen können in diesem Forum Hilfe erbitten. Aus eigener Erfahrung, kann bestätigt werden, dass schnell geantwortet wird.
orfeld zu besuchen, um bekannte Fehler zu vermeiden. User mit Webots-Lizenzen können in diesem Forum Hilfe erbitten. Aus eigener Erfahrung, kann bestätigt werden, dass schnell geantwortet wird.

Durch Eingenversuch konnte im Rahmen dieser Arbeit bestätigt werden, dass mit einer integrierten Grafikkarte von Intel auf einem Laptop mit Linuxsystem Webots nicht oder nur mit vielen Fehlermeldungen gestartet ist, obwohl die neusten Grafikkarten-Treiber installiert waren.
Durch Eingenversuch konnte im Rahmen dieser Arbeit bestätigt werden, dass mit einer integrierten Grafikkarte von Intel auf einem Laptop mit Linuxsystem Webots nicht oder nur mit vielen Fehlermeldungen gestartet ist, obwohl die neusten Grafikkarten-Treiber installiert waren.

## Software (SW)
Sowohl die Software für den Roboter, die Programmierumgebung Choregraphe als auch die Simulationssoftware Webots sind beim Hersteller Alderdenbaran Robotics erhältlich. Eine Registrierung mit einer E-Mailadresse ist notwendig, um im Softwareshop die Softwarepakete und kostenlosen Testlizenzen zu erhalten. Softwarepakete gibt es sowohl für Linux, Windows als auch OS X Systeme.

* Hinweis:
Aldebaran bietet einen Webots-Download an, der nicht dem aktuellsten entspricht.
Grund hierfür, ist eine mögliche noch nicht fehlerfreie Kommunikation zwischen Choregraphe und Webots.
Dieser Hinweis stammt aus dem Webots-Forum, dort wird darauf hingewiesen, dass die Fehlerwahrscheinlichkeit geringer ist, wenn man die von Aldebaran angebotene Version installiert.

Im Rahmen dieser Arbeit wurde mit der neuesten Webots-Version (8.6.0) gearbeitet, da es am wenigsten Probleme mit der Hardware gab. Gelegentliche oder regelmäßige Naoqisim-Abstürze konnten mit reboot gelöst werden.

`WARNING: naoqisim: The process crashed some time after starting successfully.`
`WARNING: 'naoqisim' controller crashed.`

* Hinweise zu den Anleitungen:
   1. Hier werden alle Installationsschritte auf einem Linux-System beschrieben.
   1. Vorangestellte "$" kennzeichnen Befehle die in der Konsole ausgefürt werden müssen.

[Choreographe (De-)Installationsanleitung](choreographeInstallation)

[Webots Installationsanleitung](webotsInstallation)


