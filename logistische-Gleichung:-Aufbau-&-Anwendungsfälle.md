# Die logistische Gleichung
Die logistische Gleichung eignet sich zum Untersuchen der Eigenschaften von nichtlinearen dynamischen Systemen.  

Dynamische Systeme sind zeitlich Abhängige Modelle eines Prozesses. Der Verlauf des Modelles ist abhängig von den Startbedingungen(-werte). 
Mit den exakt selben Startwerten verhält sich ein solches Modell gleich, also aus den selben Input wird ist ein selber Output zu erwarten. 
Dabei hat die Startzeit kein Einfluss auf den Verlauf des Systems. Bei der logistischen Gleichung handelt es sich eine zeitdiskretes System, das heißt, dass der Zustand des Modells sich nicht kontinuierlich ändert, sondern pro Integration.  
Nichtlineare Systeme werden nicht immer durch eine Proportionalität erklärt, also die Ursache ist nicht immer Proportional zur Wirkung.  

## Herleitung
Die logistische Gleichung wurde 1837 von Pierre Francis Verhulst eingeführt, um die Population einer Spezies zu modellieren.  
Er ist davon ausgegangen, dass es eine Population mit einer Anzahl *X<sub>n</sub>* an Lebewesen gibt. Diese Population ist nicht konstant, sondern ändert sich stetig. Diese Änderung ist von der Geburten- und Sterberate dieser Population abhängig. Diese Raten sind wiederum von verschiedensten biologischen Faktoren abhängig. Dieser Faktor *k*, beschreibt die Änderung der Population im darauffolgenden Jahr.  

Daraus folgt, dass die Größe der Population im Folgejahr *X<sub>n+1</sub>* abhängig von der Änderungsrate und den aktuellen Populationstand ist: X<sub>n+1</sub>=k*X<sub>n</sub>  

Würde diese Formel bei einem konstanten *k* fortgesetzt werden, ergibt sich ein exponentielles Wachstum der Population:  

X<sub>n+1</sub>=k\*X<sub>n</sub>  
X<sub>n+2</sub>=k\*X<sub>n+1</sub>  
X<sub>n+3</sub>=k\*X<sub>n+2</sub>  
...  
X<sub>n+m</sub>=k\*X<sub>n+m-1</sub>  
=>  
X<sub>n</sub>=k<sup>n</sup>\*X<sub>1</sub>  

Aufgrund von limitierten Ressourcen in ein Habitat wird bei steigender Anzahl der Population der Kamp um Ressourcen erschwert, weil eine limitierte Anzahl auf Ressourcen auf eine größere Population aufgeteilt werden muss. Das hat zur Folge, dass ab einer gewissen Populationsgröße nicht genügen Ressourcen für Alle da sind und die Sterberate sich erhöht. Deswegen wird es ein Limit der Größe der Population in einem Habitat geben, die maximale Anzahl einer Spezies in einem Habitat *X<sub>max</sub>*. Der Anteil der Population zur maximalen Population *x<sub>n</sub>* ist damit Aussagekräftiger, wie sich eine Population entwickelt.  

x<sub>n</sub>=X<sub>n</sub>/X<sub>max</sub>  

Aus dem selben Grund, warum es eine maximale Population geben muss, ist ein exponentielles Wachstum nicht möglich. Beim Ressourcenkampf hat die Größe der Population auf die Änderung diese Population, also ist die Änderungsrate *k* nicht konstant und Ändert sich abhängig von der Population. Diese Abhängigkeit zwischen der Änderungsrate und der Population wurde von Verhulst untersucht und er fand heraus, dass die Änderungsrate *k* proportional zum Anteil der Differenz der Maximalen Population und der aktuellen Population ist:  

k~((X<sub>max</sub>-X<sub>n</sub>)/X<sub>max</sub>)  
=>  
k~(1-x<sub>n</sub>)  

Die Proportionalität wird mit dem Faktor *r* beschrieben, ist diese Proportionalität abhängig von der Geburten- und Sterberate, sowie alle Faktoren, die diese beeinflussen. 
k=r\*(1-x<sub>n</sub>)  

Diese Rückkopplung der aktuellen Population auf die folgende Population wird in die Formel für die Änderung der Population eingesetzt.  
X<sub>n+1</sub>=k*X<sub>n</sub>  
k=r\*(1-x<sub>n</sub>) 

X<sub>n+1</sub>=r\*X<sub>n</sub>\*(1-X<sub>n</sub>)  

