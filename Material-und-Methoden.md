# Background und ähnliche Arbeiten
Es gibt eine beträchtliche Menge an wissenschaftlichen Arbeiten über die Logistische Gleichung und ihre Anwendungsfälle. Sie verwenden unterschiedliche Programmierumgebungen wie Python, JavaScript und Matlab. Im Allgemeinen sind die im Internet veröffentlichten wissenschaftlichen Arbeiten über die logistische Gleichung eher statisch, d. h. die Artikel liegen in Form von Text und Graphen vor, ohne die weitere Möglichkeit, mit ihnen zu interagieren und zu prüfen, wie sich die Graphen beim Ändern ihrer Parameter verhalten könnten. Ein dynamischer Graph kann helfen, das Verhalten der logistischen Gleichung besser zu verstehen. In seiner Arbeit von 2015 versuchte Boeing, die logistische Gleichung am Beispiel der Wachstumsrate einer Bevölkerung zu erklären. Seine Arbeit begann mit einer einfachen Erklärung nichtlinearer dynamischer Systeme und fuhr fort, die logistische Karte und ihr Verhalten anhand statischer Graphen zu erläutern. Als nächstes erklärte er das Chaos der logistischen Gleichung mithilfe des Bifraktions-Diagramms. Die Arbeit untersuchte nicht das Verhalten der logistischen Gleichung anhand des Verhulst-Diagrams. Andreas Lindnar hat auf der Website Geogebra einen kleinen Artikel veröffentlicht, in dem er die logistische Karte nur mit Hilfe des Cobweb-Diagramms erklärt hat, weitere Beschreibungen wurden in seinem Artikel nicht vorgenommen.
# Analyse der Anforderungen
## Technologieübersicht
### Python 
Python ist eine interpretierte, interaktive und objektorientierte Skriptsprache auf hohem Niveau. Python ist so konzipiert, dass es sehr gut lesbar ist. Es verwendet häufig englische Schlüsselwörter, wo andere Sprachen Interpunktion verwenden, und es hat weniger syntaktische Konstruktionen als andere Sprachen. Python verfügt über die folgenden Eigenschaften:
• Python funktioniert auf verschiedenen Plattformen (Windows, Mac, Linux,
Raspberry Pi usw.).
• Python hat eine ähnliche Syntax wie die englische Sprache.
• Python läuft auf einem Interpreter­System, was bedeutet, dass Code ausgeführt werden kann, sobald er geschrieben wird. Dies bedeutet, dass das
Prototyping schnell sein kann.
• Python kann prozedural, objektorientiert oder funktional behandelt werden.
Python wurde in den frühen 1990er Jahren von dem niederländischen Programmierer Guido van Rossum entwickelt, der zufällig ein großer Fan von Monty Python's Flying Circus war, einer britischen Sketch-Comedy-Serie, die von Monty Python, auch bekannt als "die Pythons", geschaffen wurde. Guido nannte die Programmiersprache "Python" als eine Hommage an seine Lieblingskomödianten. Python wird oft als gute "Einsteigersprache" für Programmieranfänger empfohlen, da sie unkompliziert und leicht zu erlernen ist. Python zu lernen ist nicht schwer. Die Syntax ist einfach, und Sie können schneller als bei anderen Backend-Sprachen ein hohes Niveau erreichen. Eine freundliche, einfache Syntax und eine Vielzahl von Frameworks und Bibliotheken machen die Entwicklung mit Python nicht nur einfach, sondern auch schnell und produktiv. Python hat ein einige Nachteile. Python ist langsamer als andere Programmiersprachen wie Java oder C++. Das bedeutet, dass Entwickler Wege finden müssen, seine Leistung zu verbessern, wenn Geschwindigkeit ein wichtiger Faktor ist. Ein Nachteil noch ist, dass der Typ der Variablen vom Programmierer nicht definiert werden muss, da er Dynamic Typing verwendet, was die Codierung einfacher und schneller macht. Leider kann dies zu kritischen Fehlern und Defekten führen, da die Variablentypen nicht explizit definiert sind. Um dieses Problem zu beseitigen, müssen die Programmierer zusätzliche Tests durchführen, um die Fehler während der Laufzeit zu identifizieren und zu beheben. Da die Python-Gemeinschaft wächst, ist es auch einfach, Entwickler einzustellen, die die Sprache perfekt können.

