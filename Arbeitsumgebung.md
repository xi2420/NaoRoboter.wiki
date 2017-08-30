# Arbeitsumgebung

Die Arbeitsumgebung im Rahmen dieser Projektarbeit besteht aus verschiedenem Hardware- und Software-Komponenten.
Im Nachfolgenden soll ein Überblick geschaffen werden, welche Komponenten zum Einsatz kamen und was dabei beachtet werden muss.

## Der Nao

Die Firma "Aldebaran Robotics" stellte 2006 zum ersten mal den kleinen humanoiden Roboter Nao vor.
Technische Details und der Umgang mit dem Roboter werden im Kapitel "Umgang mit dem Nao" beschrieben.

Sowohl die Software für den Roboter, die Programmierumgebung Choregraphe als auch die Simulationssoftware Webots Pro sind beim Roboter-Hersteller Alderdenbaran Robotics erhältlich.

Im Rahmen dieser Arbeit wird mit der **NAOqi Version 2.1x** gearbeitet, Implementierung und Simulation erfolgen auf einem **Linux-System**, Ubuntu 16.04 LTS.

Eine Registrierung mit einer E-Mailadresse ist notwendig, um im Softwareshop die Softwarepakete und kostenlosen Testlizenzen zu erhalten. Softwarepakete gibt es sowohl für Linux, Windows als auch für OS X Systeme.


## Die Programmierumgebung Choregraphe

