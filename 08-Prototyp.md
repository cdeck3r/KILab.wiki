Das Prototyping umfasst die Erstellung dreier Software Prototypen. Die Prototypen werden in der Datenanalyse Software KNIME erstellt. Eine Integration von Hardwarekomponenten findet nicht statt. Die Entwicklung der Prototypen unterstützt dabei, einen kritischen Blick auf die ersten Anforderungen zu werfen sowie ein solides Konzept und schlussendlich ein funktionsfähiges System zu entwickeln. 

Im Fokus des Prototypings liegen alle Use Cases, welche in [07 Use Cases](https://github.com/cdeck3r/KILab/wiki/07-Use-Cases) beschrieben wurden. Da einige Anwendungsfälle miteinander zusammenhängen und/oder nacheinander ablaufen, wurden diese in KNIME zusammengeführt. 


## Use Case 1: Login durchführen
[![Login_Logout](https://github.com/cdeck3r/KILab/blob/master/bilder/Login_Logout.png)](https://youtu.be/N_vnmyvO9Ls)

**Click to play**

Dieses KNIME-Projekt behandelt den Login beziehungsweise Logout der Besucher des KI Labs für die jeweiligen Bereiche. Per NFC Tag können sich die Besucher in die Bereiche einloggen und mit jedem Scan eines NFC Tags wird mithilfe von IFTTT eine neue Zeile in ein Google Spreadsheet eingefügt. Dieses Spreadsheet wird dann in eine CSV Datei umgewandelt und durch den CSV-Reader in den KNIME Workflow eingespeist. Die Daten werden gefiltert, sodass lediglich für die vorhersage relevante Spalten  verbleiben. Im Anschluss werden die Daten mit einem 80/20 Split aufgeteilt. Mit einem _Decision Tree Modell_ werden vorhersagen über die Anzahl der Besucher des KI Labs zu verschiedenen Zeitpunkten getroffen. Die Ergebnisse werden im Anschluss in eine CSV-Datei geschrieben und gespeichert.

## Use Case 2: Besucher zählen


[![BesucherZählerKnimeWorkflow](https://github.com/cdeck3r/KILab/blob/master/bilder/Youtube_Raumbelegung.PNG)](https://youtu.be/0cJSWabIYgM)

**Click to play**


Der Knime Workflow erstellt anhand der bisherigen Besucherzahlen eine Vorhersage für die nächsten Zeitblöcke. Im Workflow werden die erfassten Daten aus einer CSV-Datei gelesen. Die relevanten Daten werden herausgefiltert und in Zeichenketten umgewandelt. In dem Abschnitt _Partitioning_ wird mit zufälligen 70 % der Daten mithilfe des _Naive Bayes Learner_ trainiert. Mit den restlichen 30 % werde die Ergebnisse im _Naive Bayes Predictor_ abgeglichen. Anschließend werden die Ergebnisse in einer CSV-Datei abgelegt und gespeichert.

## Use Case 5: Raumklima messen
[![Willkommen im KI Lab](https://github.com/cdeck3r/KILab/blob/master/bilder/prototypKlima.png)](https://www.youtube.com/watch?v=6ps_x5fRRyM)

**Click to play** 

Realisiert ist hier die kontinuierliche Ermittlung der Raumfeuchtigkeit.
Es wird eine Verbindung zu der MYSQL Datenbank aufgebaut, in welcher die Raumfeuchtigkeit eingetragen ist. Der _DB Query Reader_ liest die Daten aus der Datenbank aus. Der _Column Filter_ extrahiert die notwendige Spalte und dieser Wert wird per _Table Row to Variable_ umgewandelt und somit für die weitere Verwendung vorbereitet. Die _Rule Engine Variable_ beinhaltet die Logik zur Überprüfung und daraus resultierenden Folgeaktivitäten. Der _CASE Switch Data (Start)_ nimmt die Unterscheidung vor und darauf basierend wird der entsprechende _Webpage Retriever_ aktiviert, welcher die entsprechende Hardware (Lampe mit Lichtfarbe) aktiviert. 