### Nootbooks
Computational-Notebooks oder ein Nootbook ist ein virtuelles Notizbuch für die schriftliche Programmierung. Das erste Computational-Notebook war Wolfram Mathematica 1.0 im Jahr 1988. Notebooks erweiterten Iverson's Arbeit, bei der ein Benutzer mathematische und logische Ausdrücke über eine einfache Schnittstelle eingeben konnte, die von einem Interpreter berechnet und die Ausgabe an den Benutzer zurückgegeben wurden. All dies geschah interaktiv, so dass der Benutzer leicht verschiedene Ausdrücke ausprobieren konnte. Dies ist heute als REPL (read-eval-print loop) bekannt. Im Jahr 2007 veröffentlichten Fernando Perez und Brian Granger IPython, ein Python REPL-System für Wissenschaftler, das nicht nur komplexe Code-Ausdrücke, sondern auch Rich-Text- und Bild-Darstellung unterstützte. Dieses Projekt entwickelte sich zu Project Jupyter, wobei die Schnittstelle zu einer webbasierten Oberfläche geändert wurde und Unterstützung für komplexere Interaktionen und Anzeigen eingeführt wurde. 
Notebooks wurden entwickelt, um eine einfach zu bedienende und bequeme Schnittstelle für den wissenschaftlichen Arbeitsablauf zu bieten, von der interaktiven Erkundung bis zur Veröffentlichung einer detaillierten Aufzeichnung der Berechnungen. Notebooks sind in Zellen, Chunks of Code und Markdown, organisiert, die individuell modifiziert und ausgeführt werden können. Die Ausgabe aus den Zellen erscheint direkt darunter und wird als Teil des Dokuments selbst gespeichert. Die direkte Ausgabe in den meisten interaktiven Shells kann nur Text sein, Notebooks können reichhaltige Ausgaben wie Plots, Animationen, formatierte mathematische Gleichungen, Audio, Video und sogar interaktive Steuerelemente und Grafiken haben. Prosatext kann mit dem Code und der Ausgabe in einem Notebook verschachtelt werden, um bestimmte Teile zu erklären und hervorzuheben, wodurch eine umfassende rechnerische Erzählung entsteht. Notebooks sind zum Werkzeug der Wahl für Benutzer geworden, die Daten erforschen und analysieren. Die Leistungsfähigkeit, Vielseitigkeit und Benutzerfreundlichkeit haben dieses neue Rechenmedium zum faktischen Standard für die Datenanalyse gemacht. Während intensiver Sitzungen zur Datenanalyse neigen die Benutzer dazu, eine große Anzahl von Objekten (Artefakten) zu erzeugen. Durch die Wiederverwendung dieser Artefakte - in Form von Jupyter-Codezellen - können Benutzer Experimente beschleunigen und Hypothesen schneller testen. Notebooks sind zum Werkzeug der Wahl für Benutzer geworden, die Daten erforschen und analysieren. Ihre Leistungsfähigkeit, Vielseitigkeit und Benutzerfreundlichkeit haben dieses neue Berechnungsmedium zum De-facto-Standard für die Datenanalyse gemacht. Während intensiver Datenuntersuchungen neigen Benutzer dazu, eine große Anzahl von Artefakten zu erzeugen. Durch die Wiederverwendung dieser Artefakte - in Form von Jupyter-Codezellen - können Benutzer Experimente beschleunigen und Hypothesen schneller testen. 
### Verwendete Programmierbibliotheken
#### **ipywidgets**
Widgets ermöglichen es dem Benutzer, mit dem Notebook zu interagieren, die Ausgabe entsprechend der Auswahl des Widgets zu manipulieren und Ereignisse zu steuern. Es kann dazu verwendet werden, die Eingaben des Benutzers aufzuzeichnen und kann einfach in ein Jupyter-Notebook implementiert werden.
ipywidget ist eine Open-Source-Python-Bibliothek, die dazu dient, verschiedene Arten von Widgets zu erzeugen und in ein Jupyter-Notebook zu implementieren. Sie ist einfach zu bedienen und bietet eine Vielzahl von interaktiven Widgets.Jupyter Nootbook unterstützt eine ziemlich breite Auswahl an Widgets, darunter die folgenden:
* Numerisch
* Boolean
* Markierung
* String
* Bilder
* Schaltfläche
* Ausgabe
* Animation
* Datum-Picker
* Farbwähler
* Controller (z. B. Spiel-Controller)
* Layout
#### **matplotlib**
Matplotlib ist eine beliebte Python-Bibliothek, die zum Erstellen von Diagrammen verwendet wird. Matplotlib begann als Projekt in den frühen 2000er Jahren, unter anderem um mit Python die elektronischen Signale im Gehirn von Epilepsiepatienten zu visualisieren. Der Schöpfer von Matplotlib, John D. Hunter, war ein Neurobiologe. Er suchte nach einer Möglichkeit, die Plot-Funktionen von MATLAB mit Python zu replizieren. Matplotlib ist nützlich für die Erstellung statischer 2D-Diagramme, die Art von Diagrammen, die in wissenschaftlichen Publikationen und Präsentationen enthalten sind. Fast jeder Plot, der in Microsoft Excel erstellt wird, kann mit Matplotlib erstellt werden. Matplotlib kann auch verwendet werden, um 3D-Diagramme und Animationen zu erstellen. Das Erstellen eines Plots in Matplotlib ist eine einfache Aufgabe und kann mit einer einzigen Codezeile zusammen mit einigen Eingabeparametern erreicht werden. Der folgende Code zeigt, wie man ein einfaches Plotten mit einer einzelnen Figur durchführt.
`#Importing required libraries 
import matplotlib.pyplot as plt
import numpy as np
 
#Create data
data = np.arange(1,5,1)
 
#Plotting the data:
plt.plot(data)`
plt.plot() displays the line plot of input data. 

