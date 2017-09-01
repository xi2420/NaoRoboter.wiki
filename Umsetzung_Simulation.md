# Implementierung und Simulation

Im nachfolgenden Kapitel wird der Bewegungsablauf definiert, so wie der Simulationsvorgang und die Implementierung beschrieben.

## Der Bewegungsablauf

Es gibt so genannte [Predefined Postures](http://doc.aldebaran.com/2-1/family/robots/postures_robot.html). 
Dies sind von Aldebaran vorimplementierte Haltungen aus denen heraus weitere Bewegungen programmiert werden können.

Am naheliegendsten schien es aus der LyingBelly-Haltung in den Vierfüßlerstand zu gelangen.
Da aber die Programmierung und Simulation dieser Haltung fehlerhaft war, konnte hieraus keienerlei Weiterentwicklung stattfinden. Siehe dazu den [Simulationsmitschnitt](https://github.com/xi2420/NaoRoboter/).

Inspiriert durch einen [Simulationsmitschnitt auf Youtube](https://www.youtube.com/watch?v=hlWUQAEbpX0), kam man auf die Überlegung aus einer stehenden Position in den Vierfüßlerstand zu gelangen.

Um den Aufprall des Naos aus dem [Simulationsmitschnitt](https://www.youtube.com/watch?v=hlWUQAEbpX0) zu reduzieren, um schäden am Roboter zu vermeiden, sollte die Fallhöhe reduziert werden. Deshalb wurde die Crouch-Haltung als Start-Posture gewählt.

Hier bei gelangt der Nao aus einer stehenden Haltung in eine Hockende. [Simulationsmitschnitt zur Crouch-Haltung](https://raw.githubusercontent.com/xi2420/NaoRoboter/master/MP4/naoCrouch.mp4)

Danach werden die Arme in der Crouch-Haltung nach vorne (bzw. vom Körper weg) gestreckt, um den Roboter abzufangen, sobald er sich nach vorne beugt, um auf die Knie zu gelangen.

Nach dem eine stabile Vierfüßler-Position eingenommen wurde, soll die Vorwärtsbewegung erfolgen.
Inspiration für die umgesetzte Krabbelbewegung kamen aus einigen Youtube-Videos:

* [Humanoid robot NAO crawling](https://www.youtube.com/watch?v=HKSqMgZHlRY)
* [Nao crawling](https://www.youtube.com/watch?v=hlWUQAEbpX0)
* [Crawling Nao robot learned by cpg-actor-critic](https://www.youtube.com/watch?v=6CtKSDQV9sw)



## Simulationsumgebung und Verbinden mit Choregraphe

Im Rahmen dieser Arbeit wird die Implementierung mit Webots Pro simuliert, bevor die Implementierung auf den Nao übertragen wird.

Theoretisch sind auch andere Simulationsumgebungen denkbar, siehe hierfür die [Simulators SDK](http://doc.aldebaran.com/2-1/simulators/simulator_index.html)

Generell kann mit Webots Pro mehr als nur ein Nao simuliert werden und es können ganze Landschaftsaufbauten modeliert werden, in denen sich beliebige und beliebig viele Roboter bewgen lassen.

Um einen einzelnen Nao Roboter zu simulieren, braucht man ein Modell des Naos in Webots.
Für diese Arbeit wurde das Modell einer vorgefertigten Beispielwelt gewählt.
Diese und andere findet man, wie in der [Aldebaran-Dokumentation](http://doc.aldebaran.com/2-1/software/webots/webots_index.html) beschrieben unter `File -> Open Sample World... -> robots/aldebaran/nao.wbt`

Im Rahmen dieser Arbeit wurde ein Nao V5.0 der Bauart H25 genutzt, welcher im genannten Modell implementiert ist.
In dem Modell, steht ein einzelner Nao auf einem gekachelten Untergrund. Diese Kacheln waren für die Implementierung sehr hilfreich, da über diese Kacheln die Bewegungsgeschwindikeit und -Richtung visuell wahrnehmbar werden.

Um nicht blind zu implementieren sollte man **vor dem Start** von Choregraphe die Simulationssoftware Webots starten.

Damit die NAOqi und Choregraphe miteinander kommunizieren können, muss die Simulation zuerst in Webots gestartet werden.

Dies geschieht, falls es nicht schon automatisch beim Start passiert ist, durch das betätigen des Start-Pfeils, wie in der nachfolgenden Abbildungen dargestellt. 

Die Schaltfläche mit den zwei rotierenden Pfeilen als Icon, dient zum Neustart der Simulation.

![start Simulation](https://github.com/xi2420/NaoRoboter/blob/master/Screenshots/WebotsSimulationPaused.png)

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

## Implementierung

Bewegungen werden im Rahmen dieser Arbeit in Choregraphe grafisch Programmiert.

Eine kurze Einführung anhand eines einfachen Beispiels, findet man im [Internet](https://www.youtube.com/watch?v=Cci7SW0GZHs&list=PLhP1xO_lh8mR93uf4k6_on-qcJRHpgtT2).

Im Nachfolgenden, werden die verwendeten Boxen, wie sie eingebunden werden und ihre Funktionen beschrieben.

Für die oben beschriebene Crouch-Haltung findet man, wie im nachfolgender Abbildung gezeigt, im Fenster 
`Box libaries -> advances -> Motions `
die "Goto Posture"-Box.

![Go To Posture](https://github.com/xi2420/NaoRoboter/blob/master/Screenshots/gotoposture.png)

Diese Box zieht man sich in das Hauptfenster. Mit Rechtsklick der Maus, kann der über "Edit Box", der angzeigte Name der Box geändert werden. 

Mit Klick auf das kleine Schraubenschlüsselsymbol, siehe nachfolgende Abbildung, kann die Position ausgewählt werden, die der Nao einnehmen soll. Für den geplanten Bewegungsablauf, wurde die Crouch-Haltung gewählt.

Wichtige Besonderheiten, dieser "Goto Posture"-Box, die hier genutzt werden:

   1. Der Nao kommt aus fast jeder beliebigen Position, in die gewählte Haltung
   1. Diese Haltungen sind vordefiniert und können jeder Zeit eingesetzt werden
 
* Hinweise:
  1. Webots kann den Bewegungsablauf bis zur gewünschten Haltung nicht immer simulieren.
     In diesem Fall, ist das nicht problematisch, da die "Goto Posture"-Box zu Beginn des implementierten Bewegungsablaufes verwendet wird. Ein Neustart der Simulation und ein erneutes Verbinden mit Choregraphe reicht um die vollständige Simulation des Bewegungsablaufs neuzustarten.
   
  1. Es kann passieren, dass der Nao beim Berechnen des Bewegungsablaufs von der beliebigen Startposition in die gewünschte Haltung länger braucht oder sogar keinen Bewegungsablauf findet. Dies kann behoben werden, in dem der Nao bewegt (hin gesetzt/gelegt) und die Programmübertragung neu gestartet wird. Siehe hierzu auch das Kapitel "Verbinden von Choregraphe und Nao".

![edit Posture](https://github.com/xi2420/NaoRoboter/blob/master/Screenshots/editPosture.png)

Verbunden werden die einzelnen Boxen, durch Ziehen (halten der rechten Maustaste) von Verbinungslinien.
Dabei sind, wie in der folgenden Abbildung zu sehen, die schwarzen Dreiecke die Bewegungseingänge und die schwarzen Dreiecke mit den roten Balken sind die Bewegungsausgänge. So werden beispielsweise am Ende der Crouch-Box, alle Gelenkpositionen als Startpositionen für die nächste Box weiter gegeben.

![connecting boxes](https://github.com/xi2420/NaoRoboter/blob/master/Screenshots/choregraphConnectingBoxes.png)

Für alle weiteren Bewegungsabläufe wurden [Timeline-Boxen](http://doc.aldebaran.com/2-1/software/choregraphe/panels/timeline_panel.html), verwendet. Diese ermöglichen das nutzen von "behaviour keyframes" (sequenzielle organisierte Bewegungen), die hinter einander ausgeführt werden können. Mit so genannten "Behavior layers", lassen sich diese Keyframes zeitgleich ausgeführt werden, siehe dazu auch das Kapitel "Ausblick".

Die Bewegungen innerhalb eines Keyframes, werden definiert, indem die Winkel der Gelenke im graphischen Editor, wie in der folgenden Abbildung gezeigt, per Schieberegler verädert werden.

![Screenshot](https://github.com/xi2420/NaoRoboter/blob/master/Screenshots/Screenshot2017-08-11.png)

* Hinweise:
  * Timeline-Boxen können kopiert und so wieder verwendet werden.

  * Keyframes können einzeln oder als komplette Timeline gespiegelt werden.

## Konventionen im Code

Die Implementierung ist derart klein schrittig umgesetzt worden, dass teilweise pro Timeline-Box nur eine Bewegung erfolgt.

Durch Kopieren der Boxen, wurden sie wieder verwendet.
Boxen mit gleichem Namen, sind in der Implemntierung zu dieser Projektarbeit immer identisch.

Unterscheidet sich der Name einer Timeline-Box lediglich in der Präposition (Beispiel: rechts/links oder R/L), so handelt sich dabei um gespiegelte Boxen. Wenn beispielsweise in der einen Box der linke Fuß bewegt wird, so wird in der dazugehörigen gespigelten Box, der rechte Fuß bewegt. Der Bewegungsablauf der beiden Boxen ist dabei der selbe nur eben seitengespigelt.

Nun folgt eine Listung der verwendeten Boxen in der finalen Implementierung und was sich dahinter verbirgt.

* "Crouch", Box-Typ: Goto Posture-Box
  Nao nimmt eine Hockende Haltung ein.

* "Stretching arms", Box-Typ: Timeline-Box
  Nao strekt die Arme von sich.

* "Kneel down", Box-Typ: Timeline-Box
  Nao kippt vorne über in einen stabilen Vierfüßlerhaltung.

* "Legs", Box-Typ: Timeline-Box 
  Beine werden für die Krabbelbewegung Postitioniert. 

* "Arm rotation", Box-Typ: Timeline-Box
  Die Arme werden für die Krabbelbewegung Postitioniert.

* "Bending {L|R} Arm", Box-Typ: Timeline-Box 
  Hier wird das Beugen des rechten bzw. der linke Arms ausgeführt.

* "Stretching {L|R} Arm", Box-Typ: Timeline-Box 
  Der rechte bzw. linke Arm wird gestreckt.

* "{L|R} Leg", Box-Typ: Timeline-Box
  Das rechte bzw. linke Bei bewegt sich nach vorne.