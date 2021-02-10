# Die logistische Gleichung
Die logistische Gleichung eignet sich zum Untersuchen der Eigenschaften von nichtlinearen dynamischen Systemen.  
Nichtlineare Systeme werden nicht durch eine Proportionalität erklärt, also die Ursache ist nicht Proportional zur Wirkung.  
Dynamische Systeme sind Zeit abhängig.  

## Herleitung
Die logistische Gleichung wurde 1837 von Pierre Francis Verhulst eingeführt als Populationsmodell einer Spezies.  
Er ist davon ausgegangen, dass es eine Population mit einer Anzahl *X<sub>n</sub>* gibt.  
Die Population ändert sich im darauffolgenden Jahr um ein gewissen Faktor *k*.   
Daraus folgt: X<sub>n+1</sub>=k*X<sub>n</sub>

Aus dieser Formel würde ein exponentielles Wachstum folgen:  
X<sub>n</sub>=k<sup>n</sup>*X<sub>1</sub>

Aufgrund von limitierten Ressourcen in Habitaten gibt es eine maximale Anzahl einer Spezies in diesen Habitat *X<sub>max</sub>*.  
Deswegen wird der Anteil der Population zur maximalen Population genommen.  
x<sub>n</sub>=X<sub>n</sub>/X<sub>max</sub>  

Problem mit einen exponentielles Wachstum:  
Mit steigender Anzahl der Population wächst der Ressourcenkampf.  
=> Je größer die Anzahl der Spezies, desto schwieriger ist es Ressourcen zu finden.  
*k* ist nicht stabil, also der Wachstum einer Spezies ist aufgrund des Ressourcenkampfes nicht konstant.  
=> *k* muss abhängig von x<sub>n</sub> sein  
=> k~(1-x<sub>n</sub>)  

Die Proportionalität wird mit dem Faktor *r* beschrieben.  
k=r*(1-x<sub>n</sub>)  

Dabei ist *r* abhängig von der Sterbe-/Fortpflanzungsrate.  

Den Ausdruck jetzt in die Formel X<sub>n+1</sub>=k*X<sub>n</sub> eingesetzt:  
X<sub>n+1</sub>=r*X<sub>n</sub>*(1-X<sub>n</sub>)  

Damit haben wir die logistische Gleichung
## Aufbau

Der Aufbau der logistischen Gleichung wird anhand des Populationswachstums erklärt.

x<sub>n</sub> beschreibt den Anteil der Population von der Maximalen und liegt dadurch im Intervall [0;1].  
Der Populationswert zum Zeitpunkt t=0 beschreibt den Anfangswert der Populations (zum Zeitpunkt der Messung).  

*r* entscheidet über den langwierigen Populationsverlauf:  
1. r<1: Das System läuft gegen null. Die Population wird aussterben.
2. 1<r<3: Das System stabilisiert sich auf einen Fixpunkt. Ab einen gewissen Zeitpunkt ist das System konstant. Es Sterben so viele, wie neu geboren werden.  
3. 3<r<3.57: Das System wiederholt sich Periodisch.
4. 3.57<r<4: Im System bricht Chaos aus und das System verfolgt keine erkennbare Periode mehr. Kleinste Änderungen am System (von r) haben große Auswirkung auf das Ergebnis
5. r>4: Das System verlässt den Intervall [0;1] => nicht relevant (würde in der realen Welt nicht vorkommen)

=> r liegt im Intervall [0;4]

[Graphische Darstellung](https://www.geogebra.org/m/yakXqkYh "Graphische Darstellung")

Das Feigenbaum-Diagramm fasst die Beobachtungen für eine Folge *x<sub>n</sub>* zusammen.  
Die horizontale Achse gibt den Wert des Parameters *r* an und die vertikale Achse die Häufungspunkte. 
Es wird für einen Startwert *x<sub>0</sub>* ein Wert *r* ausgewählt, unabhängig vom Startwert wird die 
![Feigenbaum Diagram](https://upload.wikimedia.org/wikipedia/commons/7/7d/LogisticMap_BifurcationDiagram.png "Feigenbaum")

Die logistische Gleichung wird neben den Einsatz in der Biologie, für die Beschreibung von chaotischen Systemen genutzt.


FEIGENBAUM ERKLÄREN

GEOMETRISCHE ERKLÄRUNG