Die Methode matplotlib subplots() benötigt eine Anzahl von Zeilen und eine Anzahl von Spalten als Eingabeargument und gibt ein Figure-Objekt und ein Achsen-Objekt zurück. Auf jedes Achsenobjekt kann über eine einfache Indizierung zugegriffen werden. Und nachdem Sie die gewünschten Achsen zum Plotten ausgewählt haben, folgt die Prozedur zum Plotten ihrem normalen Verlauf, wie wir es im obigen Code getan haben. 
`#Importing required libraries
import matplotlib.pyplot as plt
 
# Creates fig and ax from subplots().
fig , ax = plt.subplots(nrows = 2, ncols = 2)`

Die Animations-Basisklasse von Matplotlib befasst sich mit dem Animationsteil. Sie bietet ein Framework, um das herum die Animationsfunktionalität aufgebaut wird. Es gibt zwei Hauptschnittstellen, mit denen dies erreicht wird:
FuncAnimation erzeugt eine Animation durch den wiederholten Aufruf einer Funktion func.
ArtistAnimation: Animation unter Verwendung einer festen Menge von Artist-Objekten.
Von den beiden ist FuncAnimation jedoch die am bequemsten zu verwendende. Sie können mehr darüber in der Dokumentation lesen, da wir uns nur mit dem Werkzeug FuncAnimation beschäftigen werden.