Programmiert wird der Nao über die Programmierumgebung Choregraphe 
Auch Aldebaran bietet Hilfestellung bei Schwierigkeiten.
So gibt es beispielsweise eine Seite, die [bekannte Probleme mit Choregraphe](http://doc.aldebaran.com/2-1/software/choregraphe/troubleshooting.ht## Die Programmierumgebung Choregraphe

Programmiert wird der Nao über die Programmierumgebung Choregraphe 
Auch Aldebaran bietet Hilfestellung bei Schwierigkeiten.
So gibt es beispielsweise eine Seite, die [bekannte Probleme mit Choregraphe](http://doc.aldebaran.com/2-1/software/choregraphe/troubleshooting.html) listet und [Tutorials](http://doc.aldebaran.com/2-1/software/choregraphe/tutos/index.html), die einen schnellen Einstieg in die Arbeitsumgebung bieten.

Wer an ein konkretes und einfachen Beispiel sucht, kann sich auf [Youtube](https://www.youtube.com/watch?v=Cci7SW0GZHs&list=PLhP1xO_lh8mR93uf4k6_on-qcJRHpgtT2) von Schülern erklären lassen, wie man bspw. mit Timelineboxen den Nao bewegt oder wie man Bewegung und Sprachausgaben koordiniert.

* Hinweis:
Aldebaran bietet einen Webots-Download an, der nicht dem aktuellsten Webots-Version entspricht.
Grund hierfür, ist eine mögliche noch nicht fehlerfreie Kommunikation zwischen Choregraphe und Webots Pro.
Dieser Hinweis stammt aus dem Webots-Forum, dort wird darauf hingewiesen, dass die Fehlerwahrscheinlichkeit geringer ist, wenn man die von Aldebaran angebotene Version installiert.

Im Rahmen dieser Arbeit wurde mit der **neuesten Webots-Version (8.6.0)** gearbeitet, da es am wenigsten Probleme mit der Hardware gab. Gelegentliche oder regelmäßige Naoqisim-Abstürze konnten mit reboot des Rechners gelöst oder umgangen werden.

`WARNING: naoqisim: The process crashed some time after starting successfully.`
`WARNING: 'naoqisim' controller crashed.`

[Choreographe (De-)Installationsanleitung](choreographeInstallation)

[Webots (De-)Installationsanleitung](webotsInstallation)
ml) listet und [Tutorials](http://doc.aldebaran.com/2-1/software/choregraphe/tutos/index.html), die einen schnellen Einstieg in die Arbeitsumgebung bieten.

Wer an ein konkretes und einfachen Beispiel sucht, kann sich auf [Youtube](https://www.youtube.com/watch?v=Cci7SW0GZHs&list=PLhP1xO_lh8mR93uf4k6_on-qcJRHpgtT2) von Schülern erklären lassen, wie man bspw. mit Timelineboxen den Nao bewegt oder wie man Bewegung und Sprachausgaben koordiniert.

* Hinweis:
Aldebaran bietet einen Webots-Download an, der nicht dem aktuellsten Webots-Version entspricht.
Grund hierfür, ist eine mögliche noch nicht fehlerfreie Kommunikation zwischen Choregraphe und Webots Pro.
Dieser Hinweis stammt aus dem Webots-Forum, dort wird darauf hingewiesen, dass die Fehlerwahrscheinlichkeit geringer ist, wenn man die von Aldebaran angebotene Version installiert.

Im Rahmen dieser Arbeit wurde mit der **neuesten Webots-Version (8.6.0)** gearbeitet, da es am wenigsten Probleme mit der Hardware gab. Gelegentliche oder regelmäßige Naoqisim-Abstürze konnten mit reboot des Rechners gelöst oder umgangen werden.

`WARNING: naoqisim: The process crashed some time after starting successfully.`
`WARNING: 'naoqisim' controller crashed.`

[Choreographe (De-)Installationsanleitung](choreographeInstallation)

[Webots (De-)Installationsanleitung](webotsInstallation)

## Die Simulationsumgebung Webots Pro

Die Simulationssoftware "Webots Pro" ermöglicht eine 3D-Simulation beliebig vieler Roboter in einer beliebig selbst definierten 3D-Umgebung. Zu beachten sind hierbei die Hardwareanforderungen. 

Für eine stabile Nutzung der Simulationssoftware Webots PRO sind die [Hersteller-Anforderungen](https://www.cyberbotics.com/doc/guide/system-requirements?version=remidhum:reference_proto) an die Hardware zwingend zu beachten.

Wer von den offiziell unterstützten Hardware-Software-Kombinationen abweicht muss mit Problemen rechnen!

Durch Eingenversuch konnte im Rahmen dieser Arbeit bestätigt werden, dass mit einer integrierten Grafikkarte von Intel auf einem Laptop mit Linuxsystem Webots PRO nicht oder nur mit vielen Fehlermeldungen gestartet ist, obwohl die neusten Grafikkarten-Treiber installiert waren. Simulationen sind gescheitert.
ie Programmierumgebung Choregraphe
Cyberbotics empfiehlt Webots Pro auf einem Rechner mit Im Rahmen dieser Arbeit wird mit der **Nao Version 2.1x** auf einem **Linux-System** gearbeitet.

Sowohl die Software für den Roboter, die Programmierumgebung Choregraphe als auch die Simulationssoftware Webots PRO sind beim Roboter-Hersteller Alderdenbaran Robotics erhältlich. Eine Registrierung mit einer E-Mailadresse ist notwendig, um im Softwareshop die Softwarepakete und kostenlosen Testlizenzen zu erhalten. Softwarepakete gibt es sowohl für Linux, Windows als auch für OS X Systeme.
AMD oder NVIDIA Graphikkarte zu installieren, unabhängig vom Betriebssystem.

Probleme, die auftreten könnten, erfolgen meist durch die nicht vollständige oder nicht fehlerfreie Implementierung des OpenGL-Standards.

Eine gelungene Kurzbeschreibung bietet hier Wikipedia:

> Der OpenGL-Standard beschreibt etwa 250 Befehle, die die Darstellung komplexer 3D-Szenen in Echtzeit erlauben. Zudem können andere Organisationen (zumeist Hersteller von Grafikkarten) proprietäre Erweiterungen definieren.

> Die Implementierung des OpenGL-API erfolgt in der Regel durch Systembibliotheken, auf einigen Betriebssystemen auch als Teil der Grafikkarten-Treiber.## Die Programmierumgebung Choregraphe

Programmiert wird der Nao über die Programmierumgebung Choregraphe 
Auch Aldebaran bietet Hilfestellung bei Schwierigkeiten.
So gibt es beispielsweise eine Seite, die [bekannte Probleme mit Choregraphe](http://doc.aldebaran.com/2-1/software/choregraphe/troubleshooting.html) listet und [Tutorials](http://doc.aldebaran.com/2-1/software/choregraphe/tutos/index.html), die einen schnellen Einstieg in die Arbeitsumgebung bieten.

Wer an ein konkretes und einfachen Beispiel sucht, kann sich auf [Youtube](https://www.youtube.com/watch?v=Cci7SW0GZHs&list=PLhP1xO_lh8mR93uf4k6_on-qcJRHpgtT2) von Schülern erklären lassen, wie man bspw. mit Timelineboxen den Nao bewegt oder wie man Bewegung und Sprachausgaben koordiniert.

* Hinweis:
Aldebaran bietet einen Webots-Download an, der nicht dem aktuellsten Webots-Version entspricht.
Grund hierfür, ist eine mögliche noch nicht fehlerfreie Kommunikation zwischen Choregraphe und Webots Pro.
Dieser Hinweis stammt aus dem Webots-Forum, dort wird darauf hingewiesen, dass die Fehlerwahrscheinlichkeit geringer ist, wenn man die von Aldebaran angebotene Version installiert.

Im Rahmen dieser Arbeit wurde mit der **neuesten Webots-Version (8.6.0)** gearbeitet, da es am wenigsten Probleme mit der Hardware gab. Gelegentliche oder regelmäßige Naoqisim-Abstürze konnten mit reboot des Rechners gelöst oder umgangen werden.

`WARNING: naoqisim: The process crashed some time after starting successfully.`
`WARNING: 'naoqisim' controller crashed.`

[Choreographe (De-)Installationsanleitung](choreographeInstallation)

[Webots (De-)Installationsanleitung](webotsInstallation)
 Diese führen entsprechend BefehlIm Rahmen dieser Arbeit wird mit der **Nao Version 2.1x** auf einem **Linux-System** gearbeitet.

Sowohl die Software für den Roboter, die Programmierumgebung Choregraphe als auch die Simulationssoftware Webots PRO sind beim Roboter-Hersteller Alderdenbaran Robotics erhältlich. Eine Registrierung mit einer E-Mailadresse ist notwendig, um im Softwareshop die Softwarepakete und kostenlosen Testlizenzen zu erhalten. Softwarepakete gibt es sowohl für Linux, Windows als auch für OS X Systeme.
e der Grafikkarte aus, insbesondere müssen auf der Grafikkarte nicht vorhandene Funktionen durch die CPU emuliert werden.

Deshalb ist unbedingt darauf zu achten, dass zur empfohlenen Hardware, alle Treiber aktuell sind und speziell unter Linux eine unterstütze Distribution genutzt wird, preäferiert mit Long Term Service (LTS).

Gute Hinweise zur unterstützter Hardware und geläufigen Problemen liefert das [Cyberbotics-Forum](https://www.cyberbotics.com/forum).

Es lohnt sich das [Cyberbotics-Forum](https://www.cyberbotics.com/forum) im Vorfeld zu besuchen, um bekannte Fehler zu vermeiden.

User mit Webots-Lizenzen können in diesem Forum Hilfe erbitten. Aus eigener Erfahrung, kann bestätigt werden, dass schnell geantwortet wird.

## Versionsverwaltung und Dokumentation

Versioniert wurde diese Arbeit lokal mit Git und global auf Github.

Die Dokumentation erfolgte in dem dazugehörigen GitHub-Wiki.

Da es sich hierbei um eine Projektarbeit handelt, wurde die Dokumenation im GitHub-Wiki als Ausarbeitung gewertet. Hierfür wurden die Markdown-Dateien des GitHub-Wikis zu PDf-Dateien konvertiert.

Dazu gibt es eine [Anleitung](https://github.com/xi2420/NaoRoboter/wiki/gitCheatSheet), wie das getan wurde, sowie eine kleine Übersicht im Umgang mit Git und GitHub.
