# Arbeitsumgebung

Die Arbeitsumgebung im Rahmen dieser Projektarbeit besteht aus verschiedenem Hardware- und Software-Komponenten.
Im Nachfolgenden soll ein Überblick geschaffen werden, welche Komponenten zum Einsatz kommen und was dabei beachtet werden muss.

Innerhalb dieses Dokuments wird auf wichtige Homepageseiten und Dokumentationen verlinkt, sodass man die aktuellsten Informationen auf anhieb bei den Herstellern und Entwicklern finden kann.
Dies soll ein schnelles Einarbeiten und Zurechtfinden innerhalb der einzelnen Dokumentationen für zukünftiger Weiterentwicklung dieser Projektarbeit dienen.

Es wird hier explizit darauf verzichtet, alle kompatiblen Hardware und Software Konstallationen zu nennen oder alle Hardwareanforderungen der Hersteller und Entwickler zu listen, da sich zukünftig Änderungen ergeben können und diese beim Hersteller zu suchen sind. 

## Der Nao

Die Firma "Aldebaran Robotics" stellte 2006 zum ersten mal den humanoiden Roboter Nao vor.
Die für diese Arbeit notwendigen technischen Details und der Umgang mit dem Roboter werden im Kapitel [Umgang mit dem Nao](https://github.com/xi2420/NaoRoboter/wiki/Nao) beschrieben.

## Die Programmierumgebung Choregraphe

Programmiert wird der Nao über die Programmierumgebung Choregraphe.

Sowohl die Software für den Roboter, die Programmierumgebung Choregraphe als auch die Simulationssoftware Webots Pro sind beim Roboter-Hersteller Alderdenbaran Robotics erhältlich.

Dies ist der Link zu den [Hardware-Anforderungen der Choregraphe-Entwickler](http://doc.aldebaran.com/2-4/software/choregraphe/installing.html#desktop-installation). 
 Hardware¶

Im Rahmen dieser Arbeit wird mit der **NAOqi Version 2.1x** gearbeitet, Implementierung und Simulation erfolgen auf einem **Linux-System**, Ubuntu 16.04 LTS.

* Hinweis: 

  * Das nachfolgende Dokument setzt sich ausschließlich mit der Nutzung von Choregraphe auf einem **Linux-System** auseinander.

  * Aus einem Autonome-Systeme-Labor-Protokoll aus dem Wintersemester 2014, geht hervor, dass ein Projekt existiert, die sich mit der Installation und Anwendung von Choregraphe auf einem Windows-System befasst. Weitere Informationen dazu, sind dem zugehörigen Autonome-Systeme-Labor-Protokoll zu entnehmen.

Eine Registrierung mit einer E-Mailadresse ist unabhängig vom Betriebsystem notwendig, um im Softwareshop die Softwarepakete und kostenlosen Testlizenzen zu erhalten. 

Softwarepakete und Dokumantationen gibt es sowohl für Linux, Windows als auch für OS X Systeme.

Bei Schwierigkeiten bezüglich Installation und Nutzung bietet Aldebaran Hilfestellung.
So gibt eine Homepageseite , die [bekannte Probleme mit Choregraphe](http://doc.aldebaran.com/2-1/software/choregraphe/troubleshooting.html) listet und [Tutorials](http://doc.aldebaran.com/2-1/software/choregraphe/tutos/index.html), die einen schnellen Einstieg in die Arbeitsumgebung bieten.

Wer ein konkretes und einfachen Anwendungsbeispiel sucht, kann sich auf [Youtube](https://www.youtube.com/watch?v=Cci7SW0GZHs&list=PLhP1xO_lh8mR93uf4k6_on-qcJRHpgtT2) von Schülern erklären lassen, wie man bspw. mit Timelineboxen den Nao bewegt oder wie man Bewegung und Sprachausgaben koordiniert.

Im Anhang finden sich [Anleitungen zur (De-)Installation von Choregrahe](choreographeInstallation)

## Die Simulationsumgebung Webots Pro 8

Die Simulationssoftware "Webots Pro 8", kurz Webots Pro oder Webots, eine Simulationssoftware des Herstellers Cyberbotics. Wbots Pro ermöglicht eine 3D-Simulation beliebig vieler Roboter in einer beliebig selbst definierten 3D-Umgebung. Zu beachten sind hierbei die Hardwareanforderungen. 

* Hinweis:
Aldebaran bietet einen Webots-Download an, der nicht dem aktuellsten Webots-Version entspricht.
Grund hierfür, ist eine mögliche noch nicht fehlerfreie Kommunikation zwischen Choregraphe und Webots Pro.
Dieser Hinweis stammt aus dem Webots-Forum, dort wird darauf hingewiesen, dass die Fehlerwahrscheinlichkeit geringer ist, wenn man die von Aldebaran angebotene Version installiert.

Es ist mit Verzögerungen bei der Installation zu rechnen, wenn man nicht vorher die [Hardware-Anforderungen der Entwickler](https://www.cyberbotics.com/doc/guide/system-requirements?version=remidhum:reference_proto) zwingend zu beachten.

Wie bereits erwähnt, sowohl die Software für den Roboter, die Programmierumgebung Choregraphe als auch die Simulationssoftware Webots Pro sind beim Roboter-Hersteller Alderdenbaran Robotics erhältlich.

Bei der Vorbereitung und Installation der Arbeitsumgebung war im Vorfeld nicht ersichtlich, dass es auch andere Webots Versionen gibt, die von Cyberbotics angeboten werden und auch nicht, dass es noch weitere Hardwareanforderungen gibt, außer denen, die in der [Dokumentaiton von Aldebaran Robotics für Choregraphe](http://doc.aldebaran.com/2-4/software/choregraphe/installing.html#desktop-installation) genannt werden.

Einen kleinen Hinweis gab, der nachfolgende Vermerk:

> A computer connected to a WiFi access point, with:

> 1.5 GHz CPU

> 512 MB RAM

> a** certified OpenGL graphics card**

Für eine stabile Nutzung der Simulationssoftware Webots Pro sind die [Hardware-Anforderungen der Entwickler](https://www.cyberbotics.com/doc/guide/system-requirements?version=remidhum:reference_proto) zwingend zu beachten.

Wer von den offiziell unterstützten Hardware-Software-Kombinationen abweicht, muss mit Problemen rechnen!

* Hinweis: 

  * Das nachfolgende Dokument setzt sich ausschließlich mit Webot Pro 8 auf einem **Linux-System** auseinander.

  * Aus einem Autonome-Systeme-Labor-Protokoll aus dem Wintersemester 2014, geht hervor, dass es eine Gruppe gab, die sich mit der Installation und Anwendung von Webot Pro 8 auf einem Windows-System auseinender gesetzt hat. Weitere Informationen dazu, sind dem zugehörigen Autonome-Systeme-Labor-Protokoll zu entnehmen.

Durch Eingenversuch konnte im Rahmen dieser Arbeit bestätigt werden, dass mit einer integrierten Grafikkarte von Intel auf einem Laptop mit Linuxsystem Webots PRO nicht oder nur mit vielen Fehlermeldungen gestartet ist, obwohl die neusten Grafikkarten-Treiber installiert waren. Simulationen sind gescheitert.

Cyberbotics empfiehlt Webots Pro auf einem Rechner mit AMD oder NVIDIA Graphikkarte zu installieren, unabhängig vom Betriebssystem.

Probleme, die auftreten könnten, erfolgen meist durch die nicht vollständige oder nicht fehlerfreie Implementierung des OpenGL-Standards.

Eine gelungene Kurzbeschreibung bietet hier Wikipedia:

> Der OpenGL-Standard beschreibt etwa 250 Befehle, die die Darstellung komplexer 3D-Szenen in Echtzeit erlauben. Zudem können andere Organisationen (zumeist Hersteller von Grafikkarten) proprietäre Erweiterungen definieren.

> Die Implementierung des OpenGL-API erfolgt in der Regel durch Systembibliotheken, auf einigen Betriebssystemen auch als Teil der Grafikkarten-Treiber. Diese führen entsprechend Befehle der Grafikkarte aus, insbesondere müssen auf der Grafikkarte nicht vorhandene Funktionen durch die CPU emuliert werden.

Deshalb ist unbedingt darauf zu achten, dass zur empfohlenen Hardware, alle Treiber aktuell sind und speziell unter Linux eine unterstütze Distribution genutzt wird, präferiert mit Long Term Service (LTS).

Gute Hinweise zur unterstützter Hardware und geläufigen Problemen liefert das [Cyberbotics-Forum](https://www.cyberbotics.com/forum).

Es lohnt sich das [Cyberbotics-Forum](https://www.cyberbotics.com/forum) im Vorfeld zu besuchen, um bekannte Fehler zu vermeiden.

User mit Webots-Lizenzen können in diesem Forum Hilfe erbitten. Aus eigener Erfahrung, kann bestätigt werden, dass schnell geantwortet wird.

Im Rahmen dieser Arbeit wurde mit der **neuesten Webots-Version (8.6.0)** gearbeitet, da es am wenigsten Probleme mit der Hardware gab. Gelegentliche oder regelmäßige Naoqisim-Abstürze können mit Neustart des Rechners, was zum killen des abgestürtzen Prozesses führt, gelöst oder umgangen werden.

Leider konnte im Rahmen dieser Arbeit der Prozess nicht identifiziert werden, deshalb ist der Neustart nötig.

`WARNING: naoqisim: The process crashed some time after starting successfully.`
`WARNING: 'naoqisim' controller crashed.`

Im Anhang finden sich [Anleitungen zur (De-)Installation von Webots Pro](webotsInstallation).

Diese Anleitungen enthalten auch Anhaltspunkte und Hinweise bei Installationsproblemen mit möglichen Lösungsvorschlägen. Die dort beschriebenen Hinweise, sind teilweise eigene Erkentnisse, die im Laufe des Installationsprozesses erarbeitet wurden.

Der wichtigkeithalber sei hier nochmals erwähnt, wer von den offiziell unterstützten Hardware-Software-Kombinationen abweicht, muss mit Problemen rechnen!


## Versionsverwaltung und Dokumentation

Versioniert wurde diese Arbeit lokal mit Git und global auf Github.

Die Dokumentation erfolgte in dem dazugehörigen GitHub-Wiki.

Dazu ist eine [Anleitung](https://github.com/xi2420/NaoRoboter/wiki/gitCheatSheet) im Anhang zu finden, die eine kleine Übersicht im Umgang mit Git und GitHub bietet.