#### **numpy**
NumPy ist die am häufigsten verwendete Python-Bibliothek für wissenschaftliche Berechnungen. Sie bietet eine schnelle Python-Oberfläche, verwendet aber unter der Haube das viel schnellere C++ für die Berechnungen. Dies stellt sicher, dass die gute Lesbarkeit und die Python-Funktionen erhalten bleiben, während die eigentliche Berechnung viel schneller ist, als es reiner Python-Code könnte. Um ein Numpy-Array-Objekt zu deklarieren, muss zunächst die Numpy-Bibliothek importiert werden, anschließend ist ein Array mit der Bibliotheksfunktion np.array() zu instanziieren. 
Jedes Array hat die folgenden Attribute :

ndim (die Anzahl der Dimensionen)
shape (die Größe der einzelnen Dimensionen)
size (die Gesamtgröße des Arrays)
dtype (der Datentyp des Arrays)

NumPy stellt eine Methode reshape() zur Verfügung, mit der die Dimensionen des Numpy-Arrays geändert werden können und das ursprüngliche Array an dieser Stelle modifiziert wird. 

Die NumPy-Funktion numpy.linspace() wird grundsätzlich dazu verwendet, eine lineare Sequenz aus dem angegebenen Zahlenbereich zu erzeugen.

Normalerweise kann die Funktion numpy.arange() verwendet werden, um Sequenzen aus einem Bereich von Zahlen zu erzeugen. Das Problem mit der Funktion numpy.arange() ist, dass sie einen Präzisionsverlust im Ergebnis liefert, wenn ihr ein Argument vom Typ Fließkomma zur Verfügung gestellt wird.

Daher kann die Funktion numpy.linspace() ihr vorgezogen werden.
`numpy.linspace(start, stop, num = value, endpoint = True/False, retstep = False/True, dtype = None)`
Start: Dieser Wert gibt den Startpunkt der Sequenz an. Der Standardwert wird als Null (0) betrachtet.
stop: Dieser Wert gibt den Endpunkt der Sequenz an.
num: Er gibt die Anzahl der Schritte oder Elemente an, die zwischen dem Start- und Stoppbereich erzeugt werden sollen.

Die Numpy-Methode zeros() in Python erzeugt ein neues Array der angegebenen Form und des angegebenen Typs, wobei alle seine Elemente auf 0 initialisiert werden. Die Funktion gibt dasselbe Array zurück, wo immer sie aufgerufen wird.
`arr = np.zeros( shape , dtype , order )`
arr speichert das resultierende Array, das von der Methode zeros() zurückgegeben wird,
Die Form ist eine Ganzzahl der Folge, die sowohl die Größe als auch die Form des Arrays bestimmt. Wenn die Form als Integer-Zahl angegeben wird, wäre das erzeugte Array ein 1D-Array. Wenn wir hingegen ein Integer-Tupel mit verschiedenen Integer-Werten angeben, erhalten wir ein mehrdimensionales Array,
dtype oder Datentyp gibt den Datentyp der Array-Elemente an. Standardmäßig ist er auf float eingestellt.
Order entscheidet, ob das Array nach zeilenmajoriertem (C) oder spaltenmajoriertem (F) Muster/Ordnung im Speicherplatz gespeichert wird.

Die Funktion numpy.where() wird verwendet, um die Array-Elemente basierend auf bestimmten Bedingungen zurückzugeben. 
`numpy.where(condition,a,b)`
Bedingung: Die Manipulationsbedingung, die auf das Array angewendet werden soll, muss erwähnt werden.
a: Wenn die Bedingung erfüllt ist, d. h. die Bedingung ist True, dann liefert die Funktion a.
b: Wenn die Bedingung nicht erfüllt ist, wird dieser Wert von der Funktion zurückgegeben.


