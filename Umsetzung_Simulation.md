# Umsetzung der Simulation
TODO

## Der Bewegungsablauf

Es gibt so genannte [Predefined Postures](http://doc.aldebaran.com/2-1/family/robots/postures_robot.html). 
Dies sind von Aldebaran vorimplementierte Haltungen aus denen heraus weitere Bewegungen programmiert werden können.

Am naheliegendsten schien es aus der LyingBelly-Haltung in den Vierfüßlerstand zu gelangen.
Da aber die Programmierung und Simulation dieser Haltung fehlerhaft war, konnte hieraus keienerlei Weiterentwicklung stattfinden. Siehe dazu den [Simulationsmitschnitt](https://github.com/xi2420/NaoRoboter/).

Inspiriert durch einen [Simulationsmitschnitt auf Youtube](https://www.youtube.com/watch?v=hlWUQAEbpX0), kam man auf die Überlegung aus einer stehenden Position in den Vierfüßlerstand zu gelangen.

Um den Aufprall des Naos aus dem [Simulationsmitschnitt](https://www.youtube.com/watch?v=hlWUQAEbpX0) zu reduzieren, um schäden am Roboter zu vermeiden, sollte die Fallhöhe reduziert werden. Deshalb wurde die Crouch-Haltung als Start-Posture gewählt.

Hier bei gelangt der Nao aus einer stehenden Haltung in eine hockende. [Simulationsmitschnitt zur Crouch-Haltung](https://raw.githubusercontent.com/xi2420/NaoRoboter/master/MP4/naoCrouch.mp4)

Danach werden die Arme in der Crouch-Haltung nach vorne (bzw. vom Körper weg) gestreckt, um den Roboter abzufangen, sobald er sich nach vorne beugt, um auf die Knie zu gelangen.

Nach dem eine stabile Vierfüßler-Position eingenommen wurde, soll die Vorwärtsbewegung erfolgen.
Inspiration für die umgesetzte Krabbelbewegung kamen aus einigen Youtube-Videos:

* [Humanoid robot NAO crawling](https://www.youtube.com/watch?v=HKSqMgZHlRY)
* [Nao crawling](https://www.youtube.com/watch?v=hlWUQAEbpX0)
* [Crawling Nao robot learned by cpg-actor-critic](https://www.youtube.com/watch?v=6CtKSDQV9sw)

## Simulationsumgebung und Verbinden mit Choregraphe

Im Ramen dieser Arbeit wird die Implementierung mit Webots PRO simuliert, bevor die Implementierung auf den Nao übertragen wird.

Theoretisch sind auch andere Simulationsumgebungen denkbar, siehe hierfür die [Simulators SDK](http://doc.aldebaran.com/2-1/simulators/simulator_index.html)

Um nicht blind zu implementieren sollte man **vor dem Start** von Choregraphe die Simulationssoftware Webots starten.

Damit NAOqi und Choregraphe miteinander kommunizieren können, muss die Simulation zuerst in Webots gestartet werden.
Dies geschieht, falls es nicht schon automatisch beim Start passiert ist, durch das betätigen des Start-Pfeils, wie in der nachfolgenden Abbildungen dargestellt.

TODO

Nachdem in der Webots-Konsole die nachfolgende Information erscheint, kann Choregraphe mit Webots verbunden werden.

`[naoqisim] [I] 11281 core.naoqi: NAOqi is ready...`

`[naoqisim] [I] 11126 DcmLostPlugin: End decrease stiffness`

Bis diese Meldung kommt, kann gelegentlich etwas Zeit vergehen. 
Geduld, ein neustart des Programms verzögert das Problem nur, es ändert nichts.
Im Rahmen der Arbeit konnte nicht geklärt werden, wodurch diese Verzögerung eintraten.

Über das grüne Verbindungssymbol (siehe nachfolgende Abbildung) oder `Ctr+Sht+C` öffnet sich der Verbindungsdialog.

![Connect To Dialog in Choregraphe]( https://github.com/xi2420/NaoRoboter/blob/master/Screenshots/Choreographe/ConnectionWithWebots.png)

Über Doppelklick auf einen der gelisteten Nao-Roboter wird eine Verbindung zu diesem aufgemacht.

Der simulierte Webots-Roboter wird mit gestrichelten Linien dargestellt und trägt standardmäßig den Namen des Rechners, auf dem die Simulation läuft.

In der obigen Abbildung, heißt der Rechner in diesem Beispiel "workstation" und da der simulierte Nao local auf dem selben Rechner läuft wie Choregraphe, hat er den Zusatz ".local".

Über das grüne Play-Symbol in der Menüleiste (Siehe nachfolgende Abbildung) wird der Code auf den Nao übertragen, wenn zuvor ein echter Roboter ausgewählt wurde. Wenn ein simulierter Roboter ausgewählt wurde, so startet die Simulation.

![How to start simulation](https://github.com/xi2420/NaoRoboter/blob/master/Screenshots/Choreographe/StartSimulation.png)

Nach Beginn der Simulation kann diese jederzeit durch das nun rote Stoppzeichen (rechts neben Startsymbol) gestoppt werden.






