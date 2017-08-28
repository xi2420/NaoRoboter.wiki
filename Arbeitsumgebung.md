Zur Lösung der Aufgabe wird verschiedene Hardware und Software benötigt.


## Hardware

Wer von den offiziell unterstützten Hardware-Software-Kombinationen abweicht muss mit Problemen rechnen!

Für eine stabile Nutzung der Simulationssoftware Nao sind die [Hersteller-Anforderungen](https://www.cyberbotics.com/doc/guide/system-requirements?version=remidhum:reference_proto) an die Hardware zwingend zu beachten.

Durch Eingenversuch konnte im Rahmen dieser Arbeit bestätigt werden, dass mit einer integrierten Grafikkarte von Intel auf einem Laptop mit Linuxsystalb ist unbedingt darauf zu achten, dass alle Treiber aktuell sind und speziell unter Linux eine unterstütze Version genutzt wird, preäferiert mit Long Term Service.em Webots PRO nicht oder nur mit vielen Fehlermeldungen gestartet ist, obwohl die neusten Grafikkarten-Treiber installiert waren. Simulationen sind gescheitert.

Es empfiehlt sich an einem Rechner mit AMD oder NVIDIA Graphikkarte zu arbeiten, unabhängig vom Betriebssystem.
Probleme, die auftreten könnten, erfolgen meist durch die nicht vollständige oder nicht fehlerfreie Implementierung des OpenGL-Standards.

Eine gelungene Kurzbeschreibung bietet hier Wikipedia:

> Der OpenGL-Standard beschreibt etwa 250 Befehle, die die Darstellung komplexer 3D-Szenen in Echtzeit erlauben. Zudem können andere Organisationen (zumeist Hersteller von Grafikkarten) proprietäre Erweiterungen definieren.

> Die Implementierung des OpenGL-API erfolgt in der Regel durch Systembibliotheken, auf einigen Betriebssystemen auch als Teil der Grafikkarten-Treiber. Diese führen entsprechend Befehle der Grafikkarte aus, insbesondere müssen auf der Grafikkarte nicht vorhandene Funktionen durch die CPU emuliert werden.

Deshalb ist unbedingt darauf zu achten, dass alle Treiber aktuell sind und speziell unter Linux eine unterstütze Distribution genutzt wird, preäferiert mit Long Term Service.

Gute Hinweise zur unterstützter Hardware und geläufigen Problemen liefert das [Cyberbotics-Forum](https://www.cyberbotics.com/forum).

Es lohnt sich das [Cyberbotics-Forum](https://www.cyberbotics.com/forum) im Vorfeld zu besuchen, um bekannte Fehler zu vermeiden.

User mit Webots-Lizenzen können in diesem Forum Hilfe erbitten. Aus eigener Erfahrung, kann bestätigt werden, dass schnell geantwortet wird.

## Software (SW)

Im Rahmen dieser Arbeit wird mit der **Nao Version 2.1x** auf einem **Linux-System** gearbeitet.

Sowohl die Software für den Roboter, die Programmierumgebung Choregraphe als auch die Simulationssoftware Webots PRO sind beim Hersteller Alderdenbaran Robotics erhältlich. Eine Registrierung mit einer E-Mailadresse ist notwendig, um im Softwareshop die Softwarepakete und kostenlosen Testlizenzen zu erhalten. Softwarepakete gibt es sowohl für Linux, Windows als auch für OS X Systeme.

Auch Aldebaran bietet Hilfestellung bei Schwierigkeiten.
So gibt es beispielsweise eine Seite, die [bekannte Probleme mit Choregraphe](http://doc.aldebaran.com/2-1/software/choregraphe/troubleshooting.html) listet und [Tutorials](http://doc.aldebaran.com/2-1/software/choregraphe/tutos/index.html), die einen schnellen Einstieg in die Arbeitsumgebung bieten.

Wer an ein konkretes und einfachen Beispiel sucht, kann sich auf [Youtube](https://www.youtube.com/watch?v=Cci7SW0GZHs&list=PLhP1xO_lh8mR93uf4k6_on-qcJRHpgtT2) von Schülern erklären lassen, wie man bspw. mit Timelineboxen den Nao bewegt oder wie man Bewegung und Sprachausgaben koordiniert.

* Hinweis:
Aldebaran bietet einen Webots-Download an, der nicht dem aktuellsten Webots-Version entspricht.
Grund hierfür, ist eine mögliche noch nicht fehlerfreie Kommunikation zwischen Choregraphe und Webots PRO.
Dieser Hinweis stammt aus dem Webots-Forum, dort wird darauf hingewiesen, dass die Fehlerwahrscheinlichkeit geringer ist, wenn man die von Aldebaran angebotene Version installiert.

Im Rahmen dieser Arbeit wurde mit der **neuesten Webots-Version (8.6.0)** gearbeitet, da es am wenigsten Probleme mit der Hardware gab. Gelegentliche oder regelmäßige Naoqisim-Abstürze konnten mit reboot des Rechners gelöst oder umgangen werden.

`WARNING: naoqisim: The process crashed some time after starting successfully.`
`WARNING: 'naoqisim' controller crashed.`

[Choreographe (De-)Installationsanleitung](choreographeInstallation)

[Webots (De-)Installationsanleitung](webotsInstallation)

## Versionsverwaltung und Dokumentation

Versioniert wurde diese Arbeit lokal mit Git und global auf Github.

Die Dokumentation erfolgte in dem dazugehörigen GitHub-Wiki.

Da es sich hierbei um eine Projektarbeit handelt, wurde die Dokumenation im GitHub-Wiki als Ausarbeitung gewertet. Hierfür wurden die Markdown-Dateien des GitHub-Wikis zu PDf-Dateien konvertiert.

Dazu gibt es eine [Anleitung](https://github.com/xi2420/NaoRoboter/wiki/gitCheatSheet), wie das getan wurde, sowie eine kleine Übersicht im Umgang mit Git und GitHub.
