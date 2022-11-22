[Pflichtenheft hier bearbeiten](https://docs.google.com/document/d/1ECtyGpHY6ecpbT3cRhTiLyyhtv_H_rzFTAUYl0RKHng/edit?usp=sharing)

[Pflichtenheftpräsi](https://docs.google.com/presentation/d/1R9RK7wwaXzwobRlS4-C_HBv5oPK49hdOsuEWUWpjvsE/edit#slide=id.g17c3d2225a3_0_47)

[Status Report I](https://docs.google.com/presentation/d/1CpJ8OQyCbICtTpSLHUKY71KD03wA2OzpykE1Tvia0XE/edit#slide=id.p)

https://geotiffjs.github.io/geotiff.js/

Fragen:
- Trainingspolygone nach erstellen noch bearbeiten ?
- hochladen mehrerer Datein möglich ?
- Das Docker Problem -> routen werden nicht geladen  
- Wir müssen über ein Input Feld Daten hochladen (z.B. ein GeoTiff) und die Frage ist dann wie man auf der Server Seite mit einem Post Befehl auf die Daten zugreifen kann, die man gerade hochgeladen hat?
Weil man auf der Server nicht auf die Daten der Client Seite zugreifen kann richtig? 
Und wir müssen das auf der Server Seite hochladen, weil wir nur da mit mongodb kommunizieren können


# Alles wichtige zum Projekt

* Corporate Design #57ba86 grün und #005288 blau aus logo

#Bildquellen:
*Esel: https://siegburg.de/stadtleben-aktuelles/newsletter/021659/index.html

# Kursziele und Zeitplan
Geosoftware II ist wahrscheinlich einer der anspruchsvollsten Kurse Ihres Studiums.
Studium. Die Studierenden arbeiten in einer Gruppe an einem Projekt zur Lösung einer komplexen 
Geoinformatischen challenge, an der noch niemand gearbeitet hat und bei der der richtige Weg zu einer akzeptablen Lösung nicht bekannt ist, auch nicht für die Lehrenden. Die Lösung wird darin bestehen
die Auswahl des besten Werkzeugs unabhängig von den bisherigen Erfahrungen mit Programmiersprachen.
Die Schüler führen eine gemeinsame Gruppenarbeit durch und bilden Unternehmen/Teams, die den
Auftragnehmer, die sich um eine vom Auftraggeber, den Lehrkräften, veröffentlichte Projektausschreibung bewerben.
Der Kunde veröffentlicht eine Problemstellung und eine Ausschreibung1 zur Lösung eines
eines relevanten Problems oder Geschäftsfalls. Der Auftragnehmer stellt die Manager, Archi-
Architekten, Designer und Entwickler eines Softwaresystems, das den Stand der Technik
in der Geoinformatik voranzutreiben, in diesem Jahr im Kontext der interaktiven Sammlung von Trainingsbeispielen für
Modelle des maschinellen Lernens (Optimierung ihres Anwendungsbereichs 2). Jede Gruppe bewirbt sich
Jede Gruppe bewirbt sich mit ihrem eigenen Ansatz für das Projekt, setzt ihn um und präsentiert ihn dem Kunden.
tern. Die Gruppen werden ermutigt, ihre Gruppe und ihr Produkt zu benennen, damit sie leicht erkennbar sind,
einschließlich GitHub/GitLab-Organisation, Logo, etc.
In diesem Projekt sammeln die Schülerinnen und Schüler wertvolle Erfahrungen für ihre zukünftige Arbeit als Re
sucher, Projektmanager, Softwareentwickler usw. Die wichtigsten Erkenntnisse aus
Geosoftware II sollten praktische Erfahrungen im Verstehen des Problems eines anderen sein.
Problem eines anderen zu verstehen, eine Softwarelösung dafür zu entwerfen und zu implementieren und dabei die
Projektfristen einzuhalten. Die Kernkompetenzen entwickeln sich rund um den Code und die Programmierung,
insbesondere bei der kollaborativen Softwareentwicklung.


# Themen für Einführungsvorträge
In den ersten beiden Kurssitzungen werden die folgenden Themen von einzelnen
Studenten oder Zweiergruppen präsentiert. Diese Themen bieten Hintergrundinformationen zum Projektrahmen
und Ziele. Die präsentierenden Studierenden sind dann die Experten für das jeweilige Thema, wenn
sich im Laufe des Semesters weitere Fragen ergeben. Die Studierenden müssen ein
ein in Markdown geschriebenes Handout in Form eines Pull Requests auf dem GitHub
Repository Geosoft2/geosoft2-2022 ein in Markdown verfasstes Handout zur Verfügung stellen und können jedes geeignete Mittel zur
Ergebnisse präsentieren.
Die Themen und Zuordnungen werden in GitHub issues mit dem Label 'topic' verwaltet.

# Arbeitsaufwand und Benotung
9 ECTS entsprechen 270 Arbeitsstunden. Davon entfallen 23 Stunden auf die Vorbereitung von Einführungs- und
Einführungspräsentationen, die Teilnahme an Einführungspräsentationen und die Vorbereitung und Teilnahme an
der Abschlusspräsentation und 2 Stunden für das Verfassen des individuellen Berichts. Das ergibt 245
Stunden über 15 Wochen (ohne Weihnachtsferien) für die Projektplanung und
Durchführung. Dies ergibt eine durchschnittliche Arbeitsbelastung von etwas mehr als zwei vollen Arbeitstagen
Arbeitstage pro Woche während des Semesters für jeden Studenten.

![grafik](https://user-images.githubusercontent.com/102729357/196698135-90679606-6b79-48f7-9935-3f2f33fc5574.png)

Die Benotung der Durchführung erfolgt (a) auf der Grundlage einer Gesamtnote für das Ergebnis,
den Projektverlauf, insbesondere die Anpassung und Reaktion auf Herausforderungen und die interne
Kommunikation und Kooperation zwischen den Kollegen und (b) den individuellen (Code-) Beiträgen
Beiträge, wie sie in der Softwareentwicklungsplattform dargestellt sind. Wegen des letzteren,
verlangen wir, dass jeder Student unter seinem eigenen Account beiträgt und als Co-Autor gemeinsame
Commits3. Ein fork & pull Entwicklungsmodell ist sehr zu empfehlen, da es erlaubt
die wichtigsten Pull Requests in einem individuellen Abschlussbericht aufzulisten. Dieser Bericht muss
persönlichen Lernergebnisse, die Rolle(n) im Team und die individuellen Beiträge in einem
tionen in einem einzigen PDF-Dokument (max. 2 Seiten) darstellen.

# 1 Aufforderung zur Angebotsabgabe (Lastenheft)
## 1.1 Projekttitel
Werkzeug zur Abschätzung der Anwendbarkeit von räumlichen Vorhersagemodellen
## 1.2 Problemstellung
Methoden des maschinellen Lernens sind zu einem sehr beliebten Mittel für räumliche Vorhersagen
wie zum Beispiel die Klassifizierung von Fernerkundungsbildern. Ein Grund dafür ist ihre Fähigkeit
nicht-lineare Beziehungen zu lernen und dadurch komplexere Klassifizierungsaufgaben zu lösen.
Ein (manchmal unterschätztes) Problem ist, dass maschinelle Lernalgorithmen nur
aussagekräftige Vorhersagen machen können (z. B. die Landnutzungs-/Bodenbedeckungsklasse, die durch
eines Pixels eines Fernerkundungsbildes), wenn sie auf Daten angewendet werden, die den Daten ähnlich sind
auf denen sie trainiert wurden (Meyer und Pebesma, 2021). "Ähnlich" bezieht sich hier auf die Werte
Wertebereiche der Vorhersagevariablen (z. B. verschiedene Bänder des Fernerkundungsbildes).
Wenn ein trainierter Algorithmus für maschinelles Lernen auf ein neues geografisches Gebiet angewendet wird, ist es
unklar, ob die Pixeleigenschaften in diesem Gebiet den Trainingsdaten ähnlich genug sind
Trainingsdaten ähnlich genug sind, um eine zuverlässige Klassifizierung zu ermöglichen.
Die Area of Applicability ist eine von Meyer und Pebesma (2021) entwickelte Methode
zur Abgrenzung von Bereichen in räumlichen Daten (hier Fernerkundungsbilder), von denen angenommen werden kann
dass es sich um Gebiete handelt, auf die das Modell des maschinellen Lernens zuverlässig angewandt werden kann, um in unserem Fall
Landnutzung/Bodenbedeckung (LULC) zu klassifizieren. Neben der Abgrenzung eines solchen Gebiets
Anwendungsgebietes (AOA) kann dieses Tool auch dazu verwendet werden, Bereiche aufzuzeigen, in denen die Erhebung
zusätzliche Trainingsdaten erforderlich sind, um ein besser anwendbares Modell zu trainieren.
Der AOA liefert wichtige zusätzliche Informationen, die mitgeteilt werden sollten
bei der Anwendung von Methoden des maschinellen Lernens auf räumliche Vorhersageaufgaben, insbesondere wenn
Vorhersagen in großem oder sogar globalem Maßstab, wenn die Trainingsdaten nicht gleichmäßig
über das Zielgebiet verteilt sind. Darüber hinaus kann es als Orientierungshilfe bei laufenden
Trainingsdatenerfassungskampagnen verwendet werden, um die effektive Verteilung von Stichproben
Standorten. Die größten Herausforderungen bei der Anwendung der AOA sind die erforderlichen Kenntnisse
in R, die Wiederverwendung der prototypischen Implementierung durch die Autoren (oder die Neuimplementierung
(oder die Neuimplementierung der Methode von Grund auf), und die erforderliche Infrastruktur für die
(Verarbeitung, Datenmengen).

# 1.3 Über den Kunden
Der Kunde ist ein KMU (kleines und mittleres Unternehmen), das plant, einen webbasierten
einen webbasierten Dienst zu verkaufen, der den Nutzern ein innovatives Toolkit für maschinelles Lernen
Landnutzungskartierung bietet. Die Besonderheit dieses Toolkits besteht darin, dass es die AOA enthält als
ein Standardwerkzeug zur Einschätzung der Anwendbarkeit, um die Zuverlässigkeit der
der resultierenden LULC-Vorhersagen. Darüber hinaus schlägt es Standorte für die Sammlung von
zusätzlichen Proben vor und ermöglicht eine iterative Verbesserung des Trainingsdatensatzes. Die Zielgruppe
Anwender sind Forscher oder Praktiker aus dem Bereich Fernerkundung/Raummodellierung
die:
- maschinelles Lernen für LULC-Klassifizierungen und/oder die Planung von
Kampagnen zur Sammlung von Trainingsdaten
- die für ihre Projekte auf Sentinel-2-Satellitenbilder angewiesen sind
- wissen, wie man Modelle des maschinellen Lernens trainiert und anwendet, aber
- nicht in der Lage oder willens sind, sich auf das Verständnis und die Umsetzung der Berechnungen zu konzentrieren.
der Berechnung des AOA
- an groß angelegten Kartierungs-/Modellierungsanwendungen interessiert sind, aber nicht über die Hard-
Hardware-Komponenten für die Durchführung von maschinellem Lernen und die
Berechnung des AOA auf großen Datensätzen
Das Kundenunternehmen ist daran interessiert, dieses Produkt auf seinen eigenen Servern zu betreiben
Server zu betreiben, um die technologischen Hürden für die Benutzer zu minimieren, die ihre Modelle in
alltäglichen Bildanalyseaufgaben. Die Einnahmen stammen aus der Bereitstellung eines Cloud-Dienstes
(mit minimalen Hardwareanforderungen auf Seiten des Nutzers), der nicht nur die
Vorhersagekarte als Endergebnis liefert, sondern auch die Anwendbarkeit des verwendeten Modells
Modells abschätzt und die Möglichkeit bietet, es zu verbessern, indem er iterativ zusätzliche Trainingsdaten hinzufügt und das Modell erneut
Evaluierung des Modells.

# 1.4 Stand der Technik
Räumliche Vorhersagen mit maschinellem Lernen erfolgen in der Regel durch Training eines Algorithmus
mit Daten von Orten, an denen die Werte der Zielvariablen (vorherzusagende Variable) bekannt sind,
z. B. Landnutzung) bekannt sind, und dann dieses Modell zur Vorhersage der Werte dieser
Zielvariable für das gesamte Gebiet von Interesse vorherzusagen. Während des Trainings lernt das Modell die
Beziehungen zwischen den Prädiktorvariablen (z. B. Pixelwerte in Fernerkundungsbildern) in den Trainingsgebieten
in Fernerkundungsbildern) und der Zielvariablen und nutzt diese Beziehungen für die
die Vorhersage.
Die Leistung der trainierten Modelle muss geschätzt (und optimiert) werden
Dies kann mit verschiedenen Methoden der (räumlichen) Kreuzvalidierung auf der Grundlage der
Felddaten (Ploton et al., 2020; Schratz et al., 2019). Bei der Verwendung dieser Schätzungen
um die Qualität einer Vorhersagekarte in einem völlig neuen geografischen Gebiet zu bewerten, wird
wird davon ausgegangen, dass die Beziehungen zwischen den Vorhersagevariablen und der Zielvariable in dem
Gebiet ähnlich sind wie in den Trainingsgebieten. In der Praxis ist diese Annahme
in der Praxis oft nicht, so dass zusätzliche Mittel zur Einschätzung der Qualität von Vorhersagekarten
Vorhersagekarten, die durch maschinelles Lernen erstellt werden, notwendig sind. Die Berechnung des AOA ist ein
Ansatz, um dies zu erreichen.

# 1.5 Ziele des Projekts
Die Methoden zur Berechnung der AOA sind derzeit als Teil des R-Pakets CAST verfügbar.
Paketes CAST. Das Ziel dieses Projekts ist es, diese Funktionalität größeren Nutzergruppen zugänglich zu machen
Nutzergruppen zur Verfügung zu stellen und direkt in maschinelles Lernen-basierte Bildklassifizierungs
Bildklassifikation als Standardwerkzeug zur Einschätzung der Anwendbarkeit zu integrieren. Das zu entwickelnde System
kombiniert Training, Vorhersage (hier LULC-Klassen) und Anwendbarkeitsabschätzung, und
unterstützt zwei Betriebsmodi:
a) * Der Benutzer gibt ein trainiertes Modell ein und wählt ein Gebiet von Interesse aus: Das System
führt die Klassifizierung im Interessengebiet durch und berechnet die AOA
b) * Der Benutzer gibt ein (trainiertes oder untrainiertes) Modell und Trainingsdaten ein und wählt einen
einen Bereich von Interesse: Das System führt das Training und die Klassifizierung in dem
Bereich von Interesse und berechnet den AOA
Sowohl für a) * als auch für b): * In Teilen des Interessengebiets, die außerhalb des AOA liegen, schlägt das
System ein Stichprobendesign für die Sammlung zusätzlicher Trainingsdaten vor, entweder
nach einer vorgewählten Stichprobenstrategie (z. B.: Zufallsstichproben aus einem bestimmten

Stichprobengröße über den Bereich der Nichtanwendbarkeit), oder durch die Bevorzugung von Orten
mit niedrigeren Bewertungen der Modellanwendbarkeit. Die Nutzer können dann zusätzliche Trainingsdaten hinzufügen
hinzufügen, indem sie diese entweder hochladen oder mit Hilfe der von der Webanwendung bereitgestellten Tools digitalisieren.
Wenn zusätzliche Trainingsdaten zur Verfügung gestellt werden, wird das Modell trainiert und neu bewertet
auf seine Anwendbarkeit in dem betreffenden Gebiet überprüft. Änderungen des Anwendungsgebiets
(im Vergleich zur vorherigen Auswertung) werden hervorgehoben. Dieser Prozess kann wiederholt werden
bis die gewünschte Modellanwendbarkeit erreicht ist.
Das System sollte in einer Client-Server-Architektur entwickelt werden, bei der das Back-
Back-End auf unserer Cloud-Computing-Infrastruktur (AWS) laufen soll und das gesamte
System sollte auf der Grundlage der Containerisierung leicht auf verschiedenen Plattformen zu installieren sein. Auf diese
hoffen wir, auf diese Weise ein konkurrenzfähiges Angebot zu machen und viele Forscher als Nutzer im
LULC-Klassifizierung zu gewinnen, da sie ihre maschinellen Lernmodelle und Trainingsdaten ausführen, auswerten und verbessern können.
und Trainingsdatenkampagnen im Hinblick auf die Anwendbarkeit und Übertragbarkeit
Anwendbarkeit und Übertragbarkeit der Klassifikationsalgorithmen.
Konkrete Anforderungen und der Prozess zur Erfüllung dieses Ziels werden im
folgenden Abschnitt beschrieben.