### GitHub
GitHub ist eine Website und ein Cloud-basierter Dienst, der Entwicklern hilft, ihren Code zu speichern und zu verwalten sowie Änderungen an ihrem Code zu verfolgen und zu kontrollieren. Um genau zu verstehen, was GitHub ist, muss man zwei miteinander verbundene Prinzipien kennen:
#### Versionsverwaltung:
Die Versionsverwaltung hilft Entwicklern, Änderungen am Code eines Softwareprojekts zu verfolgen und zu verwalten. Wenn ein Softwareprojekt wächst, wird die Versionsverwaltung unerlässlich.  Die Versionsverwaltung lässt Entwickler durch Verzweigen und Zusammenführen sicher arbeiten.
Bei der Verzweigung dupliziert ein Entwickler einen Teil des Quellcodes (genannt Repository). Der Entwickler kann dann sicher Änderungen an diesem Teil des Codes vornehmen, ohne den Rest des Projekts zu beeinflussen. Wenn der Entwickler dann seinen Teil des Codes richtig zum Laufen gebracht hat, kann er diesen Code wieder in den Haupt-Quellcode einfügen, um ihn offiziell zu machen. Alle diese Änderungen werden dann verfolgt und können bei Bedarf rückgängig gemacht werden.
#### Git:
Git ist ein spezielles Open-Source-Versionskontrollsystem, das 2005 von Linus Torvalds entwickelt wurde. Genauer gesagt ist Git ein verteiltes Versionskontrollsystem, was bedeutet, dass die gesamte Codebasis und die Historie auf dem Computer eines jeden Entwicklers verfügbar ist, was ein einfaches Verzweigen und Zusammenführen zulässt.

GitHub ist ein gewinnorientiertes Unternehmen, das einen Cloud-basierten Git-Repository-Hosting-Service anbietet. Im Wesentlichen macht es Einzelpersonen und Teams die Verwendung von Git für die Versionskontrolle und Zusammenarbeit sehr viel einfacher.
Die Benutzeroberfläche von GitHub ist so benutzerfreundlich, dass selbst unerfahrene Programmierer die Vorteile von Git nutzen können. Ohne GitHub erfordert die Verwendung von Git in der Regel etwas mehr technisches Verständnis und den Umgang mit der Befehlszeile.
GitHub ist jedoch so benutzerfreundlich, dass manche Leute GitHub sogar für die Verwaltung anderer Arten von Projekten verwenden - wie das Schreiben von Büchern. Außerdem kann sich jeder kostenlos anmelden und ein öffentliches Code-Repository hosten, was GitHub besonders bei Open-Source-Projekten beliebt macht. Als Unternehmen verdient GitHub sein Geld mit dem Verkauf von gehosteten privaten Code-Repositories sowie mit anderen geschäftsorientierten Plänen, die es Unternehmen erleichtern, Teammitglieder und Sicherheit zu verwalten. Wir bei Kinsta nutzen GitHub ausgiebig, um interne Projekte zu verwalten und zu entwickeln.

## Einführung in der Grundlagen der Programmierung
### For-Schleife 
Die Python for-Schleife wird verwendet, um über eine Folge von Elementen zu iterieren. Sie wird mit dem reservierten Schlüsselwort (for) implementiert.
Der for-Schleifencode wird für jedes Element der Sequenz ausgeführt. Das Verlassen der for-Schleife kann mit der break-Anweisung erfolgen und die continue-Anweisung wird dazu verwendet, die Ausführung des Codes in der for-Schleife für ein Element zu überspringen. 
Die for-Schleife wird verwendet, um über Tupel, Liste, Menge oder String zu iterieren. Alle diese Objekte sind in Python eine Sequenz und verschachtelte for-Schleifen werden verwendet, um über eine Sequenz von Sequenzen zu iterieren. Oft werden die folgenden Funktionen mit der for-Schleife verwendet:
* range(): Die Python-Funktion range() erzeugt eine Folge von Zahlen. Wir können diese mit der for-Schleife verwenden, um einen Codeblock eine bestimmte Anzahl von Malen auszuführen.
*  reversed(): Die for-Schleife iteriert durch die Sequenzelemente in der Reihenfolge ihres Auftretens, aber um durch die Elemente in der Umkehrung zu iterieren, kann die Funktion reversed() dies realisieren.

