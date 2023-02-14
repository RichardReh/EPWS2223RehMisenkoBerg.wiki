# Einleitung
Dieses Projekt befasst sich mit Gruppenarbeiten sowie dem kollaborativem Arbeiten in Präsenz. Wie in dem Exposé schon erwähnt wurde, ist das Ziels dieses Projektes eine Software zu erstellen, welche solche Arbeiten erleichtert. 

In der folgenden Dokumentation werden wesentliche Aspekte dieses Projektes erläutert. Darunter fallen architekturelle Informationen über das System sowie Planungen, Konzepte und Modelle. 

## Grundkonzept
----- Hier noch Grundkonzept
### Alleinstellungsmerkmal
Dieses Projekt unterscheidet sich in ein paar wenigen Aspekten von Konkurrenten in diesem Feld.

Ein Aspekt wäre die unkomplizierte und schnelle Einrichtung des Arbeitsraumes ohne Registrierung oder Anmeldung, sodass alle Teilnehmer nahezu umgehend starten können. Während der Sitzung werden auch keine versendeten Daten gesammelt und persistent gespeichert, sodass auch Privatsphäre für die Nutzer des Systems gegeben wird.
Andere Anbieter von Software in diesem Gebiet bestehen eher darauf, dass ihr Service erst nach einer Registrierung in dem System verwendbar wird. Darüber hinaus gibt es eine beachtende Menge an Anbieter, welche ähnliche Lösungen bieten. Wenn dann jeder in einer Gruppe ein anderes System verwendet, muss man sich vor der Registrierung noch auf eins einigen. Unser System erleichtert diese Entscheidung gerade für solche diverse Gruppen. Ohne Anmeldung, dem Herunterladen einer Software oder sogar ohne externe Datenkabel, Speichermedien und anderer Hardware kann die Gruppe schnell ihre Information betrachten. Das einzige was dafür gebraucht wird sind die Mitglieder selbst, ein browserfähiges Endgerät, eine Internetverbindung und Informationen und Artefakte, über welche die Gruppe diskutieren möchte.

## Nutzungsproblem und Domäne
In dem Exposé wurden wesentlichen Punkte genannt. Dieses Projekt soll allgemein das kollaborative Arbeiten in Präsenz angenehmer machen. Wichtig hier ist die Information, dass dieses Projekt nicht andere Software ersetzen soll. Das Projekt soll lediglich als Hilfe dienen um Artefakte in Gruppensitzungen anzusehen und dieses mit Zeichenfunktionen zu kommentieren. Kurzgesagt soll das Diskutieren und Besprechen über Artefakte in Gruppen erleichtert werden.

### Problemszenario
Eine Gruppe von Studenten bewältigen eine Projektidee für ein Modul. Da sie alle in der Hochschule sind, möchten sie bevorzugt in Präsenz arbeiten. Dafür setzen sie sich in einem freien Raum, um diesen für ihre Gruppenarbeit zu verwenden. Die Gruppe besteht aus einer Anzahl an diversen Personen mit unterschiedlichen Fähigkeiten, Ideen und ihrer eigenen Arbeitsweise. Daher haben sie unterschiedliche Geräte, mit denen sie es gewohnt sind zu arbeiten. Sie unterteilen sich die jeweiligen Aufgaben und legen mit der Bearbeitung los. Jeder nutzt sein bevorzugtes Medium zum auffassen der gesammelten Informationen. Einer verwendet ein Word-Dokument auf seinem Laptop, der andere besitzt kein Programm und schreibt seine recherchierten Informationen in einen Text Editor und sammelt einige passende Grafiken dazu, und ein anderer wiederum benutzt zwar ein mobiles Endgerät zur Recherche, schreibt seine Informationen aber zusammengefasst in sein College-Block. Irgendwann sind sie nun alle mit ihrem zugewiesenem Teil fertig und haben eine Reihe an Dokumenten und Artefakten, welche zwar alle zur Sache beitragen, aber insgesamt zusammen schwer überblickbar sind. Da jeder ein andere Medium verwendet hat, muss einer nun alle Informationen wieder auf ein Medium zusammenfassen, damit alle Informationen auch für alle gleich überblickbar und zugänglich sind. Dies ist ein enormer Aufwand, welcher leider nicht weg zu denken ist, vor allem wenn man nicht immer nur digitale Medien verwendet, und man somit die Informationen nicht kopieren kann. Insgesamt hat die Gruppe mehr Aufwand und Zeit noch dafür investiert, als es eigentlich insgesamt für die gesamte Gruppenarbeit geplant war.