Weil die genaue Anzahl der Population nicht so relevant ist, wie der Anteil zur maximalen Population genommen:  

x<sub>n+1</sub>=r\*x<sub>n</sub>\*(1-x<sub>n</sub>)  

Dies ist die Logistische Gleichung, welche Verhulst verwendet hat um die Population einer Spezies zu modellieren. Mit jeder Iteration (ein Jahr) wird ändert sich die Größe der Population.  

## Aufbau

Der Aufbau der logistischen Gleichung wird anhand des Populationswachstums erklärt. Wichtig hierbei ist der Verlauf der Funktion nach mehreren Iterationen und die Auswirkung der Startparameter auf diesen Verlauf.  

Der Populationsbestand wird anteilig von der maximalen Population angegeben. Somit liegt x<sub>n</sub> im Intervall [0;1], wobei "1" angibt, dass die maximale Population erreicht ist und bei "0" wäre die Population ausgestorben. Der Populationswert zum Zeitpunkt t=0 beschreibt die Größe der Population zum Beginn der Aufzeichnung.  

Wie in der Folgenden Abbildung zu erkennen hat der Startwert keine langfristige Auswirkung auf die Folge. Bei dieser Folge beträgt der r-Wert 2 und es ist zu erkennen, dass bei unterschiedlichen Startpopulationswert x<sub>n</sub> die Folge auf den Wert 0.5 läuft. Auf das Wachstum der Population übertragen, sagt es aus, dass die Population bei 50% der maximalen Population stagniert, also die Anzahl der Lebewesen, welche sterben ist gleich der Anzahl neu geborener Lebewesen dieser Spezies.  