### Listen 
Python List ist eine veränderbare Sequenz. Listen können erstellt werden, indem Elemente innerhalb einer eckigen Klammer platziert werden. Die Listenelemente werden dann mit einem Komma getrennt. Verschachtelte Listen können auf die gleiche Weise erstellt werden. Die Liste ist eine geordnete Sammlung. Sie behält also die Reihenfolge bei, in der die Elemente hinzugefügt werden. Der Zugriff auf die Elemente einer Liste erfolgt durch Indizierung. Sie unterstützt auch den negativen Index, um Elemente vom Ende zum Anfang zu verweisen. Listen unterstützen zwei Operatoren: + für die Verkettung und * für die Wiederholung der Elemente.  "in"-Operator wird verwendet, um zu prüfen, ob ein Element in der Liste vorhanden ist oder nicht. Wir können auch den "not in"-Operator mit einer Liste verwenden. Eine Liste wird zum Speichern homogener Elemente verwendet, wobei das Hinzufügen/Aktualisieren/Löschen von Elementen erforderlich ist. Oft werden die folgenden Funktionen mit den Listen verwendet:

* append(object): Mit dieser Funktion wird ein Element an das Ende der Liste angehängt.
* index(objekt, start, end): Diese Funktion gibt den ersten Index des Objekts in der Liste zurück. Wenn das Objekt nicht gefunden wird, dann wird ValueError ausgelöst. Start und Ende sind optionale Argumente, um den Index anzugeben, ab dem die Suche nach dem Objekt beginnen und enden soll.
* count(Objekt): Diese Funktion gibt die Anzahl der Vorkommen des Objekts in der Liste zurück.
* reverse(): Diese Funktion kehrt die Listenelemente um.
* clear(): mit dieser Funktion werden alle Elemente aus der Liste entfernt.
* copy(): Diese Funktion gibt eine oberflächliche Kopie der Liste zurück.
* extend(iterable) Diese Funktion fügt alle Elemente aus der Iterable an das Ende der Liste an. Einige der bekannten Iterablen in Python sind Tupel, Liste und String.
* insert(index, object) Diese Funktion fügt das Objekt unmittelbar vor dem angegebenen Index ein. Wenn der Indexwert größer als die Länge der Liste ist, wird das Objekt am Ende der Liste eingefügt. Ist der Indexwert negativ und nicht im Bereich, dann wird das Objekt am Anfang der Liste eingefügt.
* pop(index): Diese Funktion entfernt das Element am angegebenen Index und gibt es zurück. Wenn der Index nicht angegeben wird, wird das letzte Element entfernt und zurückgegeben. Diese Funktion löst IndexError aus, wenn die Liste leer ist oder der Index außerhalb des Bereichs liegt.
* remove(Objekt) Diese Funktion entfernt das erste Vorkommen des angegebenen Objekts aus der Liste. Wenn das Objekt nicht in der Liste gefunden wird, wird ValueError ausgelöst.

### Lambdas
Die Python-Lambda-Funktion oder anonyme Python-Funktion hat keinen Namen. Eine Lambda-Funktion kann ein oder mehrere Argumente haben, aber sie kann nur einen Ausdruck haben. Der Ausdruck wird ausgewertet und das Ergebnis wird von der Lambda-Funktion zurückgegeben. Lambda wird Für kleine Aufgaben mit wenig Komplexität oder Wenn die Funktion nur einen einzigen Ausdruck hat. Es ist nützlich, wenn ein Funktionsargument eine andere Funktion ist, wie z. B. die Funktionen map(), filter() und reduce().
* map(): Die map()-Funktionin Python wird häufig verwendet, um eine Funktion oder Operation auf eine Sequenz von Daten anzuwenden. Die Methode gibt nach Anwendung einer bestimmten Funktion auf alle Elemente von iterable ein map-Objekt zurück.
`map_object= map( method , iterable_object, ... )
`
Die Methode ist die Funktion, an die die map()-Methode die einzelnen Elemente aus dem iterierbaren Objekt übergeben soll,
iterable_object ist der Datensatz, auf dem wir die Funktionsoperation durchführen wollen. Wir können mehrere Iterablen an die Methode map() übergeben, indem wir sie einfach mit Kommas(',') trennen. Die Funktion würde dann auf alle parallel angewendet werden,
map_object ist das iterable Objekt, das von der Methode map() zurückgegeben wird, nachdem die Funktion auf alle Elemente der übergebenen Objekte angewandt wurde.