## Entwicklungsziele
Um die genauen Ziele dieses Projektes zu definieren, wurde eine Zielhierarchie erstellt. Darin wurden Strategische, Taktische und Operative Ziele aufgelistet. 

Strategische Ziele:

1. Kollaboratives Arbeiten für Menschen ermöglichen.
2. Erleichterter Austausch von Information.
3. Privatsphäre für Menschen innerhalb einer kollaborativen Arbeit schaffen.

Taktische Ziele:

1. Erstellung eines Open-spaces für eine gemeinsame Sitzung.
2. Anbieten eines Werkzeuges für das anmerken von Informationen.
3. Teilen von Elementen nur innerhalb der gemeinsamen Sitzung.

Operative Ziele:

1. Webserver (mit HTTP-Protokoll) ermöglicht die Kommunikation in einer Sitzung.
1,1. Synchrone Kommunikation zwischen Clients und Webserver.
2. Hochladen und Anzeigen von Elementen unter den Clients. --> Dadurch Austausch von Informationen.
3. Mittels eines Werkzeuges sollten die geteilten Elemente bearbeitet / ergänzt werden und die ergänzten Informationen sollen für alle Clients live angezeigt werden.
4. Kurzspeicherung der Informationen auf dem Servercache.

## Projektrisiken
In dem Prozess dieses Projekt zu verwirklichen, wurden mit der Zeit immer mehr Projektrisiken erkannt. Aus diesen Risiken werden im weiteren Verlauf Proof of Concepts erstellt. Diese werden später als kleine Prototypen gebaut und getestet.

* Das System soll mit Sitzungen arbeiten. Die Benutzer müssen sich in virtuellen Räumen anhand von einem Code wiederfinden. Ohne der Funktion einer Sitzung scheitert das ganze Projekt, das es ein essentieller Teil ist. Diese Sitzungen sind die Basis des funktionalen Systems.

* Das System müsste auch eine Funktion bieten um diese Sitzungen zu erstellen. Die Benutzer müssten über das System eigene virtuelle Räume erstellen können. Ohne das Erstellen einer Sitzung scheitern weitere Funktionen, wodurch das Projekt scheitern könnte.

* Nach der Erstellung einer Sitzung, muss man dieser auch beitreten können. Das Beitreten einer Sitzung ist auch ein essentieller Teil dieses Projektes. 

* Das Grundkonzept ist es Informationen zu teilen. Vorübergehend sollten Bilder (JPEGs/PNGs) geteilt werden. In der Zukunft dieses Systems muss diese Funktion ausgebaut werden. 

* In dem System sollte man auch die Bilder mit Informationen bestücken. Dies sollte durch einen virtuellen Stift möglich sein

## Projektplan und Modelle
### Domänenmodelle
### Kraftfeldanalyse
### Stakeholderanalyse

# Architektur des Systems
## Recherche der Systemkomponenten
## Bibliotheken und Frameworks
## verwendete Daten
## Interaktion und Kommunikation
### Unterstützung von Endgeräten

# Frontend und UI des Systems
## Ziele des Frontends
## Komponente
### Interaktion mit Server
### verwendete Daten

# Proof of Concepts

# Wichtige Informationen
## Entscheidungen
## Probleme in der Entwicklung
## Theoretische Zukunft des Projektes

# Evaluation

