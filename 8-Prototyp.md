###ToDo

-> Youtube Video einbetten 


Das Prototyping umfasst die Erstellung dreier Software Prototypen. Die Prototypen werden in der Datenanalyse Software KNIME erstellt. Eine Integration von Hardwarekomponenten findet nicht statt. Die Entwicklung der Prototypen unterstützt dabei, einen kritischen Blick auf die ersten Anforderungen darzulegen, ein solides Konzept und schlussendlich ein funktionsfähiges System zu entwickeln. 

Im Fokus des Prototypings liegen alle Use Cases, welche in _X Use Cases_ beschrieben wurden. Da einige Anwendungsfälle miteinander zusammenhängen und/oder nacheinander ablaufen, sind diese in KNIME zusammengeführt worden. 


## Use Case 1: Login durchführen
![Login_Logout](https://github.com/cdeck3r/KILab/blob/master/bilder/Login_Logout.png)

## Use Case 2: Besucher zählen
![BesucherZählerKnimeWorkflow](https://github.com/cdeck3r/KILab/blob/master/bilder/BesucherZählerKnimeWorkflow.PNG)
Der Knime Workflow erstellt anhand der bisherigen Besucherzahlen eine Vorhersage für die nächsten Zeitblöcke. Im Workflow werden die erfassten Daten aus einer CSV-Datei gelesen. Die relevanten Daten werden herausgefiltert und in Zeichenketten umgewandelt. In dem Abschnitt _Partitioning_ werden mit zufälligen 70 % der Daten der _Naive Bayes Learner_ trainiert. Mit den restlichen 30 % werde die Ergebnisse im _Naive Bayes Predictor_ abgeglichen. Anschließend werden die Ergebnisse in einer CSV-Datei abgelegt und gespeichert.

## Use Case 5: Raumklima messen
[![Willkommen im KI Lab](https://github.com/cdeck3r/KILab/blob/master/bilder/prototypKlima.png)](https://www.youtube.com/watch?v=6ps_x5fRRyM)

**Klick to play** 

Realisiert ist hier die Ermittlung der Raumfeuchtigkeit.
Es wird eine Verbindung zu der MYSQL Datenbank aufgebaut, in welcher die Raumfeuchtigkeit eingetragen ist. Der _DB Query Reader_ liest die Daten aus der Datenbank aus. Der _Column Filter_ extrahiert die notwendige Spalte und dieser Wert wird per _Table Row to Variable_ umgewandelt und somit für die weitere Verwendung vorbereitet. Die _Rule Engine Variable_ beinhaltet die Logik zur Überprüfung und daraus resultierenden Folgeaktivitäten. Der _CASE Switch Data (Start)_ nimmt die Unterscheidung vor und darauf basierend wird der entsprechende _Webpage Retriever_ aktiviert welcher die entsprechende Hardware (Lampe mit Lichtfarbe) aktiviert. 

