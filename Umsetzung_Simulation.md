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

Um einen einzelnen Nao Roboter zu simulieren, sucht man, wie in der [Aldebaran-Dokumentation](http://doc.aldebaran.com/2-1/software/webots/webots_index.html) beschrieben unter `File -> Open Sample World... -> robots/aldebaran/nao.wbt`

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

## Simulation vs. Realität

Im folgenden werden die im Rahmen dieser Arbeit aufgetretenen Abweichungen zwischen der Simulation und der Ralität analysiert und die darausfolgenden Konsequenzen beschrieben uund erklärt.

Wie bereits beschrieben Webots kann den Bewegungsablauf bis zur gewünschten "Predefined Posture" nicht immer simulieren. Die LyingBelly-Haltung konnte beispielsweise gar nicht simuliert werden. 
Ein Eigenversuch bestätigte, dass der Nao dennoch dazu in der Lage ist, diese Haltungen ein zu nehmen.

Eine weitere Schwierigkeit ergab sich beim Strecken der Füße, nachdem der simulierte Nao im Viefüßlerstand angekommen ist. In der Simulation, standen sich die Füße im Weg. Streckte man also Naos Füße, verlor er sein Gleichgewicht und viel auf die Unterarme. Der reale Nao verlor nicht sein Gleichgewicht.

Eine Vermutung ist, da es verschiedene Naos mit leicht abweichenden Abmessungen gibt, siehe hierfür die [Aldebaran-Dokumentation](http://doc.aldebaran.com/2-1/family/robots/dimensions_robot.html), dass die Maße des im Rahmen dieser Arbeit genutzten Naos nicht den Maßen des simulierten Naos entsprechen und deshlab sich die Füße im Weg sthen.

TODO: Konnte (nicht) bestätigt werden

Eine andere Vermutung ist, dass der Simulierte Nao sich anders verhällt als der Reale, da die Implementierung der Beispielwelt nicht vollständig oder fehlerfrei ist und sich daher Differenzen im Verhalten ergeben.

TODO


## Fazit: Simulation vs. Realität

Um unnötige Schäden und Abnutzungen am Nao zu minimieren oder gar zu vermeiden, ist eine Simulation sehr wichtig.
Für den konkreten Bewegungsablauf innerhalb dieser Arbeit, war er besonders am Übergang von Crunch-Haltung zum Vierfüßlerstand  unabdingbar, da durch die Simulation bewertet werden konnte, dass dieser Sturz dem Nao zuzumuten ist.

Die Simulation ist auch sehr hilfreich, um ein Gespühr und Verständnis für die Bewegungen und Bewegungsabläufe des Roboters zu erlangen.

Die Implementierung mit Simulation erfolgt im ersten Moment auch schneller als die direkte Implementierung am Nao:
* Man sieht direkt welche Auswirkungen eine Bewegung hat, ohne permanentes neuübertragen des Codes auf den Nao.
* Der simulierte Nao hat keinen Akku, den man unter Zeitaufwand laden muss usw.


Nach dem eine erste Implementierung zur Simulation vorliegt, die dem Nao zuzumuten ist, empfiehlt sich 