![Github](https://github.com/RedCloud2/logistische_Gleichung/blob/main/images/theorie/logistische_gleichung_abhaenigkeit_von_x0.png "Abhängigkeit von x0")  

Zur dieser Aussage gibt es zwei Ausnahmen, wenn die Startpopulation gleich der maximal möglichen Population ist, also x<sub>n</sub>=1, und wenn es keine Startpopulation gibt (x<sub>n</sub>=0).  

Wenn wir diese x<sub>n</sub>-Werte in die logistischen Gleichung einsetzen würden, wird es ab der nächsten Iteration keine Population mehr geben.  

x<sub>n+1</sub>=r\*x<sub>n</sub>\*(1-x<sub>n</sub>)  

x<sub>n</sub>=0  
x<sub>n+1</sub>=r\*0\*(1-0)  
x<sub>n+1</sub>=0  

x<sub>n</sub>=1  
x<sub>n+1</sub>=r\*1\*(1-1)  
x<sub>n+1</sub>=r\*0  
x<sub>n+1</sub>=0 

![Github](https://github.com/RedCloud2/logistische_Gleichung/blob/main/images/theorie/logistische_gleichung_abhaenigkeit_von_x0_ausnahme.png "Abhängigkeit von x0")  

Wenn x<sub>n</sub> kein langfristige Auswirkung auf den Verlauf der logistischen Gleichung hat, wird *r* den Verlauf der logistischen Gleichung bestimmen. In der folgenden Abbildung wird der Verlauf der logistischen Gleichung bei einen Konstanten Startwert von x<sub>0</sub>=0.5 dargestellt. Es ist zu erkennen, dass sich beim unterschiedlichen Werten von *r* die Funktion anders verläuft. Für die Werte r=0.5 und r=1 läuft der Graph gegen Null. Bei Werten von r=1.5,r=2 und 2.5 wird die Gleichung ab einer Iteration konstant. Bei den Werten r=3 und r=3.5 entsteht ein periodisches Muster.  

![geoffboeing geoffboeing.com/2015/03/chaos-theory-logistic-map/](https://github.com/RedCloud2/logistische_Gleichung/blob/main/images/theorie/logistische_gleichung_abhaenigkeit_von_r_new.png "Abhängigkeit von r")

Mit einer Änderung von *r* wird also der Verlauf der logistischen Gleichung verändert. Um herauszufinden wie *r* auf den Verlauf sich auswirkt, wird sich die logistische Gleichung grafisch angeschaut. In der Abbildung wird sich das Ergebnis einer Iteration der logistischen Gleichung untersucht. Auf der horizontalen Achse wird der Wert *x<sub>n</sub>* abgebildet, also der Anteil der aktuellen Population zur maximalen Population, deswegen ist nur der Intervall [0;1] von Relevanz. Die vertikale Achse bildet *x<sub>n+1</sub>* ab, auf den Anwendungsfall der Population bezogen, die Population des Folgejahres. In diesen Fall wird auch nur der Intervall [0;1] betrachtet.  

Für den Wert r=0 wird *x<sub>n+1</sub>*=0, also die Population würde aussterben. Für Werte r<0 wird die Funktion im Intervall [0;1] negativ, damit würde *x<sub>n+1</sub>* außerhalb des Interpretationsbereich liegen und ist nicht weiter interessant. Bei dem Wert r=4 beträgt der maximale Wert der Funktion x<sub>n+1</sub>=1, damit wäre die maximale Population erreicht. Für alle Werte r>4 würde die Population die maximale Population überschreiten und ist somit nicht relevant. Das Maximum der Funktion wird bei x<sub>n</sub>=0.5 erreicht.  
Somit ist r auf das Intervall [0;4] begrenzt.  

![Geogebra](https://github.com/RedCloud2/logistische_Gleichung/blob/main/images/theorie/logistische_gleichung_erklaerung_r.png "Erklärung r")  

Jetzt ist es interessant, wie sich Folge der logistische Gleichung bei den verschiedenen r-Werte in diesem Intervall verhält. Für r=0 wird x<sub>n+1</sub>=0 und damit bleibt die Folge auf x<sub>n</sub>=0 konstant. Wenn die Eingabe einer Integration gleich der Ausgabe dieser Iteration ist, spricht man von einen Fixpunkt. Sobald ein Fixpunkt erreicht wird, bleibt die Folge konstant. Für r=0 ist also x<sub>n</sub>=1 der Fixpunkt der Folge.  

Es gibt zwei Arten von Fixpunkte: stabile und unstabile. Bei stabilen Fixpunkte konvergiert die Folge zu diesen Fixpunkt, solange |f<sup>1</sup>(x)|<1 gilt. Der Fixpunkt x<sub>n</sub>=0 gilt für jeden Wert von *r*, weil der Wert in der Folgeiteration immer null beträgt. Bilden wird die Ableitung der logistischen Funktion erhalten wir:  

x<sub>n+1</sub>(x<sub>n</sub>)=r\*x<sub>n</sub>\*(1-x<sub>n</sub>)  
x<sup>1</sup><sub>n+1</sub>(x<sub>n</sub>)=r\*(1-x<sub>n</sub>)-r\*x<sub>n</sub>  

Für den Intervall ]0;1[ ist der Betrag der Steigung and der Stelle x<sub>n</sub>=0 für r<=1 immer geringer als eins, somit wird die Folge zu null konvergieren und x<sub>n</sub>=0 ist ein stabiler Fixpunkt für alle r<=1. Die Werte x<sub>n</sub>=0 und x<sub>n</sub>=1 müssen nicht betrachtet werden, weil die Funktion von diesen Werten immer auf null iteriert. Für r>1 ist x<sub>n</sub>=0 ein unstabiler Fixpunkt, also die Folge läuft nicht gegen diesen Fixpunkt, aber sollte dieser Fixpunkt erreicht werden, ist ab dieser Iteration die Folge konstant auf den Fixpunkt. 

![Geogebra](https://github.com/RedCloud2/logistische_Gleichung/blob/main/images/theorie/r_erkl%C3%A4rung_1.png "Erklärung r")  

Der linke Teil der Abbildung zeigt den Verlauf der logistischen Gleichung bei einen Startwert von x<sub>0</sub>=0.2 und einen Wert von r=1.8. Es ist zuerkennen, dass die Folge einen Fixpunkt erreicht. Um herauszufinden, um welchen Wert es sich bei diesen Fixpunkt kann die logistische Gleichung verwendet werden. Ein Fixpunkt ist definiert, das der Input einer Funktion gleich dem Output ist, also für die logistische Gleichung bedeutet das: x<sub>n+1</sub>=x<sub>n</sub>. Eingesetzt in die Gleichung:  

x<sub>n+1</sub>=x<sub>n</sub>  
x<sub>n+1</sub>=r\*x<sub>n</sub>\*(1-x<sub>n</sub>)  
x<sub>n</sub>=r\*x<sub>n</sub>\*(1-x<sub>n</sub>)  
1=r\*(1-x<sub>n</sub>)  
1=r-r\*x<sub>n</sub>  
x<sub>n</sub>=(r-1)/r

Ausrechnen des Fixpunkt für r=1.8:  

x<sub>n</sub>=(1.8-1)/1.8  
x<sub>n</sub>=0.444444...  

Somit können die Fixpunkte der Folge ausgerechnet werden, jetzt muss herausgefunden werden, warum und wie diese Fixpunkte erreicht werden. Im rechten Teil der Abbildung ist der erste Wert *x<sub>1</sub>* markiert.  

![Geogebra](https://github.com/RedCloud2/logistische_Gleichung/blob/main/images/theorie/r_erkl%C3%A4rung_2.png "Erklärung r")  

Diese wurde fortgeführt und es ist zu erkenne, dass sich die Werte immer näher an 0.44444, bis schließlich der Fixpunkt erreicht ist. Fixpunkte treten auf, wenn x<sub>n+1</sub>=x<sub>n</sub> gilt. Eine Funktion, die diese Bedingung immer Erfüllt ist f(x)=x. Deswegen müssen sich alle mögichen Fixpunkte auf dieser Geraden befinden. 

![Geogebra](https://github.com/RedCloud2/logistische_Gleichung/blob/main/images/theorie/r_erkl%C3%A4rung_3.png "Erklärung r")  

In dieser Abbildung wurden die logistische Funktion und f(x)=x dargestellt. Wenn an den Wert von x<sub>n+1</sub>(x<sub>n</sub>) eine Horizontale Gerade ziehen Würde (siehe Abbildung) ist der Schnittpunkt mit der Funktion f(x)=x an der Stelle des Wertes von x<sub>n+1</sub>(x<sub>n</sub>). Wird von diesen Schnittpunkt wieder zur logistischen Gleichung gegangen. Erreicht man den Wert von x<sub>n+2</sub>(x<sub>n+1</sub>). Diese Prozedur (siehe rechten Teil der Abbildung) kann solange vorgesetzt werden, bis der Fixpunkt erreicht wird.  

Jetzt muss überprüft werden ob es sich bei den Fixpunkten f(x)=x um stabile Fixpunkte handelt, also ob die Folgen immer auf diesen Fixpunkt zu laufen. Dafür muss der Betrag der Steigung im Intervall [0;1] der logistischen Gleichung unter eins sein. Es wird das Intervall ]1;4] von *r* betrachtet, weil für den Bereich zwischen null uns eins, wurde der Wert null als stabiler Fixpunkt bestimmt.  

Es liegt ein stabiler Fixpunkt vor, falls diese beiden Eigenschaften gelten:  

x<sub>n+1</sub>(x<sub>n</sub>)=x<sub>n</sub> und |x<sup>1</sup><sub>n+1</sub>| < 1  

Es können die Grenzen der stabilen Fixpunkte berechnet werden, in dem |x<sup>1</sup><sub>n+1</sub>| = 1 gelten muss.  

|x<sup>1</sup><sub>n+1</sub>| = 1  
x<sub>n+1</sub>(x<sub>n</sub>)=x<sub>n</sub>  

|x<sup>1</sup><sub>n+1</sub>(x<sub>n</sub>)|=|r\*(1-x<sub>n</sub>)-r\*x<sub>n</sub>|=1  
x<sub>n</sub>=(r-1)/r  

|r\*(1-x<sub>n</sub>)-r\*x<sub>n</sub>|=1  

|r\*(1-(r-1)/r)-r\*(r-1)/r|=1  

|r-(r-1)-(r-1)|=1  

|2-3r|=1  

Lösung 1: r=1  
Lösung 2: r=3  

Damit ist der Fixpunkt im Intervall [1;3] stabil, also die Folge wird auf den Wert (r-1)/r konvergieren, solange kein anderer Fixpunkt erreicht wird.  

![Geogebra](https://github.com/RedCloud2/logistische_Gleichung/blob/main/images/theorie/r_erkl%C3%A4rung_4.png "Erklärung r")  

Für Folgen mit r>3 gibt es keinen stabilen Fixpunkt, dadurch konvergieren solche Folgen nicht zu einen Fixpunkt. In der Abbildung sind zwei Folgen mit r=3.16 und r=3.5. Der obere Graph springt periodisch zwischen zwei Werten, wo hingegen der untere Graph zwischen vier Werte wechselt.  

Die periodischen Werte sind Fixpunkte einer zweifach Iterierten Funktion f(f(x)), also im unseren Fall x<sub>n+1</sub>(x<sub>n+1</sub>(x<sub>n</sub>)):  

x<sub>n+1</sub>(x<sub>n+1</sub>(x<sub>n</sub>))=r\*(r\*x\*(1-x))\*(1-r\*x\*(1-x))  

Für r=3.16 erhalten wir 3 Fixpunkte. Einmal den instabilen Fixpunkt aus f(x), also (r-1)/r und zwei weitere Fixpunkte aus f(f(x)). Der Fixpunkt aus f(x) ist auch in f(f(x)) instabil und liegt ungefähr bei x<sub>n</sub>=0.68. Die anderen beiden Fixpunkte sind stabil bei 0.53 und 0.79. Die Folge springt zwischen diesen beiden Werten und es entsteht eine periodische Folge.  

![Geogebra](https://github.com/RedCloud2/logistische_Gleichung/blob/main/images/theorie/r_erkl%C3%A4rung_5.png "Erklärung r")  

Ungefähr ab den Wert r>3.57 bricht Chaos aus und es gibt keine periodischen Welterfolge mehr.

Der Wert von *r* entscheidet über den Populationsverlauf, solange kein instabiler Fixpunkt erreicht wird, wie folgt:  
Für r<=1 : Das System hat einen stabilen Fixpunkt bei null und das System wird diesen Fixpunkt erreichen.  
Für 1<r<=3 Das System hat ein stabilen Fixpunkt bei (r-1)/r.  
Für 3<r<~3.57: Das System wiederholt sich Periodisch.  
Für 3.57<r<4: Im System bricht Chaos aus und das System verfolgt keine erkennbare Periode mehr. Kleinste Änderungen am System (von r) haben große Auswirkung auf das Ergebnis  

## Feigenbaum-Diagramm

Das Feigenbaum-Diagramm fasst die Beobachtungen für eine Folge *x<sub>n</sub>* zusammen. Es soll der Zusammenhang von dem Parameter *r* und den langfristigen Verlauf der logistischen Gleichung dargestellt werden. Auf der horizontalen Achse *r* eingetragen und auf der vertikalen Achse die Häufungspunkte der logistischen Gleichung. Die Häufungspunkte geben an, wie häufig ein Wert von der logistischen Gleichung erreicht wird, beim jeweiligen Wert von *r*.  
Für Folgen, die auf einen Fixpunkt laufen, wird der Wert des Fixpunktes deutlich öfters erreicht, als andere Werte. Zum Beispiel werden die ersten 100 Iteration der logistischen Gleichung für den Wert r=0.8 betrachtet. Für die meisten Startwerte von *x<sub>0</sub>* wird die Folge nach spätestens 10 Iterationen auf null sein. Also an 90 der 100 Iteration befindet sich der Wert bei null, dadurch ist null der größte Häufungspunkt. Für periodische Folgen gilt das selbe, nur dass dort die einzelnen Punkte der Periode am häufigsten vorkommen.  
Aus diesem Diagramm kann dann abgelesen werden, wie sich eine Folge entwickeln wird.  
Für jeden Wert von r im Intervall [1;3] zeigt das Feigenbaum Diagramm den stabilen Fixpunkt der logistischen Gleichung an.  
Die Werte, welche sich Periodisch wiederholen, sind aus dem Diagramm erkennbar, dabei ist aber die Reinfolge der Werte nicht erkennbar.

Für r-Werte über 3.57 bricht das Chaos aus, ab diesen Zeitpunkt verändern kleinste Änderungen von r das System so stark, dass Rückschlüsse auf den r-Wert schwerfallen. Es sind keine eindeutige Häufungspunkte zu erkennen, wodurch es schwer fällt aus einen Abbild eines Verlaufes auf die Ursprünglichen Parameter zu schließen.  

![Feigenbaum Diagram](https://upload.wikimedia.org/wikipedia/commons/7/7d/LogisticMap_BifurcationDiagram.png "Feigenbaum")

Die Stellen, an den sich ein Strang des Graphens in zwei Stränge aufteilt, heißen Bifurkationspunkte. Aus dem Diagramm ist zu erkennen, dass der Abstand der Bifurkationspunkte sich verringert. Dieser Abstand verringert sich immer um den Faktor 
<math xmlns="http://www.w3.org/1998/Math/MathML">
  <mi>&#x3B4;</mi>
  <mo>=</mo>
  <mn>4</mn>
  <mo>,</mo>
  <mn>66920</mn>
  <mtext>&#xA0;</mtext>
  <mo>&#x2026;</mo>
</math>
.Dieser Faktor wird die Feigenbaum-Konstanten genannt.  
Die logistische Gleichung wird neben den Einsatz in der Biologie, für die Beschreibung von chaotischen Systemen genutzt.
