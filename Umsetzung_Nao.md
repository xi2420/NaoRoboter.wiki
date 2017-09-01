# Ergebnis: Umsetzung am Nao

Im Folgenden wird erklärt wie Nao und Choregraphe verbunden werden und das Projektergebnis wird vorgestellt.

## Verbinden von Choregraphe und Nao

Aldebaran hat eine [hilfreiche Anleitung](http://doc.aldebaran.com/2-1/software/choregraphe/connection_widget.html), wie man den Nao mit Choregrahe verbindet.
Weiter unten auf der verlinkten Seite findet man auch Hilfestellung bei Verbindungsfehlern oder Verbindungsproblmenen.

## Marvin krabbelt!

Der Roboter an dem die Umsetzung erfolgte heißt Marvin.

Nach erfolgreichem Verbinden von Choregraphe und Marvin, kann das Programm aus der Programmierumgebung heraus gestartet werden. Dazu betätigt man die Start-Schaltfläche, wie schon zuvor für die Simulation und siehe da, "Marvin krabbelt".

Die Simulation des Bewegungsablaufes ist sehr identisch zur den tatsächlichen Bewegungen des kleinen Roboters.

Es gibt Abweichungen in der Bewegungsgeschwindigkeit, damit war zu rechnen, da Webots Pro Schwierigkeiten hatte, die Bewegungen in Echtzeit zu berechnen. Die simulierten Bewegungen sind auch flüssiger als die tatsächlichen Bewegungen.

Daraus ergaben sich im Gespräch mit den Betreuern zwei Fragen:

1. Wie soll der Boden oder Untergrund beschaffen sein, auf dem Marvin sich fort bewegt?
   
   Je nach Untergrund, kommt Marvin besser oder schlechter vorwärts. Auf dem Teppichboden, hat er teilweise mit dem    Wiederstand zu kämpfen, während auf dem Tisch, er mit den Händen abgerutscht oder zu wenig halt hat.
 
   Recherchen zu geeigenten Untergründen, auf denen ein Nao Roboter sich fortbewegen kann, kamen zu keinem eindeutigen Ergebnis.

   Aus eigener Erfahrung und diversen Youtube-Videos nach zu urteilen, ist ein ebender, harter Untergrund einem weichen Untergrund vor zu ziehen.

   Als weicher Untergrund zählen Teppiche, Gummiböden oder -Matten, also alles wo der Roboter in gewisserweiße  einsinken kann. Harte Untergründe dagegen sind Tischplatten oder Böden aus Kunstoff oder Holz.

   Steinböden sind meistens zu glatt und bieten zu wenig gripp, weshalb der Nao dort zum rutschen kommt.

   Größere Kanten und Absätze im Untergrund sollten vermieden werden, damit die Gefahr des Sturzes oder "Festhängens" minimiert wird.

1. Gibt es die Möglichkeit den "grafischen Teil" von Webots zu umgehen, um die Kompatibilitäts-Schwierigkeiten mit der Grafikkarte zu umgehen.

   Nein, leider geht das nicht.
   Die Schwierigkeiten, die auftreten können, haben wenig bis nichts mit der Darstellung im Bildschirm zu tun.
   Bei verzögerter oder fehlerhafter (im Sinne der Bildqualität) Darstellung werden Warnungen ausgegeben, eine Simulation ist trotzdem möglich, sie ist lediglich verzögert oder "verpixelt". Das kann am Monitor liegen, an der Taktung der Grafikkarte oder Ähnliches.

   Schwierigkeiten, die eine Simulation unmöglich machen hingengen, sind auf fehlende, fehlerhafte oder unvollständige Implementierungen des OpenGL-Standards zurück zu führen, die vom Graphiktreiber zur Verfügung gestellt werden, deshalb ergibt sich hier die Abhängigkeit zur Grafikkarte.

  Scheinbar werden teilweise Berechnung auf der Grafikkarte ausgeführt, aber mindestens wird mit den Funktionen aus den genannten libries gerechnet.


Die im Kapitel Aufgabenanalyse identifizierten Aufgabenteile wurden alle umgesetzt:

1. Die Installation und Inbetriebnahme der Arbeitsumgebung, erfolgte und wurde duch die Anleitungen im Anhang dokumentiert. Somit erfolgte auch 
1. die Erstellung einer Detailierten Anwenderdokumentation zur Verwenundung und Installation der Arbeitsumgebung. 

1. Der Bewegungsablauf wurde im Kapitel "Umsetzung der Simulation - Der Bewegungsablauf" dokumentiert.

1. Die Implemeniterung und Simulation des Bewegungsablaufs, wurden in Form eines Git-Projekts dokumentiert.

## Ausblick

Als weiterführende Arbeit, könnte man den Bewegungsablauf optimieren, sodass Marvins Bewegungen flüßiger erfolgen.

Hierbei könnte das Arbeiten mit so genannten [Behavior layers](http://doc.aldebaran.com/2-1/software/choregraphe/panels/timeline_panel.html) helfen. Durch "Behavior layers" können mehrere Bewegungen, so genannte "behaviour keyframes" (sequenzielle organisierte Bewegungen), zeitgleich ausgeführt werden und ergeben dadurch einen flüssigere Bewegung.

Kapitel : Simulation vs. Realität

TODO

Eine Vermutung ist, da es verschiedene Naos mit leicht abweichenden Abmessungen gibt, siehe hierfür die [Aldebaran-Dokumentation](http://doc.aldebaran.com/2-1/family/robots/dimensions_robot.html), dass die Maße des im Rahmen dieser Arbeit genutzten Naos nicht den Maßen des simulierten Naos entsprechen und deshlab sich die Füße im Weg sthen.

TODO: Konnte (nicht) bestätigt werden

Eine andere Vermutung ist, dass der Simulierte Nao sich anders verhällt als der Reale, da die Implementierung der Beispielwelt nicht vollständig oder fehlerfrei ist und sich daher Differenzen im Verhalten ergeben.

TODO
