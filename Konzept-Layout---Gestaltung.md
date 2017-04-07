Dieses Dokument wurde für die erste Abgabe am 07.04.2017 des Portfolio-Projektes erstellt.

# Planung
Mit der Arbeit an diesem Projekt öffnete sich für uns die Möglichkeit die Kollaborationsplattform GitHub besser kennenzulernen. Aus diesem Grund gestalteten wir die Planung mit Hilfe der von GitHub zur Verfügung gestellten Tools.

## Meilensteine & Teilaufgaben
Im GitHub internen Issue-Tracker können [Meilensteine](https://github.com/joelklingler/portfolio/milestones) erstellt werden. Wir erstellten drei Meilensteine, welche je einen Abgabetermin representieren:

[Layout finished](https://github.com/joelklingler/portfolio/milestone/1) - Termin: 31.03.2017   
[Abgabe Konzept Layout-Gestaltung](https://github.com/joelklingler/portfolio/milestone/4) - Termin: 07.04.2017    
[Abgabe E-Portfolio](https://github.com/joelklingler/portfolio/milestone/3) - Termin: 07.05.2017    
[Abgabe Dokumentation](https://github.com/joelklingler/portfolio/milestone/2) - Termin: 07.05.2017

Für die einzelnen Teilaufgaben erstellten wir [Issues](https://github.com/joelklingler/portfolio/issues), die mit Labels kategorisiert worden sind und den jeweiligen Meilensteinen zugewiesen wurden.

Der Erledigungsgrad der Teilaufgaben ist auf einen Blick ersichtlich:

![](http://i.imgur.com/vDRiiAU.png)

[assignment-task](https://github.com/joelklingler/portfolio/labels/assignment-task) - Tätigkeiten welche durch die Aufgabenstellung verlangt werden und unbedingt durchgeführt werden müssen, da diese kritisch für die Bewertung sind.  
[bug](https://github.com/joelklingler/portfolio/labels/bug) - Fehler in der bestehenden Code-Basis.  
[feature](https://github.com/joelklingler/portfolio/labels/feature) - Geplante Funktionalität.  
[help wanted](https://github.com/joelklingler/portfolio/labels/help%20wanted) - Hilfe wird benötigt, der Entwickler ist blockiert.  
[invalid](https://github.com/joelklingler/portfolio/labels/invalid) - Dieser Task wird nicht mehr benötigt.

## Zusammenarbeit
Damit wir nicht gleichzeitig an einer Teilaufgabe (Issue) arbeiten und so unsere Arbeit gegenseitig überschreiben, erstellten wir ein [GitHub-Projekt](https://github.com/joelklingler/portfolio/projects/1): (Nicht zu verwechseln mit einem GitHub Repository).

![Project](http://i.imgur.com/ejJ6KTK.png)

Die erstellten Issues werden in diesem Board als Karten visualisiert. Auf diese Weise steht stets eine Übersicht der geplanten und durchgeführten Aufgaben zur Verfügung.

# Layout
## Beschreibung der Seite
Da das gewählt Thema unseres Portfolios "Musikfestivals" ist, wollen wir mit der erstellten Website die Gefühle und Emotionen, welche ein Festivalgänger erfährt, an den Besucher weiterleiten. Aus diesem Grund setzen wir bunte Farben und viele Bilder ein, um die Seite so lebendig wie möglich zu Gestalten.

Die Inhalte unserer Seite verschmelzen zu einem grossen Teil miteinander. Da wir die Immersion nicht mit unnötigen Links brechen wollen und die Anzahl der Inhalte nicht sonderlich gross ist, entschieden wir uns für eine Single-Page-Site. Dies bedeutet der Anwender befindet sich während seinem gesammten Besuch auf einer HTML-Page. Die Inhalte sind untereinander angeordnet.

Auffallend ist die sogenannte Landing-Page. Die Landing-Page beinhaltet den Inhalt, welcher der Besucher in den ersten Momenten auf der Seite sieht. Um sofort ein Festival-Feeling zu generieren, setzen wir einen Video ein, welcher sofort abgespielt wird und die gesamte Breite und Höhe des Browsers einnimmt.    
In der Browser-Mitte findet sich unser animiertes Logo. Mit einem Klick auf dieses wird die Stummschaltung des Videos aufgehoben und der Anwender kann es in vollen Zügen geniessen.    
Falls das Video störend wirkt oder das Gerät probleme mit der Darstellung bekommt, kann dieses mit einem Klick auf die Pause-Schaltfläche gestoppt werden. Ein springender Pfeil nach unten weist den Anwender darauf hin, dass mehr Inhalt beim runterscrollen verfügbar wird.

Um das Video in seiner gesammten Pracht darzustellen, wird auf der Landing-Page keine Navigation dargestellt. Diese erscheint erst beim runterscrollen und klebt anschliessend ganz oben an der Seite.

## Responsive
Das die Seite auf allen Bildschirmgrössen und Geräten so gut wie möglich aussieht, liegt uns beiden sehr am Herz. Aus diesem Grunde wird beispielsweise die Navigation bei einer gewissen Grösse durch ein aufklappbares Navigationsoverlay ersetzt, welches die gesammte Bildschirmfläche einnimmt.

## Wireframe
![](http://i.imgur.com/ViACHXM.png)

## Typografie
### Schriftart
Auf der gesamten Website wird lediglich eine Schriftart eingesetzt: [Open Sans](https://fonts.google.com/specimen/Open+Sans)    
Wir entschieden uns für diese Schriftart, da sie ziemlich Modern wirkt, trotzdem in einem sauberen und minimalistischen Styl präsentiert wird.
### Schriftgrössen
Standardmässig werden auf der Webseite folgende Schriftgrössen eingesetzt:    
**Navigations-Texte:** 14px    
**Überschriften:** 32px   
**Normale-Texte:** 16px

### Farben
Das Logo besteht aus den Farben Gelb (#FFE680) und Schwarz-Grau (#333333). Diese Farben finden sich auf der gesammten Website folgendermassen wieder:    
**Texte:** Schwarz-Grau    
**Symbole und Links:** Gelb
#### Video-Filter
Damit die grellen Farben des Videos in der Landing-Page den Besucher nicht sofort erschlagen, wird dieses mit einem Schwarz-Weis-Filter versehen. Erst beim Klick auf das Logo wird das Video im gesammten Farb-Spektrum wiedergegeben.