* filter(): Die Funktion filter() nimmt eine Funktion und eine Iterable als Argument. Die Funktion wird auf jedes Element der Iterable angewendet. Wenn die Funktion True zurückgibt, wird das Element zur zurückgegebenen Iterable hinzugefügt.

* reduce(): Die Funktion reduce() ist im Modul functools vorhanden. Diese Funktion nimmt eine Funktion und eine Reihenfolge als Argument an. Die Funktion sollte zwei Argumente akzeptieren. Die Elemente aus der Sequenz werden zusammen mit dem kumulierten Wert an die Funktion übergeben. Das Endergebnis ist ein einzelner Wert.

### Python-Funktionen
Eine Funktion ist ein Block von Code mit einem Namen.
Sie kann über ihren Namen aufgerufen werden.
Der Code innerhalb einer Funktion wird nur ausgeführt, wenn sie aufgerufen wird.
Eine Funktion kann Daten vom aufrufenden Programm entgegennehmen, sie werden als Funktionsparameter bezeichnet.
Die Funktionsparameter stehen in Klammern und sind durch ein Komma getrennt. Eine Funktion kann eine beliebige Anzahl von Argumenten annehmen.
Eine Funktion kann Daten an das aufrufende Programm zurückgeben. Im Gegensatz zu anderen gängigen Programmiersprachen wird bei der Definition von Python-Funktionen der Rückgabetyp nicht angegeben. 
Es gibt zwei Arten von Funktionen in Python.
eingebaute Funktionen: Die von der Sprache Python bereitgestellten Funktionen wie print(), len(), str() usw.
benutzerdefinierte Funktionen: Die Funktionen, die von uns in einem Python-Programm definiert werden.
Wenn eine Funktion sich selbst aufruft, nennt man sie eine rekursive Funktion. Dieses Szenario wird in der Programmierung als Rekursion bezeichnet.





## Funktionelle Anforderungen 
* **FA 1** Das programmierte Nootbook muss die folgenden Diagramme darstellen können
** Das logistische Gleichung in Abhängigkeit vom Startwert und dem Parameter r
** Die Bifurkation der logistische Gleichung
** Das Verhulst-Diagram
** Das Lyapunov-Exponent für die logistische Gleichung
* **FA 2** Das programmierte Nootbook muss die Fixpunkte bei jedem Wert für r und X0 anzeigen
* **FA 3** Benutzer können mit den erwähnten aufbereiteten Diagrammen durch Schieberegler interagieren oder sie können den gewünschten Wert von X0 und r in einem Textfeld eingeben 
* **FA 4** Die Benutzer können zwei Diagramme mit einem Kontrollkästchen miteinander vergleichen. 
* **FA 5** Eine Animation für den kontinuierlichen Wechsel im Bifurkation und der logischen Gleichung muss verfügbar sein 
* **FA 6** Das erstellte Nootbook muss in Github für Benutzer verfügbar sein

## Nicht-Funktionelle Anforderungen
* **NFA 1** Schnelligkeit
* **NFA 2** Benutzerfreundlichkeit
* **NFA 3** Ansprechende Funktionalität: Die Gestaltung des User Interface ist dabei darauf ausgelegt,dass der Benutzer grundlegende Funktionen anhand der Gestaltung und Anordnung der Buttons und weiteren Bedienelementen nicht als Herausforderung findet
* **NFA 4** Ausfallsicherheit/Verfügbarkeit: Das Nootbook ist immer verfügbar