# 1.6 Anforderungen
Die Anforderungen dieses Projekts sind die Entwicklung einer Software für ein webbasiertes
Toolkit für maschinelles Lernen zu entwickeln, das Folgendes umfasst:
- eine Front-End-Instanz, die die Benutzeroberfläche bereitstellt, einschließlich einer Kartenanwendung
zur Auswahl des interessierenden Gebiets (und ggf. des Datums), eine Schnittstelle zum Hochladen von
Laden von Trainingsdaten (z.B. beschriftete Polygone), eine Schnittstelle zum Hochladen von Satellitenbildern
Satellitenbilder, Werkzeuge zum Digitalisieren und Beschriften neuer Trainingsdaten sowie die Möglichkeit, den
den Algorithmus für maschinelles Lernen auszuwählen und die Hyperparameter zu definieren
- eine Back-End-Instanz, die die eigentlichen Berechnungen durchführt, d. h. das Training des
des definierten maschinellen Lernalgorithmus, die Vorhersage im Bereich des Interesses,
die Berechnung des AOA und die Festlegung neuer Probenahmestellen
Das Front-End visualisiert die Ergebnisse der Vorhersage, des
AOA (mit hervorgehobenen Änderungen im Vergleich zur vorherigen Auswertung) und die Orte, an denen
an denen die Erhebung zusätzlicher Trainingsdaten empfohlen wird. Die Back-End-Instanz
mit einigen Beispieldaten und die Front-End-Instanz sollten zum Zeitpunkt der
Projektübergabe laufen; ein oder mehrere Dockerfile(s), die, wenn sie erstellt und gestartet werden, eine
Instanz des Dienstes unter Verwendung reduzierter Datensätze zur Verfügung gestellt werden.
## 1.6.1 Funktionale Anforderungen
Die folgenden funktionalen Anforderungen erweitern und präzisieren die obigen allgemeinen Anforderungen.
Die folgenden funktionalen Anforderungen erweitern und verdeutlichen die oben genannten allgemeinen Anforderungen, decken aber möglicherweise nicht alle Funktionen ab, die zur Verwirklichung der Projektziele erforderlich sind.
### 1.6.1.1 Dateneingabe
- Unterstützung des Ladens von Trainingsdaten durch direktes Hochladen von Dateien auf den Server
- Unterstützung des Ladens von Satellitenbildern über einen direkten Datei-Upload auf den Server
- Unterstützung zumindest der Dateiformate GeoJSON und GeoPackage für Vektordaten und
GeoTIFF für Rasterdaten
- BONUS-Funktion: Der Server erkennt und verarbeitet automatisch (greift auf,
Satellitenbilder aus anderen Quellen, die für das Modelltraining und die
und Vorhersagen auf der Grundlage der Standorte und Ausdehnungen des Interessengebiets
und den Trainingsdaten (und dem gewählten Zeitpunkt)
- Beispielsatellitendaten für Demonstrationszwecke werden auf dem
Server bereitgestellt

### 1.6.1.2 Vearbeitung
- Implementierung mindestens eines Standard-Algorithmus für maschinelles Lernen zur LULC-Klassifizierung
cation zur Unterstützung von Training und Vorhersage auf Sentinel-2-Satellitenbilddaten
- implementiert die Berechnung des AOA
- die automatische Berechnung der vorgeschlagenen Probenahmestandorte implementieren
- dem Benutzer die Möglichkeit geben, das Zielgebiet zu spezifizieren (rechteckig)
- Ermöglicht es dem Benutzer, neue Trainingsdaten zu digitalisieren und zu beschriften
- BONUS-Feature: Ermöglicht die Auswahl zwischen verschiedenen etablierten Algorithmen für maschinelles Lernen
Algorithmen und/oder die Definition von Hyperparametern, die das Verhalten eines
Verhalten eines Algorithmus steuern
- BONUS-Feature: Ermöglicht es dem Benutzer, eine niedrigere Auflösung für die Berechnung von Vorhersagen und AOA zu spezifizieren
Vorhersagen und AOA in einer geringeren Auflösung als der nativen Auflösung des verwendeten Satellitenbildes
- BONUS-Funktion: Ermöglicht es dem Benutzer, das Zielgebiet mit Hilfe von Polygondaten
(z.B. durch Hochladen einer Datei oder Digitalisieren am Bildschirm)
### 1.6.1.3 Visualisierung
- Visualisierung der Trainingsorte (falls zutreffend) und des Zielgebiets auf einer Karte
- Visualisierung der resultierenden Vorhersage auf einer Karte
- Visualisierung des AOA auf einer Karte
- Visualisierung von Orten, an denen die Erhebung zusätzlicher Trainingsdaten empfohlen wird
- Visualisierung (Hervorhebung) von Änderungen des Anwendungsgebiets im Vergleich zur vorherigen
der vorherigen Auswertung

### 1.6.1.4 Download
- ermöglicht den Download der Vorhersagekarte in einem Standard-Rasterdatenformat
- Ermöglicht den Download der AOA in einem Standard-Rasterdatenformat
- Ermöglicht den Download der empfohlenen Standorte für die Trainingsdatenerfassung in einem
Standard-Vektordatenformat
- ermöglicht den Download des trainierten Modells (falls zutreffend)

### 1.6.1.4 Bereitstellung
- Docker/Docker-Compose-Konfigurationen werden für die Paketierung und Bereitstellung verwendet
- Das entwickelte System kann auf jedem beliebigen Hostsystem eingesetzt werden, ohne dass zusätzliche
Softwareanforderungen außer aktuellen Versionen von Docker/docker-compose
- das entwickelte Back-End kann bei mindestens einem Cloud-Anbieter bereitgestellt werden, der
in Abstimmung mit dem Kunden

## 1.6.2 Nicht-funktionale Anforderungen
### 1.6.2.1 Schulung und Demonstration 
Für Schulungs- und Demonstrationszwecke muss eine Ein-Klick
Ein-Klick-Setup zur Bereitstellung eines Testszenarios muss bereitgestellt werden. Das Szenario muss einen
Datensatz und einen Prozess enthalten, der eine schnelle Auswertung ermöglicht, d.h. Verarbeitungszeiten von weniger als 20
Sekunden. Diese kleinen Datensätze können in den Software-Containern enthalten sein. Der
Auftragnehmer stellt ein Testskript oder eine Testsuite zur Verfügung, um den Demoprozess auszuführen und die
mit einem einzigen Befehl oder Klick zu validieren.

### 1.6.2.2 Wartbarkeit 
Die entwickelte Software muss als Open-Source-Software veröffentlicht werden
unter einer von der OSI genehmigten Lizenz gemäß den Lizenzanforderungen veröffentlicht werden. Der Auftragnehmer
muss die Lizenzkompatibilität mit anderer verwendeter oder erweiterter Software sicherstellen.
Ein etablierter Build- und Paketierungsworkflow sowie ein Abhängigkeitsmanagement
muss angewendet werden, z. B. R-Pakete für R, npm für JavaScript oder PyPI-Pakete für
Python. Wenn mehr als eine Programmiersprache in einer Komponente verwendet wird, müssen verschiedene
Build- und Paketierungsschritte mit einem Makefile skriptiert werden.
Die Dokumentation zum Bauen, Installieren, Testen und Konfigurieren des Systems muss
Dokumentation muss in Markdown-formatierten Dokumentationsdateien erstellt werden, die das entsprechende Markup
für Listen, Links, etc. Die Dokumentation muss auf einer Online-Website zur Verfügung gestellt werden.
Eine gemeinsame Testsoftware, z. B. testthat for R, muss verwendet werden, um Unit- und
Integrationstests für alle Anforderungen zu realisieren.

### 1.6.2.3 Benutzerfreundlichkeit 
Das System muss eine intuitive Nutzung unterstützen, so dass die
Zielgruppe seine Funktionen ohne weitere Dokumentation nutzen kann. Gemeinsame Praktiken
für webbasierte Benutzeroberflächen und Interaktionsparadigmen sollten angewendet werden.
Die Benutzeroberfläche und die Visualisierung müssen für farbenblinde Benutzer geeignet sein. 
Das System muss mit Browsern getestet und voll funktionsfähig sein, die mindestens 80 % der derzeitigen Nutzer repräsentieren.

### 1.6.2.4 Leistung 
Im Allgemeinen muss eine Benutzerinteraktion zu einer Änderung der Anzeige innerhalb von
1 Sekunde führen, damit sich der Benutzer auf seinen aktuellen Gedankengang konzentrieren kann; komplexe Seiten
komplexe Seiteninhalte können asynchron geladen werden; interaktive Visualisierungen müssen innerhalb von
0,1 Sekunden reagieren, um dem Nutzer den Eindruck einer direkten Manipulation zu vermitteln.

### 1.6.2.5 Bereitstellung 
Docker muss verwendet werden, um eine einfache Bereitstellung zu gewährleisten. Die verwendeten Images müssen
auf Dockerdateien beruhen, die als Teil des Quellcodes veröffentlicht werden, und alle Basis-Images
sollten auf Docker Hub (oder vergleichbar) gehostet werden.

### 1.6.2.6 Projektmanagement 
Der Kunde muss Zugang zum Online-Aufgabenmanagement des Auftragnehmers erhalten, um den Fortschritt zu verfolgen.
Online-Aufgabenverwaltung des Auftragnehmers erhalten, um den Fortschritt zu überwachen.

# 1.7 Leistungen und Fristen
Angebot Das Angebot (Pflichtenheft5) muss dem Auftraggeber über das Learn-
Web bis spätestens 1. November 2022, 12:00 Uhr MEZ beim Auftraggeber eingereicht werden. Es muss einen Umsetzungsplan für alle
Umsetzungsplan für alle Anforderungen der Ausschreibung (Lastenheft) sowie einen
Zeitplan für die Umsetzung in einem einzigen PDF-Dokument enthalten. Das Angebot muss
User Stories, die alle Anforderungen umsetzen. Das Lastenheft kann in deutscher oder englischer Sprache verfasst sein.
Sein Inhalt sollte den üblichen Standards für Inhalt und Struktur von Angeboten entsprechen.
Änderungen Das Angebot ist eine verbindliche Vereinbarung zwischen Auftraggeber und Auftragnehmer. Alle
Änderungen am Angebot nach der ersten Annahme bedürfen einer schriftlichen Bestätigung (E-Mail) durch die
anderen Partei. Der Auftragnehmer kann Änderungswünsche per E-Mail an den Auftraggeber richten an
sowohl an edzer.pebesma@uni-muenster.de als auch an christian.knoth@uni-muenster.de richten.
Eine Änderungsanfrage enthält eine kurze Zusammenfassung der Änderungen im Text der E-Mail und
eine aktualisierte Version des Angebots als Anhang.
Schlusslieferung Die Schlusslieferung muss am Tag vor der Schlusspräsentation
Präsentation am 1. Februar 2023 eingereicht werden und die folgenden Elemente enthalten
1. Projektbericht (in Englisch oder Deutsch)
(a) ein einzelnes PDF-Dokument, das über Learnweb eingereicht wird
(b) Inhalt des Deckblatts: Projekttitel, Teamname (optional), Verweise auf alle
Teile der Lieferung (Code, Dokumentation, etc.)
(c) Bildschirmfotos aller relevanten UI-Komponenten und Arbeitsschritte
(d) Beschreibung, wie alle Anforderungen/Benutzergeschichten aus dem Angebot erfüllt wurden
2. kommentierter Quellcode (Kommentare in Englisch) in einem einzigen Code-Repository auf
ZIVGitLab, GitLab.com, oder GitHub.com; Lieferung in mehr als einem Repository
muss vom Kunden formell akzeptiert werden
3. gebrauchsfertige Docker-Images in einer öffentlichen Registry (wenn mehrere Images mit Docker-
Compose-Konfiguration) und Dockerfiles
4. Installations- und Wartungsdokumentation (Englisch, Online-Website, Quelle
kann im Repository oder in einem separaten Repository enthalten sein)
Abnahmekriterien Die Abnahmekriterien umfassen die Erfüllung aller funktionalen
funktionalen und nicht-funktionalen Anforderungen, wie im angenommenen Angebot beschrieben, und die
vollständige und termingerechte Abgabe aller Leistungen.