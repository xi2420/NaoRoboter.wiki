## Kleines Git-1-mal-1

Nun folgt eine **kleine** Übersicht, der am häufigsten genutzten Git-Befehle, die zur Nutzung von Git mit GitHub nützlich sein könnten.

Hier wird nicht die Grundidee und Arbeitsweise von Git erklärt. Das hier ist lediglich als kleines Cheat-Sheet gedacht.


### Klonen eines GitHub Projektes

Das lokale speichern eines globalen Projekts, nennt man klonen.
Das klonen eines besthenden Github-Projekts erfolgt duch `$ git clone <URL>`

Das vorliegende Projekt kann also duch `$ git clone https://github.com/xi2420/NaoRoboter.git` geklont werden. 

### Add 
Gespeicherte Änderungen werden durch `$ git add <Dateiname>` hinzugefügt

### Commit

Das hinzufügen einer Kurzbeschreibung zur hinzugefügten Änderung erfolgt durch `$ git commit -m "Kurzbeschreibung"`

### Anlegen eines Branchs

Es empfiehlt sich neben dem Masterbranch lokal mindestens einen weiteren Branch zu pflegen, auf dem aktiv Entwickelt wird.
Dieser kann beispiesweise _devel_ heißen und wird mit `$ git checkout -b devel` erzeugt.

### Wechseln auf einen anderen Branch

Das Wechseln auf einen anderen Branch erfolgt mit `$ git checkout <Branchname>`

### Merge

Möchte man gemachte Änderungen eines Branchs (branch2) dem aktuellen Branch (branch1) hinzufügen, so stellt man zuerst sicher, dass man auf branch1 ist, durch `$ git checkout branch1`.

Mit `$ git merge <branch2>` werden die gewollten Änderungen vom branch2 in branch1 zusammengeführt.

### Push und Pull

Mit `$ git push` wird der lokale Masterbranch auf das globale Github-Projekt übertragen.

Mit `$ git pull` werden Änderungen aus dem globalen Masterbranch aus dem Github-Projekt, dem lokelen Git-Projekt hinzugefügt.

## GitHub-Wiki

Für GitHub-Wikis, können die oben genannten Git-Befehle zur Versionierung und lokalem Bearbeiten Eins zu Eins übernommen werden.

Lediglich beim Klonen muss auf die Endung .wiki geachtet werden.

* Beispiel:
  URL zum GitHub-Projekt: 
  `https://github.com/xi2420/NaoRoboter.git`
  Dann findet man das dazugehörige Wiki, falls es angelegt wurde unter:
  `https://github.com/xi2420/NaoRoboter.wiki.git`
  
Handelt es sich um ein Wiki, in Markdown-Syntax, so hat man nun nach dem Klonen ein Verzeichnis, in dem sich Markdown-Dateien befinden, die durch beliebige Texteditoren bearbeitet werden können.

Markdown ist die Standard Syntax. Diese kann auf GitHub geändert werden, siehe Screenshot:

TODO


Schnelle Hilfe gibt es per Klick auf die Schaltfläche "Help" in GitHub:

![githubHelp](https://github.com/xi2420/NaoRoboter/blob/master/Screenshots/GitHubMarkdownHelp.png)

Eine Ausführliche Dokumentation für Markdown findet sich auf [markdown.de](http://markdown.de/)

## GitHub-Wiki zu PDF

Da es sich hierbei um eine Projektarbeit handelt, wurde die Dokumenation im GitHub-Wiki als Ausarbeitung gewertet.
Hierfür wurden die Markdown-Dateien des GitHub-Wikis zu PDf-Dateien konvertiert.

Im Rahmen dieser Arbeit wurde mit einem Linux-System gearbeitet, deshalb wird hier nur der generelle Vorgang für Linux beschrieben. Es wird darauf verzichtet zu erklären wie dies unter anderen Betriebsystem getan wird.

Unter Linux ist die einfachste Möglichkeit Markdown-Dateien in PDFs zu konvertieren, die Nutzung von [Pandoc](https://pandoc.org/), eine Software mit der fast beliebige Formate in LaTeX, PDF und andere Formate überführen kann.

Pandoc kann beliebige Markdown-Dateien (nicht nur GitHubWiki) mit Hilfe von LaTeX zu PDf-Dateien umwandeln.

Genutzt wurde im Rahmen der Arbeit folgende ausführlliche [Anleitung zum Umwandeln von GitHub-Wiki-Seiten zu PDF-Dateien mit Pandoc](https://gist.github.com/rogersachan/40e4f69439b26e1f096f8c91e98b1dee).

Für die generelle und allgemeine Nutzung von Pandoc sei hier auf die offizielle Dokumentation verwiesen:

* [Installations-Anleitung](https://pandoc.org/installing.html)
* [Demos und Beispiele](https://pandoc.org/demos.html)
* [Link zur FAQ](https://pandoc.org/faqs.html)
* [Online-Dokumentation](https://pandoc.org/MANUAL.html)


