# Ergebnis: Umsetzung am Nao

Im Folgenden wird erklärt wie Nao und Choregraphe verbunden werden und das Projektergebnis wird vorgestellt.

## Verbinden von Choregraphe und Nao

Aldebaran hat eine [hilfreiche Anleitung](http://doc.aldebaran.com/2-1/software/choregraphe/connection_widget.html), wie man den Nao mit Choregrahe verbindet.
Weiter unten auf der verlinkten Seite findet man auch Hilfestellung bei Verbindungsfehlern oder Verbindungsproblmenen.

## Marvin krabbelt!

Der Roboter an dem die Umsetzung erfolgte heißt Marvin.

Nach erfolgreichem Verbinden von Choregraphe und Marvin, kann das Programm aus der Programmierumgebung heraus gestartet werden. Dazu betätigt man die Start-Schaltfläche, wie schon zuvor für die Simulation und siehe da, "Marvin krabbelt".

## Simulation vs. Realität

Im folgenden werden die im Rahmen dieser Arbeit aufgetretenen Abweichungen zwischen der Simulation und der Ralität analysiert beschrieben und erklärt.

Wie bereits beschrieben Webots, kann den Bewegungsablauf bis zur gewünschten "Predefined Posture" nicht immer simulieren. Die LyingBelly-Haltung konnte beispielsweise gar nicht simuliert werden. 
Ein Eigenversuch bestätigte, dass der Nao dennoch dazu in der Lage ist, diese Haltungen einzunehmen.

Eine weitere Schwierigkeit ergab sich beim Strecken der Füße, nachdem der simulierte Nao im Viefüßlerstand angekommen ist. In der Simulation, standen sich die Füße im Weg. Streckte man also Naos Füße, verlor er sein Gleichgewicht und viel auf die Unterarme. Der reale Nao verlor nicht sein Gleichgewicht.

Eine Vermutung ist, da es verschiedene Naos mit abweichenden Abmessungen gibt, siehe hierfür die [Aldebaran-Dokumentation](http://doc.aldebaran.com/2-1/family/robots/dimensions_robot.html), dass die Maße des im Rahmen dieser Arbeit genutzten Naos nicht den Maßen des simulierten Naos entsprechen und deshlab sich die Füße im Weg sthen.

Durch die [Typbeschreibungen durch Aldebaran](http://doc.aldebaran.com/2-1/family/body_type.html) konnte Marvin als ein Nao V5.0 identifiziert werden.

Wie im folgenden Screenshot zu sehen ist, wurde in der simulierten Beispielwelt der Nao V5.0, der Bauart H25 modeliert. 

![Screenshot](https://github.com/xi2420/NaoRoboter/blob/master/Screenshots/Screenshot2017-08-11.png)

Daraus folgt, die Vermutung, dass die Modelierung des Nao V5.0 H25 fehlerhaft oder zumindest nicht vollständig ist. Dieser Frage wurde im Rahmen dieser Arbeit aus Zietgründen nicht weiter nach gegeangen. 

Desweiteren gibt es Abweichungen in der Bewegungsgeschwindigkeit, damit war zu rechnen, da Webots Pro Schwierigkeiten hatte, die Bewegungen in Echtzeit zu berechnen, was auf die Grafikkartentreiber zurück zu führen ist. Die simulierten Bewegungen sind auch flüssiger als die tatsächlichen Bewegungen.

Daraus ergaben sich im Gespräch mit den Betreuern zwei Fragen:

1. Wie soll der Boden oder Untergrund beschaffen sein, auf dem Marvin sich fort bewegt?
   
   Je nach Untergrund, kommt Marvin besser oder schlechter vorwärts. Auf dem Teppichboden, hat er teilweise mit dem    Wiederstand zu kämpfen, während auf dem Tisch, er mit den Händen abgerutscht oder zu wenig halt hat.
 
   Recherchen zu geeigenten Untergründen, auf denen ein Nao Roboter sich fortbewegen kann, kamen zu keinem eindeutigen Ergebnis.

   Aus eigener Erfahrung und diversen Youtube-Videos nach zu urteilen, ist ein ebender, harter Untergrund einem weichen Untergrund vor zu ziehen.

   Als weicher Untergrund zählen Teppiche, Gummiböden oder -Matten, also alles wo der Roboter in gewisserweiße  einsinken kann. Harte Untergründe dagegen sind Tischplatten oder Böden aus Kunstoff oder Holz.

   Steinböden sind meistens zu glatt und bieten zu wenig gripp, weshalb der Nao dort zum rutschen kommt.

   Größere Kanten und Absätze im Untergrund sollten vermieden werden, damit die Gefahr des Sturzes oder "Festhängens" minimiert wird.

1. Gibt es die Möglichkeit den "grafischen Teil" von Webots zu umgehen, um die Kompatibilitäts-Schwierigkeiten mit der Grafikkarte zu umgehen.

   Nein, die Abhängikeit zur Grafikkarte ist gegeben und nicht umgehbar.

   Die gerafischen Schwierigkeiten, die während der Simulation, auftreten können, haben wenig bis nichts mit der Darstellung im Bildschirm zu tun.
   Bei verzögerter oder fehlerhafter (im Sinne der Bildqualität) Darstellung werden Warnungen ausgegeben, eine Simulation ist trotzdem möglich, sie ist lediglich verzögert oder "verpixelt". Das kann am Monitor liegen, an der Taktung der Grafikkarte oder Anderes.

   Schwierigkeiten, die eine Simulation unmöglich machen hingengen, sind auf fehlende, fehlerhafte oder unvollständige Implementierungen des OpenGL-Standards zurück zu führen, die vom Graphiktreiber zur Verfügung gestellt werden, deshalb ergibt sich hier die Abhängigkeit zur Grafikkarte.

  Scheinbar werden Berechnungen teilweise auf der Grafikkarte ausgeführt, aber mindestens wird mit den Funktionen aus den genannten libries zur Implementierung des OpenGL-Standards gerechnet.

## Ergebnisse und Konsequenzen

Nachfolgend werden die erlangten Erkentnisse im aus den vorangegangen Kapiteln zusammen gefasst und die daraus resultierenden Konsequenzen geschildert.

Um unnötige Schäden und Abnutzungen am Nao zu minimieren oder gar zu vermeiden, ist eine Simulation sehr wichtig.
Für den konkreten Bewegungsablauf innerhalb dieser Arbeit, war er besonders am Übergang von Crunch-Haltung zum Vierfüßlerstand  unabdingbar, da durch die Simulation bewertet werden konnte, dass dieser Sturz dem Nao zuzumuten ist.

Die Simulation ist auch sehr hilfreich, um ein Gespühr und Verständnis für die Bewegungen und Bewegungsabläufe des Roboters zu erlangen.

Die Implementierung mit Simulation erfolgt im ersten Moment auch schneller als die direkte Implementierung am Nao:
* Man sieht direkt welche Auswirkungen eine Bewegung hat, ohne langwieriges übertragen des Codes auf den Nao. Dies kostet Zeit, da er dann aus der aktuellen Position den Bewegungsablauf in die Startporition noch zusätzlich zum implementierten Bewegungsablauf berechnen muss.
* Der simulierte Nao hat keinen Akku, den man unter Zeitaufwand laden muss. Die Ladezeit ist nicht sehr lange, jeodch gemessen, daran dass eine Akkuladung auch etwa anderthalb Stunden hält, vermeidenswert.

Nach dem eine erste Implementierung zur Simulation der kritischen Bewegungen erfolgt, empfiehlt sich eine weitere Implementierung am Nao.

So können gewonnene Erfahrungen aus der ersten Implementierung sofort in die zweite Implementierung einfließen, wodurch sich der geplante Bewegungsablauf womöglich optimieren lässt.

Dies wurde in dieser Arbeit teilweise schon so umgesetzt. Dieser Projektarbeit liegen zwei Choregraphe-Projekte bei. Eines, welches die erste Implementierung zur Simulation enthält und eine weiters Projekt, welches die tatsächliche Implementierung am Nao enthält.

Die im Kapitel Aufgabenanalyse identifizierten Aufgabenteile wurden alle umgesetzt:

1. Die Installation und Inbetriebnahme der Arbeitsumgebung, erfolgte und wurde duch die Anleitungen im Anhang dokumentiert. Somit erfolgte auch 
1. die Erstellung einer Detailierten Anwenderdokumentation zur Verwenundung und Installation der Arbeitsumgebung. 

1. Der Bewegungsablauf wurde im Kapitel "Umsetzung der Simulation - Der Bewegungsablauf" dokumentiert.

1. Die Implemeniterung und Simulation des Bewegungsablaufs, wurden in Form eines Git-Projekts dokumentiert.

## Ausblick

Als weiterführende Arbeit, könnte man den Bewegungsablauf optimieren, sodass Marvins Bewegungen (noch) flüßiger erfolgen und der Bewegungsablauf womöglich vereinfachen und weiter optimieren.

Hierbei könnte das Arbeiten mit so genannten [Behavior layers](http://doc.aldebaran.com/2-1/software/choregraphe/panels/timeline_panel.html) helfen. Durch "Behavior layers" können mehrere Bewegungen, so genannte "behaviour keyframes" (sequenzielle organisierte Bewegungen), zeitgleich ausgeführt werden und ergeben dadurch einen flüssigere Bewegung.

Wie im vorigen Kapitel erwähnt wurde in der Simulation ein Modell des Nao V5.0, der Bauart H25 genutzt. Dies entspricht, dem für diese Arbeit genutzten Nao, dennoch gab es Verhaltensabweichungen zwischen der Simulation und dem realten Verhalten. In einer weiterführenden Arbeit könnte, die Modelierung im Webots aaraus folgt, die Vermutung, dass die Modelierung des Nao V5.0 H25 fehlerhaft oder zumindest nicht vollständig ist. Dieser Frage wurde im Rahmen dieser Arbeit aus Zietgründen nicht weiter nach gegeangen.
nalysiert und gegebenenfalls vervollständigt oder optimiert werden.
 