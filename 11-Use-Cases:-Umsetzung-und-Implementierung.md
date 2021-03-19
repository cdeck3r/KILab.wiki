# Login & Logout vornehmen & Pausenreminder aktivieren

![Diagramm Login/Logout](https://github.com/cdeck3r/KILab/blob/master/bilder/diagramm_login_logout.png)

Der Use Case Login & Logout wird durch das Scannen von NFC Tags gestartet. Für jeden Bereich im KI Lab gibt es jeweils zwei NFC Tags - einen für den Login und den anderen für den Logout. Den NFC-Tags sind URLs hinterlegt, die in IFTTT auch Webhooks genannt werden. Die URL enthält den Schlüssel des IFTTT-Accounts, den Namen des IFTTT Events und weitere optionale Parameter, die aussagen, ob es sich um ein Login oder Logout handelt und in welchem Bereich der Scan stattgefunden hat. Ein solcher Webhook wird folgendermaßen gestaltet:

https://maker.ifttt.com/trigger/{event}/with/key/{key}?value1={value1}&value2={value2}

{event} ist das IFTTT-Event, welches durch den Aufruf des Webhooks gestartet werden soll. In diesem Use Case entweder _Login_ oder _Logout_

{key} ist der Schlüssel des IFTTT-Accounts, über den der Prozess läuft. Dieser Key ist zu finden unter https://ifttt.com/maker_webhooks -> Documentation

{value1} und {value2}, also alles nach dem __?__, sind optional und hierbei werden Parameter übergeben, die im Anschluss weiterverwendet werden können. In diesem Use Case gibt es nur einen Value der übergeben wird, nämlich den Bereich im KI Lab, in welchem der NFC Tag gescannt wurde und in dem sich der Besucher ein- oder ausloggt.

Je nachdem ob es sich um ein Login oder Logout handelt werden verschiedene IFTTT-Events ausgelöst. Beide Events sorgen dafür, dass eine neue Zeile in ein Google Spreadsheet geschrieben werden. Die Zeile wird in IFTTT formatiert. IFTTT-Webhooks haben einige Variablen, in IFTTT werden diese _ingredients_ genannt. Darunter fallen auch die Values (z.B. {value1}). Bei der ingredient _OccurredAt_ handelt es sich um einen Zeitstempel, den man durch Formatierung der Spreadsheet-Zeile in seine Einzelteile aufteilen kann. Es folgt die Formatierung der Spreadsheet-Zeile im "Then-Teil" des IFTTT-Applets:

![Formatted Row](https://github.com/cdeck3r/KILab/blob/master/bilder/formatted_row_login_logout.png)

Der dreifache Trennstrich ||| wird verwendet um in die nächste Zelle zu schreiben. Die Zeile startet mit der ingredient _EventName_, also entweder Login oder Logout. Die nächsten beiden Zellen filtern das Datum aus der ingredient _OccuredAt_ und innerhalb des Spreadsheets wird das Datum im zweiten Aufruf zum Wochentag umformatiert. Es folgt die Uhrzeit und zuletzt Value1 mit dem Namen des Bereichs im KI-Lab sowie Value 2, der ebenfalls den Status Login oder Logout beinhaltet. Ein Login erhält den Wert 1 und ein Logout den Wert -1. Innerhalb des Spreadsheets gibts es eine weitere Zelle, in der die Anzahl Personen im KI-Lab durch das Summieren der Werte (1 & -1) ermittelt wird. Ein Login-Event (1) addiert um eins und ein Logout-Event (-1) subtrahiert um eins.

Die daraus errechnete Spalte wird wiederum durch ein weiteres IFTTT-Applet mit einem Wordpress-Blog verknüpft. Somit wird stündlich ein neuer Blogeintrag mit der aktuellen Besucherzahl des KI-Labs veröffentlicht. Dieser Blog ist unter [https://kilabvisitors.wordpress.com/blog/](https://kilabvisitors.wordpress.com/blog/) zu finden und ein beispielhafter Blogeintrag sieht wie folgt aus:

![Blogeintrag](https://github.com/cdeck3r/KILab/blob/master/bilder/blog.png)

Das aktuelle Spreadsheet kann unter folgendem Link besichtigt werden: [Spreadsheet](https://docs.google.com/spreadsheets/d/1sim0hMaJunkvlcnmc8c2NHRlnVoS7n0ol_xKYufP1o0/edit?usp=sharing)

![Spreadsheet-Ausschnitt](https://github.com/cdeck3r/KILab/blob/master/bilder/ausschnitt_login_logout.png)

Hier wird ein beispielhafter Montag dargestellt. Aus dem Spreadsheet lässt sich entnehmen, dass um 8:00 Uhr ein Meeting in der Meeting Area mit 3 Personen stattfand. Um 11:00 scheint das Meeting zu enden und die Teilnehmer loggen sich aus. Um 14:00 Uhr betritt eine Person das KI Lab und meldet sich in der Office Area an, um dort für zwei Stunden zu arbeiten. Im Anschluss loggt sich die Person wieder aus. Am Ende des Tages ist die Zelle mit der Anzahl der Gesamtbesucher wieder leer und nimmt deshalb den Wert Null an.

Der Use Case läuft komplett über das Web, benötigt keine lokalen Server und ist kostenfrei. Der komplette Prozess wird mithilfe eines kostenlosen  IFTTT-Accounts (3 Applets) gesteuert und ist persistent erhalten, also läuft er 24/7. Die Besucher, die den NFC-Tag scannen, benötigen jedoch einen Internetzugang, der beispielsweise ebenfalls über einen NFC-Tag am Eingang des KI Labs erlangt werden kann.

### Ausblick

Das Daten, die im Spreadsheet gesammelt werden können für Prognosen der Raumbelegung verwendet werden. In dieser Hinsicht bestehen Überschneidungen mit dem Use Case "Besucher zählen". Beide Use Cases zählen die Anzahl der Besucher im KI Lab, sodass die Use Cases als gegenseitiges Monitoring eingesetzt werden könnten, indem die Datenerfassung beider Use Cases regelmäßig abgeglichen werden, sodass Fehler in der Erfassung erkannt und ein Lösungsansatz ermittelt werden kann. Zusammen mit dem Use Case "Besucher zählen" sollten sich über die Zeit genügend Daten ansammeln, um erfolgreiche Vorhersagen zu treffen. Die Daten können jedoch nur erfasst werden, wenn die Besucher auch gewillt sind, die vorgesehenen NFC Tags regelmäßig zu scannen. Falls die Besucher die Funktion nicht Nutzen sollten zusätzliche Anreize geschaffen werden, um die Besucher dazu zu bewegen die Funktionen zu verwenden. Ein solcher Anreiz wäre beispielsweise der Blogeintrag, der stündlich veröffentlicht wird. Somit kann beispielsweise auch von zu Hause oder unterwegs überprüft werden, ob sich viele Besucher im KI Lab aufhalten oder eher weniger Personen anzutreffen sind und sich der Weg ins KI Lab lohnt oder nicht.

## Pausenreminder

Der Pausenreminder wurde nun als Push-Notification implementiert, da eine Implementierung mit Philipps Hue Lampe den Pausentimer lediglich für eine Person tracken würde. Somit würde jeder Besucher eine dedizierte Philipps Hue Lampe benötigen, damit der Use Case wie geplant umgesetzt werden könne. Stattdessen wurde der Use Case so implementiert, dass eine Push-Benachrichtigung an das Handy gesendet wird, welches den NFC-Tag eines Logins gescannt hat.

![Diagramm Login+Pausenreminder](https://github.com/cdeck3r/KILab/blob/master/bilder/diagramm_pausenreminder.png)

### Funktionsweise

Eine Person, die den NFC-Tag Login innerhalb der Meeting Area oder Office Area scannt, wird zu einer Webseite weitergeleitet. Auf dieser Webseite kann diese Person nun durch das Aufrufen des Links den Login sowie den Pausenreminder starten. Sobald der Link aufgerufen wird öffnet sich ein neues Browserfenster, mit der Nachricht, dass das Login-Event gestartet hat. Dieses Fenster kann geschlossen werden. Wichtig ist, dass das Fenster mit dem Link nicht geschlossen wird, sodass der Timer aktiv bleibt und nach 90 Minuten eine Push-Benachrichtigung absenden kann. Falls der Pausenreminder abgebrochen werden soll, dann reicht es, das Browserfenster zu schließen. In der folgenden Abbildung ist die Webseite zu sehen:

![Webseite für den Login und den start des Pausenreminders](https://github.com/cdeck3r/KILab/blob/master/bilder/Website_Login_Pausenreminder.png)

Der Webserver für diese Applikation wurde mit [Python Flask](https://flask.palletsprojects.com/en/1.1.x/) implementiert. Dieser startet die HTML-Seiten, die der Besucher, welcher die NFC-Tags scannt aufruft. Für die Push-Benachrichtigungen wird das JavaScript Framework [Push.js](https://pushjs.org/) verwendet. Der Code ist in GitHub als ZIP-Datei zu finden unter: [https://github.com/cdeck3r/KILab/blob/master/Login_Pausenreminder.zip](https://github.com/cdeck3r/KILab/blob/master/Login_Pausenreminder.zip).

### Ausblick
Der aktuelle Stand des Use Cases verwendet einen lokalen Server mit einer lokalen URL. Um diesen Use Case effektiv einzusetzen, muss eine öffentliche URL verwendet werden. Dafür muss der Webserver am HHZ eingerichtet werden oder durch einen externen Provider gehostet werden. Für die öffentliche URL benötigt man eine Domäne. Dafür könnte die Domäne des HHZs oder des KI Labs verwendet werden, sodass der Server dort eingerichtet wird und über das Netzwerk öffentlich gemacht wird.

Falls der Use Case verändert werden soll, reicht es den Code geringfügig anzupassen. Die Push-Benachrichtigung kann in der Datei _root.js_ angepasst werden, indem dort die Funktion _pushnotif_ umgeschrieben wird. Die Dauer des Pausentimers kann in den jeweiligen HTML-Seiten angepasst werden.

# Raumklima messen - Die Environmental Station
Unsere Enviromental Station misst Raumtemperatur, Luftfeuchtigkeit, barometrischer Druck sowie Luftqualität. 
Dazu wird folgendes benötigt: 

Hardwarekomponenten: 

* Raspberry PI 4
* BME680 Shuttle Board
* Pin Kabel 

Als erster wird die Sensorplatine, wie folgt an die GPIO-Stiftleiste (General Purpose Input/Output) des Raspberry Pi angeschlossen.
![](https://github.com/cdeck3r/KILab/blob/master/bilder/PI%20-%20BME680.png)

Der BME680-Sensor kommuniziert mit dem Raspberry Pi über einen Bus namens I2C (eye-squared-see), hbei dem es sich um einen 
ein seriellen Kommunikationsbus handelt, welcher zwei Drähte benötigt. Diese beiden Kommunikationsdrähte werden 
als serieller Takt (SCK) und serielle Daten (SDA) bezeichnet. Zusätzlich 
zu den beiden Kommunikationsdrähten müssen wir den Sensor auch mit Strom (3,3 V, oder 3V3) und Masse versorgen.
![](https://github.com/cdeck3r/KILab/blob/master/bilder/Environmental%20Station.jpg)

Nun kommen wir zu den Vorbereitungen im Softwarebereich: 

Wir werden eine SD-Karte mit balenaOS über einen Download aus dem balenaCloud-Dashboard flashen und das Gerät hinzufügen,
 um das Projekt zu pushen und die Dinge so einzurichten, dass es später leicht aktualisiert werden kann.

Als Erstes müssen Sie ein balenaCloud-Konto einrichten, d. h. Sie müssen sich anmelden, falls Sie das noch nicht getan haben,
 eine Anwendung hinzufügen und ein Gerät hinzufügen.

![](https://assets.balena.io/blog-common/2018_balenaDash/download_image.gif)

Im Anschluss wird das Image auf die SD Karte des Raspberrys geflasht.
Nach Start des Raspberrys müsste er im Dashboard der Balena Cloud erscheinen. 

![](https://www.balena.io/blog/content/images/2018/11/image18.png)


Nachdem man die Applikation Balena Sense hinzugefügt hat, laufen folgende Services auf dem Raspberry:

![](https://github.com/cdeck3r/KILab/blob/master/bilder/Services.png)

### Funktionsweise

Dieses Projekt hat 5 Hauptkomponenten, die in 5 Dienste aufgeteilt sind. Dies sind die Namen der Dienste, die Sie auf Ihrem balenaCloud-Dashboard sehen werden:

* InfluxDB - Eine Datenbank, die für die Speicherung von Sensormesswerten verwendet wird.
* Sensor - Die Python-Bibliothek und der Code, um auf den Sensor zuzugreifen, Messwerte zu erfassen und sie in der Datenbank zu speichern
* Grafana - Wird für die Erstellung eines Dashboards mit Graphen und Berichten verwendet
* MQTT - Mit dem man nicht nur die Möglichkeit hat, die Daten in die Datenbank zu schreiben, sondern diese auch als Schnittstelle für andere Anwendungen verwenden kann. 
* Telegraf - Telegraf ist der Agent, mit dem Sie Metriken von Ihren Sensoren und Systemen sammeln können.

Der BME680-Sensor von Bosch liefert uns Messwerte für Temperatur, Luftfeuchtigkeit, Druck und einen Gasgehalt, der als Widerstand angegeben wird. 

![](https://github.com/cdeck3r/KILab/blob/master/bilder/technische%20Komponente.png)

Das Grafanaboard, welches unsere Sensordaten visualisiert, zeigt nun folgende Daten an: 

![](https://www.balena.io/blog/content/images/2019/06/Screenshot-2019-06-17-at-11-27-03.png)

In diesem Dashboard ist nun ein Alarm hinterlegt, welcher beim Überschreiten eines Schwellenwertes einen Webhook aufruft. 
Diese Webhook-URL verändert per IFTTT die Farbe einer im Labor verbauten Philips Hue Lampe, was die Darstellung der Sensordaten nicht nur auf das Dashboard begrenzt. 

![](https://github.com/cdeck3r/KILab/blob/master/bilder/HUE.png)

Eine leichte Datenextrahierung ist ebenfalls über das Dashboard im CSV-Format möglich. 

### Erzeugte Daten

Bisher hat die Environmental Station einige Daten erzeugt, der Heizalgorithmus des Raumes ist deutlich durch Temperatur- und Luftfeuchtigkeitskurven zu erkennen. Aufgrund der niedrigen Frequentierung des Raumes durch die COVID-19 Pandemie haben sich noch keine Relationen zwischen Besuchern und Veränderung der Luftqualität aufzeigen lassen.  

### Datenexport

![](https://github.com/cdeck3r/KILab/blob/master/bilder/Datenexport.gif)

### Ausblick 

Den zur Verfügung stehenden Daten können eine Vielzahl an Möglichen Anwendungen aus dem Bereich Machine Learning zugeschrieben werden. Es können unterschiedlichste Szenarien untersucht werden, z.B. wie sich die Luftqualität verändert, wenn sich eine bestimmte Anzahl von Leuten in einer bestimmten Zeitspanne im Raum aufhalten. 

Ferner gibt es sehr interessante mögliche Anwendungen. Der Gassensor kann flüchtige organische Verbindungen (VOCs), flüchtige Schwefelverbindungen (VSCs) und andere Gase wie Kohlenmonoxid und Wasserstoff im ppb-Bereich (parts per billion) erkennen, was dem Anwender die Möglichkeit gibt, Modelle zu entwickeln und diese auf ihre spezifische Anwendung zu trainieren, um damit zum Beispiel unterschiedliche Kaffeesorten zu erkennen. 

# Besucher zählen & Prognose bereitstellen

### Aufbau: 

<img src="https://github.com/cdeck3r/KILab/blob/master/bilder/Raumbelegung_Aufbau.PNG" width="850">

### Architektur:
<img src="https://github.com/cdeck3r/KILab/blob/master/bilder/Raumbelegung_Architektur.PNG" width="850">

### Beschreibung 

Der Raspberry Pi ist mit dem KI Lab Netzwerk verbunden. Am Raspberry Pi ist eine Kamera und ein Google Coral (TPU = Tensor Processing Unit) zur Inferenz Beschleunigung angeschlossen.

Auf dem Raspberry Pi werden TensorFlow Lite und OpenCV installiert. TensorFlow Lite ist ein Open-Source Deep Learning Framework, wohingegen der OpenCV eine freie Programmbibliothek mit Algorithmen zum maschinellen Sehen bildet. Mithilfe von TensorFlow Lite und OpenCV ist die Personenerkennung über die Webcam möglich. Mit einem selbstgeschriebenen Programm wird die Anzahl der erkannten Personen in eine Datei als Zahl ausgegeben. Diese Zahl kann dann mittels Python Flask abgefragt werden. Flask ist ein Mikroframework, mit dem sich Web-Apps als Python-Programme aufsetzen lassen.

Mit der Anwendung „KILAB Webserver“ wird das Prediction Diagramm bereitgestellt. Dabei liest die Anwendung aus einer manuell bereitgestellten Exceldatei die Vorhersagen für den heutigen Tag aus. Mit dem Pygal Framework wird anschließend ein Diagramm erzeugt und in die KILAB Webanwendung integriert.

### Übersicht Softwarekomponenten

[Raspberry Pi:](https://github.com/cdeck3r/KILab/tree/master/Besucher%20z%C3%A4hlen%20%26%20Prognose%20bereitstellen/Raspberry%20Pi)
* [KILAB Webserver (Diagramm)](https://github.com/cdeck3r/KILab/tree/master/Besucher%20z%C3%A4hlen%20%26%20Prognose%20bereitstellen/Raspberry%20Pi/KILAB_Webserver)
* [Personenerkennung mit Google Coral](https://github.com/cdeck3r/KILab/tree/master/Besucher%20z%C3%A4hlen%20%26%20Prognose%20bereitstellen/Raspberry%20Pi/coral)
* [API zum Abrufen der aktuellen Personenzahl](https://github.com/cdeck3r/KILab/blob/master/Besucher%20z%C3%A4hlen%20%26%20Prognose%20bereitstellen/Raspberry%20Pi/coral/countApi.py)

Auf einem separatem Rechner:
* [KNIME Analytics Plattform](https://www.knime.com/knime-analytics-platform)
  * [Workflows zu Generierung der Vorhersage Daten](https://github.com/cdeck3r/KILab/tree/master/Besucher%20z%C3%A4hlen%20%26%20Prognose%20bereitstellen/Knime%20Workflows)

### Hilfreiche und weiterführende Links:

* [Autostart mit .desktop Dateien auf dem Raspberry Pi](http://raspberry.tips/raspberrypi-einsteiger/raspberry-pi-autostart-von-skripten-und-programmen-einrichten)

* [Personenzählung](https://github.com/giaru/IoT)

* [Einstieg und aktueller Funktionsumfang der umgesetzten Use Cases: Besucher zählen & Prognose bereitstellen (Zusammengefasst: Raumbelegung)](https://github.com/cdeck3r/KILab/blob/master/Besucher%20z%C3%A4hlen%20%26%20Prognose%20bereitstellen/Raspberry%20Pi/Getting%20Start.md)


### Daten aus dem KILAB
Aufgrund der aktuellen Pandemielage konnten keine Daten zu den Use Cases "Besucher zählen" und "Besucherprognose bereitstellen" erfasst werden. Daher wurden realitätsnahe, synthetische Schätzdaten generiert, um das Einlernen und Testen der Anwendung zu ermöglichen. Dieses Vorgehen ist insbesondere bei der Entwicklung von KI-Anwendungsfällen von KMU verbreitet. Oftmals haben kleine und mittelständische Unternehmen keine ausreichend große Datengrundlage, um KI-Anwendungen auszuprobieren und damit den Wettbewerbsvorteil der innovativen Technologien ins Unternehmen zu integrieren. Um dies trotzdem zu gewährleisten, fördert das Bundesministeriums für Bildung und Forschung Projekte zum Thema „Erzeugung von synthetischen Daten für Künstliche Intelligenz“. (Bundesministerium für Bildung und Forschung, 2020).

<img src="https://github.com/cdeck3r/KILab/blob/master/bilder/Raumbelegung_Beispiel_Lerndaten.PNG" width="850">


Diagramm Beispiel:

<img src="https://github.com/cdeck3r/KILab/blob/master/bilder/Raumbelegung_Diagramm.PNG" width="700">


### Ausblick

Der Use Case hat ein großes Automatisierungspotenzial. Dies beginnt mit der Datenerfassung der aktuellen Personenanzahl im KILAB. Zur Abfrage der aktuellen Besucheranzahl besteht bereits ein Beispiel Knime Workflow. Dieser kann erweitert und mittels eines Scripts in regelmäßigen Abständen abgerufen werden. Die Prediction Workflows lassen sich auch auf diese Weise automatisieren. Eine automatisierte Übertragung der Prediction Datei auf den Raspberry Pi ist auch denkbar.

Des Weiteren kann die Vorhersage weiter optimiert werden, beispielweise mit weiteren Parametern oder durch das Anpassen des Naive Bayes Learner.

Die aktuelle Webanwendung zeigt die Vorhersage für den heutigen Tag an. Dies kann erweitert werden mit der Vorhersage für die nächsten Tage oder Wochen.

Zuletzt kann der Webserver öffentlich gestellt werden und auch in eine bereits veröffentlichte Webseite integriert werden.

Quelle:
Bundesministerium für Bildung und Forschung (2020): Richtlinie zur Förderung von Projekten zum Thema „Erzeugung von synthetischen Daten für Künstliche Intelligenz“. Internet: https://www.bmbf.de/foerderungen/bekanntmachung-3068.html, abgerufen am: 24.02.2021.
Lerndaten Beispiel: