Das UML Komponentendiagramm dient zur Darstellung der Beziehungen und Struktur der Komponenten in einem System. 
Hierbei sind Komponenten modulare Teile eines Systems, welche unabhängig sind, sie sind in sich geschlossen und kapseln komplexe Strukturen. Einzelne Komponenten könnten bei Bedarf durch äquivalente Komponenten ausgetauscht werden. Abhängigkeiten in einer Software-Architektur werden durch Schnittstellen realisiert. Komponenten können eigene Schnittstellen zur Verfügung stellen sowie Schnittstellen anderer Komponenten beanspruchen.

## Login & Logout durchführen 

Um die Funktionsweise von IFTTT zu erläutern, wurde die Komponente aufgeklappt dargestellt. Sie zeigt, was nach dem Einscannen des NFC Tags passiert. 

![Login Logout durchfuehren KomponentenDiagramm](https://github.com/cdeck3r/KILab/blob/master/bilder/LoginLogoutKD.PNG)

## Pausenreminder aktivieren

Der _Pausenreminder_ als Komponente weist auf die weitere Option hin, die durch das Abscannen des NFC Tags aufgerufen werden kann. 

![Pausenreminder aktivieren KomponentenDiagramm](https://github.com/cdeck3r/KILab/blob/master/bilder/PausenreminderKD.png)

## Raumklima messen

Im Komponentendiagramm des Use Cases _Raumklima messen_ wurde die Komponente "Raspberry PI" bewusst nicht aufgeführt, um eine bessere Lesbarkeit zu gewährleisten. Die Komponenten Telegraf und InfluxDB werden auf dieser Hardware Komponente ausgeführt. Jedoch können diese Software-Komponenten auch auf einem beliebigen anderen Computer implementiert werden. Daher ist der Raspberry PI als optional zu betrachten. 

![Raumklima messen KomponentenDiagramm](https://github.com/cdeck3r/KILab/blob/master/bilder/RaumklimaKD.PNG)

## Besucher zählen & Prognose bereitstellen

Im Komponentendiagramm der Use Cases _Besucher zählen & Prognose bereitstellen_ wurde die Komponente "Raspberry PI" bewusst nicht aufgeführt, um die Lesbarkeit zu gewährleisten. Die Personenerkennung (Datenerfassung) und der Webserver laufen auf dieser Hardware Komponente. Jedoch können diese auch auf einem beliebigen anderen Computer implementiert werden. Daher ist der Raspberry PI als optional zu betrachten. 
Des Weiteren besteht die Personenerkennung (Datenerfassung)-Komponente aus einem Skript, daher wurde auf eine Ausführung der Schnittstellen abgesehen.

![BesucherZaehlen & Prognose bereitstellen](https://github.com/cdeck3r/KILab/blob/master/bilder/BesucherZaehlenKD.PNG)
 