# Realisierung
## Die Deklaration der Widgets
Das Nootbook verfügt über fünf Widgets (Zwei Schieberegler und zwei Textfelder und ein Kontrollkästchen). Mit den Schiebereglern können die Benutzer die Werte von r und X0 wechseln. Der Schieberegler wird mit einem festgelegten, anfänglichen Wert angezeigt. Die untere und obere Grenze wird durch min und max festgelegt, und der Wert kann entsprechend dem Parameter step erhöht werden. Die Beschriftung des Schiebereglers wird durch den Parameter description definiert. Die Ausrichtung des Schiebereglers ist entweder "horizontal" (Voreinstellung) oder "vertikal". Das Parameter readout zeigt den aktuellen Wert des Schiebereglers daneben an. Das Parameter readout_format gibt die Formatfunktion an, die zur Darstellung des Schiebereglerwerts verwendet wird.

man kann auch die werte von r und X0 mit einem Textbox eingeben. Das Textbox wird mit einem festgelegten, anfänglichen Wert angezeigt. Die untere und obere Grenze wird durch min und max festgelegt. Die Beschriftung des Schiebereglers wird durch den Parameter description definiert.

das Kontrollkästchen is_saved dient dazu, den zuletzt gezeichneten Graphen beizubehalten, um ihn nach Änderung der Werte von r und X0 mit dem neuen Graphen zu vergleichen. 


## Die Programmierung der mathematischen Formeln
### Die logistische Gleichung 
Die Funktion benötigt drei Parameter und zwar die r-Rate, den Startwert und die Anzahl der Iterationen. Der Parameter für die Anzahl der Iterationen ist auf 250 festgelegt, kann aber geändert werden, um die Anzahl der zurückgegebenen x-Werte zu erhöhen oder zu verringern. Die Funktion gibt eine Liste zurück, die alle x-Werte für einen bestimmten r- und x0-Wert enthält. 
### Die Fix-Punkte
Die Function findet die periodischen Bahnen der logistischen Gleichung so, dass n Iterationen der Gleichung, die mit einem Anfangswert x beginnen, zu diesem Wert zurückkehren.  Die Schlüsselidee für diese Funktion ist, dass es periodische, aber instabile Bahnen für Werte des logistischen Parameters r im chaotischen Bereich gibt. 
### Der Lypunov-Exponent 

## Plotters 
die Funktion plot_lg zeichnet die ergebnisliste der Funktion logstic_equation und zeigt die liste der festpunkte für die eingegebenen r- und x0-Werte an. die Funktion ist dynamisch, d.h. wenn die r- und x0-Parameter über die erstellten Widgets geändert werden, wird ein neuer Plot mit den neu berechneten Werten zurückgegeben. die Funktion kann auch den zuletzt gezeichneten Graphen durch ankreuzen des Feldes is_saved speichern, um ihn mit dem neuen Ergebnisplot zu vergleichen. 
die Funktion plot_cobweb wird verwendet, um das Verhalten einer iterierten Funktion zu visualisieren. Das heißt, die Folge von Werten, die man erhält, wenn man xn+1=f(xn) setzt, beginnend bei einem Wert x0. Der Plot kann stabiles, zyklisches oder chaotisches Verhalten als Konvergenz zu einem Punkt, einem sich wiederholenden Rechteck oder durch Füllen der Ebene mit sich nicht wiederholenden Liniensegmenten zeigen. Die Funktion ist auch dynamisch, d.h. durch die Verwendung der Widgets kann die resultierende Darstellung verändert werden.
Die Funktion bifraction_diagram() zeichnet die Fixpunkte, die sich für jeden Wert von r von 0 bis 4 ergeben. Die Anzahl der Iterationen kann je nach gewünschter Genauigkeit des Bifraktionsdiagramms eingestellt werden. Mit Hilfe der Widgets können die Fixpunkte eines bestimmten Wertes von r als rote Punkte im Diagramm erscheinen. 

## Animation

