# Einleitung
Dieses Projekt befasst sich mit Gruppenarbeiten sowie dem kollaborativen Arbeiten in Präsenz. Wie in dem Exposé schon erwähnt wurde, ist das Ziel dieses Projektes eine Software zu erstellen, welche solche Arbeiten erleichtert. 

In der folgenden Dokumentation werden wesentliche Aspekte dieses Projektes erläutert. Darunter fallen architekturelle Informationen über das System sowie Planungen, Konzepte und Modelle. 

## Grundkonzept
Dies ist die Version vom Projektanfang gewesen, die sich mittlerweile geändert hat:

Egal ob in Gruppenarbeiten oder Team-Besprechungen, wenn in Präsenz an einer Idee gearbeitet wird, kann dies manchmal etwas schwierig sein die konkreten Ideen miteinander zu besprechen bzw. den anderen rüberzubringen. Da man auch oft versucht die Ideenbestandteile erst mal für sich zu notieren und jeder aus der Gruppe seine Arbeitsweise hat, werden dabei verschiedene Medien benutzt (blankes Papier, Word-Dokument, Textdokument etc.), wobei es dann umso schwieriger wird alle notierten Sachen dann zusammen zu bringen. Und auch wenn alle sich auf ein Medium einigen, arbeitet jeder erst für sich und es entstehen viele Ideenartefakte / Dateien, die nachher schwer zusammenzufassen sind.

Es sollte möglich sein innerhalb einer Gruppe die Ideen besser auszutauschen durch bessere Visualisierung, der Möglichkeit gleichzeitig zusammen an einem großen und Ganzen zu arbeiten sowie durch eine leichtere Unterteilung der Aufgaben. Dazu sollte auch das Internet als Quelle zur Hilfe dienen, um die Ideen besser darzustellen.

Das Ziel wäre es ein System zu konzeptionieren und zu entwickeln, welches eine kollaborative Zusammenarbeit auf einem gemeinsamen Medium durch verschiedene eigene Endgeräte ermöglicht. Durch das gemeinsame zusammenbringen von textuellen Elementen, wie in etwa Notizen/Stichpunkten/Sticky notes, und grafischen Elementen wie Bildern oder Sketchzeichnungen soll am Ende eine Idee entstehen, welche von allen Gruppenmitgliedern besprochen, gesehen und zusammengefasst wird. Während der Arbeit soll jeder die eigenen Ideenteile für sich erstellen und anschließend dem Ganzen gemeinsamen beifügen können. Somit hätte auch jeder die Möglichkeit zuerst einen Punkt konkret zu visualisieren, bevor dieser allen mitgeteilt wird.

Dieses Projekt hat insofern eine gesellschaftliche Relevanz, dass das Arbeiten innerhalb von größeren Gruppen in Präsenz erleichtert bzw. verbessert wird. Es wird die Effizienz des Gruppenfortschritts gesteigert, da alle Gruppenmitglieder parallel auf einem Dokument arbeiten und sich nebenbei persönlich austauschen können. Zudem wird die Zeit der Gruppe effektiver genutzt, indem alle gesammelten Informationen bereits auf einem Medium zusammengefasst sind, wodurch Zeit eingespart wird die man sonst für das Zusammentragen von verschiedenen Beiträgen benutzt hätte.

Quellen:

Eigene Erfahrung aus Gruppenarbeiten in der Schule und im Studium.

http://groups.uni-paderborn.de/psychologie/scha_Gruppen-Teams_Einflussfaktoren%20der%20Gruppenleistung.pdf

https://hochschulinitiative-deutschland.de/blog/gruppenarbeit-vorteile-nachteile


Das aktuelle Grundkonzept ist auf der README.md zu sehen. 

### Alleinstellungsmerkmal
Dieses Projekt unterscheidet sich in ein paar wenigen Aspekten von Konkurrenten in diesem Feld.

Ein Aspekt wäre die unkomplizierte und schnelle Einrichtung des Arbeitsraumes ohne Registrierung oder Anmeldung, sodass alle Teilnehmer nahezu umgehend starten können. Während der Sitzung werden auch keine versendeten Daten gesammelt und persistent gespeichert, sodass auch Privatsphäre für die Nutzer des Systems gegeben wird.
Andere Anbieter von Software in diesem Gebiet bestehen eher darauf, dass ihr Service erst nach einer Registrierung in dem System verwendbar ist . Darüber hinaus gibt es eine beachtende Menge an Anbieter, welche ähnliche Lösungen bieten. Wenn dann jeder in einer Gruppe ein anderes System verwendet, muss man sich vor der Registrierung noch auf eins einigen. Unser System erleichtert diese Entscheidung gerade für solche diverse Gruppen. Ohne Anmeldung, dem Herunterladen einer Software oder sogar ohne externe Datenkabel, Speichermedien und anderer Hardware kann die Gruppe schnell ihre Information betrachten. Das einzige was dafür gebraucht wird sind die Mitglieder selbst, ein browserfähiges Endgerät, eine Internetverbindung und Informationen und Artefakte, über welche die Gruppe diskutieren möchte.

## Nutzungsproblem und Domäne
In dem Exposé wurden wesentlichen Punkte schon genannt. Dieses Projekt soll allgemein das kollaborative Arbeiten in Präsenz angenehmer machen. Wichtig hier ist die Information, dass dieses Projekt nicht andere Software ersetzen soll. Das Projekt soll lediglich als Hilfe dienen um Artefakte in Gruppensitzungen anzusehen und dieses mit Zeichenfunktionen zu kommentieren. Kurzgesagt soll das Diskutieren und Besprechen über Artefakte in Gruppen erleichtert werden.

### Problemszenario
Eine Gruppe von Studenten bewältigen eine Projektidee für ein Modul. Da sie alle in der Hochschule sind, möchten sie bevorzugt in Präsenz arbeiten. Dafür setzen sie sich in einem freien Raum, um diesen für ihre Gruppenarbeit zu verwenden. Die Gruppe besteht aus einer Anzahl an diversen Personen mit unterschiedlichen Fähigkeiten, Ideen und ihrer eigenen Arbeitsweise. Daher haben sie unterschiedliche Geräte, mit denen sie es gewohnt sind zu arbeiten. Sie unterteilen sich die jeweiligen Aufgaben und legen mit der Bearbeitung los. Jeder nutzt sein bevorzugtes Medium zum auffassen der gesammelten Informationen. Einer verwendet ein Word-Dokument auf seinem Laptop, der andere besitzt kein Programm und schreibt seine recherchierten Informationen in einen Text Editor und sammelt einige passende Grafiken dazu, und ein anderer wiederum benutzt zwar ein mobiles Endgerät zur Recherche, schreibt seine Informationen aber zusammengefasst in sein College-Block. Irgendwann sind sie nun alle mit ihrem zugewiesenem Teil fertig und haben eine Reihe an Dokumenten und Artefakten, welche zwar alle zur Sache beitragen, aber insgesamt zusammen schwer überblickbar sind. Da jeder ein anderes Medium verwendet hat, muss einer nun alle Informationen wieder auf ein Medium zusammenfassen, damit alle Informationen auch für alle gleich überblickbar und zugänglich sind. Dies ist ein enormer Aufwand, welcher leider nicht weg zu denken ist, vor allem wenn man nicht immer nur digitale Medien verwendet, und man somit die Informationen nicht direkt kopieren kann. Insgesamt hat die Gruppe mehr Aufwand und Zeit noch dafür investiert, als es eigentlich insgesamt für die gesamte Gruppenarbeit geplant war.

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

1. Webserver (mit Websocket-Protokoll) ermöglicht die Kommunikation in einer Sitzung.
2. Synchrone Kommunikation zwischen Clients und Webserver.
3. Hochladen und Anzeigen von Elementen unter den Clients. --> Dadurch Austausch von Informationen.
4. Mittels eines Werkzeuges sollten die geteilten Elemente bearbeitet / ergänzt werden und die ergänzten Informationen sollen für alle Clients live angezeigt werden.
5. Kurzspeicherung der Informationen auf dem Servercache.

## Projektrisiken
In dem Prozess dieses Projekt zu verwirklichen, wurden mit der Zeit immer mehr Projektrisiken erkannt. Aus diesen Risiken werden im weiteren Verlauf Proof of Concepts erstellt. Diese werden später als kleine Prototypen gebaut und getestet.

* Das System soll mit Sitzungen arbeiten. Die Benutzer müssen sich in virtuellen Räumen anhand von einem Code wiederfinden. Ohne der Funktion einer Sitzung scheitert das ganze Projekt, das es ein essentieller Teil ist. Diese Sitzungen sind die Basis des funktionalen Systems.

* Das System müsste auch eine Funktion bieten um diese Sitzungen zu erstellen. Die Benutzer müssten über das System eigene virtuelle Räume erstellen können. Ohne das Erstellen einer Sitzung scheitern weitere Funktionen, wodurch auch das Ganze Projekt scheitern könnte.

* Nach der Erstellung einer Sitzung, muss man dieser auch beitreten können. Das Beitreten einer Sitzung ist auch ein essentieller Teil dieses Projektes. 

* Das Grundkonzept ist es Informationen zu teilen. Vorübergehend sollten Bilder (JPEGs/PNGs) geteilt werden. In der Zukunft dieses Systems muss diese Funktion ausgebaut werden. 

* In dem System sollte man auch die Bilder mit Informationen bestücken. Dies sollte durch einen virtuellen Stift möglich sein.

## Projektplan und Modelle

Da dieses Projekt in dem Sinne des Moduls Entwicklungsprojekt bearbeitet wurde, hat sich die Gruppe an die gegebenen Zeiten der Audits gerichtet. Diese waren in einem Abstand von 4 Wochen gelegt. Zu jedem Audit war eine Anzahl an Artefakten und Prototypen geplant.

Für den ersten Audit war die Problemstellung und Lösungsidee geplant. Dazu kamen noch wichtige Planungsmodelle wie ein Domänenmodell, eine Zielhierarchie und Spezifikationen der architekturellen Proof of Concepts. Doch nach dem ersten Audit wurde es direkt klar, dass es eine Herausforderung wird, sich vollständig für jeden Audit vorzubereiten. Die Gruppe hatte sich darauf geeinigt iterativ an das Projekt sich ranzutasten.

Aus diesem Grund wurde der folgende Plan erstellt:


1. Projektproblem und Domäne festlegen
2. Problmeszenario erstellen
3. Allgemeine Ziele festlegen 
4. Alleinstellungsmerkmal herausfinden
5. Brainstorming Modell anwenden (Kraftfeldanalyse)
6. Projektrisiken finden
7. Erste Proof of Concepts definieren
8. Zielhierarchie entwickeln
9. Architektur planen
10. Proof of Concepts verwirklichen
11. Main Prototype entwickeln

Im ganzen Verlauf dieses Projektes wurde viele Aspekte und Artefakte iteriert und verbessert. Aus diesem Grund gab es keinen genauen Zeitplan. Es wurde sich trotzdem nach den Terminen der Audits gerichtet. Durch diesen Prozess wurde die Zeit eventuell nicht optimal genutzt, jedoch wurden bestimmte iterierte Teile nach eigenen Wünschen stark ausgearbeitet. Am Ende der Dokumentation wird noch einmal auf das Zeitmanagement eingegangen und wie man es eventuell noch raffinierter hätte gestalten können.

### Domänenmodelle
Durch das iterative Arbeiten und den konstanten Überarbeitungen, wurden eine Reihe von Domänenmodellen erstellt. In diesem Abschnitt wird nur die endgültige Variante des Modells gezeigt. Alle vorherigen Varianten können in den Schaubilder-Ordner oder in den Audits-Ordner wiedergefunden werden.

#### Deskriptives Domänenmodell:

![Deskriptives Domänenmodell](https://user-images.githubusercontent.com/92743195/219943314-f1f8b98c-5288-4ed5-81e1-5d65a1c06b76.png)

Bei der Domänenmodellanalyse haben wir versucht zu überdenken, welche
Domänen und Entitäten eine Rolle spielen und wie die aktuelle kollaborative Arbeit
innerhalb von Gruppen (bspw. Schul/Studium-Gruppen oder Team-Arbeiten) aussieht.
Insgesamt sieht das deskriptive Domänenmodell folgendermaßen aus:
Es gibt einen Raum (oder auch allgemein eine Umgebung) in der Präsenzsitzung(en)
stattfinden können. In diesen Präsenzsitzungen treffen sich die Gruppenmitglieder um
gemeinsam zusammen kollaborativ zu arbeiten. Ein Gruppenmitglied nutzt ein Medium,
auf welchem er seine Informationen zu einem Artefakt zusammenstellt. Dieses Medium
ist entweder auf Papierbasis oder auf einem mobilen Endgerät sowie anderen
aufgelisteten Medien. Die Artefakte, die dann dadurch entstehen können beispielsweise
entweder Notizen oder ein Text auf Papier (eventuell College-Block, Heft, blankes DINA4 Papier), eine Skizze (entweder auf Papier oder digital), eine Word-Datei oder eine
Grafik (und diverse andere Medien) sein. Insgesamt entsteht eine Artefaktsammlung die
aus allen Artefakten besteht, welche alle Gruppenmitglieder erarbeitet haben. Alle
Artefakte sind aber noch nicht für alle Gruppenmitglieder gleich ersichtlich und zugänglich.
Damit aber alle dieselbe erarbeitete Information sehen können, muss noch alles zu einem
Endprodukt zusammengetragen oder zusammengefasst werden.

#### Präskreptives Domänenmodell:


![Präskreptives Modell](https://user-images.githubusercontent.com/92743195/219962461-bcf5f953-0daa-4521-86c7-013265d8bf10.png)

Das nach uns beschriebene präskriptive Domänenmodell beschreibt eine
verbesserte Art, mit der die Gruppenmitglieder kollaborativ arbeiten können. Hierbei ist
nun zu sehen, dass im Gegensatz zu vorher nur noch mobile Endgeräte als ein Medium
benutzt werden um die Informationen zu teilen, da die Arbeit in Präsenz
mit digitalisierter Unterstützung ablaufen soll. Ein Artefakt ist in dem Sinne eine Grafik/Bild oder eine Notiz (eventuell als Text oder Zeichnung oder ähnliches). Zusammen ergibt sich aber ein Endprodukt, welches man aus unserem System exportieren kann. Allerdings ist dies nicht das Hauptziel des Systems, sondern dass die Informationen auf einem Medium für alle synchron und gleich dargestellt werden.

### Kraftfeldanalyse
Um die Situation des Projektproblems weiter zu analysieren, wurde eine Kraftfeldanalyse erstellt. Diese dient zur Identifikation und Visualisierung der treibenden und bremsenden Einflussfaktoren. Im Grunde geht es um entgegengesetzte Kräfte, welche sich blockieren oder fördern. Durch diese Kräfte wird es relativ klar, welche Aspekte eines Problems mehr Aufmerksamkeit benötigen, um eine passende Lösung zu finden. 
Die Gruppe hat sich für dieses simple Modell entschieden, da es einen guten Einblick über Probleme und interessante Aspekte bietet. 

![kraftfeldanalyse](https://user-images.githubusercontent.com/92743195/219944428-697c0b80-b425-4a75-87e7-fd10c024eb03.png)

Aus der Kraftfeldanalyse hat sich das Ergebnis entwickelt, dass es mehr hemmende Faktoren gibt als fördernde. Mit dieser Information kann das System so erstellt werden, dass die hemmenden Faktoren beseitigt werden und es eine Lösung für das Projektproblem gibt.

### Stakeholderanalyse

Um alle beteiligten Personen festzustellen, wurde eine Stakeholderanalyse erstellt. Dabei wurden zuerst grobe Gruppen festgelegt, welche eventuell an dem System interessiert wären. Anhand dieser Gruppen konnte man ein detailliertes Bild einer einzelnen Person erstellen. Mit dieser Information wurde anschließend ein User-Profile erstellt. Dieses dient zu dem Verständnis, welche Personen mit bestimmten Eigenschaften das System verwenden wollen. Anhand möglichen Interessen und Information dieser Personen wurden weitere Aspekte des Systems überarbeitet und verändert. 

#### Stakeholderanalyse - Gruppen
![Stakeholderanalyse Gruppen](https://user-images.githubusercontent.com/92743195/219945204-71a849a3-71a6-4fb7-8ba5-d3bee081c295.png)

#### Stakeholderanalyse - User Profile
![Stakeholderanalyse User Profile](https://user-images.githubusercontent.com/92743195/219945235-7ec41266-1fe8-48ae-a3e3-7e0b55301901.png)



# Architektur des Systems
![Architektur unseres Projekts](https://user-images.githubusercontent.com/92250328/219943639-ad9b0388-0f12-4984-a766-8326b908e1a8.png)


Grundlegend besteht das System aus einem Server und mindestens einem Client (Systemnutzung macht aber erst Sinn ab 2 Clients).

Der Server besitzt 2 Caches, jeweils einen für die Speicherung der an ihn verbundenen Clients und einen für die laufenden Sitzungen, denen die Clients wiederum beitreten können. Außerdem nutzt der Server das Websocket-Protokoll, um als Websocket-Server zu agieren, da über dieses Protokoll die Kommunikation zwischen dem Server und den Clients stattfindet.

Der Cache für die Clients ist ein Hashmap-Objekt, welches in jeden Eintrag die Verbindung zu einem Client speichert.
Und der Cache für die Sitzungen ist ebenfalls ein Hashmap-Obejekt. Hierbei wird aber für jede Session ein Eintrag erstellt mit einer Sitzungs-ID, einem Array, welches die in die Sitzung beigetretenen Clients speichert und dem gerade aktuellstem Bild aus der Session (wird jedes Mal aktualisiert nachdem ein Bild hochgeladen oder annotiert wird).

Die Clients sind vom Aufbau her folgendermaßen zu verstehen:
Jeder Client erhält vom Server eine Client-ID. Diese erhält jeder Client sofort nachdem der Client in einem Browserfenster geöffnet wurde, da diese sofort eine Websocket-Verbindung mit dem Server eingehen und daraufhin das erste Event auslösen, welches zum Erhalten der eigenen Client-ID führt.
Die Websocket-Verbindung zum Server wird ebenfalls gespeichert und kann (programmatisch) auch referenziert werden. Nachdem ein Client einer Sitzung beigetreten ist, speichert dieser auch die zugehörige Sitzungs-ID, da diese gebraucht wird um entsprechend Daten nur an alle Clients (über den Server) zu senden, die sich ebenfalls in derselben Sitzung befinden. Wenn ein Bild in der Sitzung hochgeladen wird, speichern alle Clients das Bild bei sich im Cache ab, um wiederum das unbearbeitete Bild referenzieren zu können (für das Abrufen Bildes vor allen Änderungen, die damit gemacht werden können).
Außerdem hat jeder Client auch sein eigenes Wiederherstellungsarray, welches jedes mal Bildinformationen speichert mit dem jeweils veränderten Schritt durch das Annotieren mit einem Stift, unabhängig davon welcher Client etwas am Bild verändert hat. Durch dieses Array lassen sich Schritte rückgängig machen, so lange bis die Schritte wieder zurück zum Originalbild führen.
 


## Bibliotheken und Frameworks

Als Bibliotheken bzw. Frameworks wurden Node.JS verwendet um darüber mittels der Express-libary einen Endpunkt für das öffnen eines Clients im Web zu ermöglichen und ausgelagerte Dateien wie das CSS für das Frontend und Javascript für die Anwendungslogik des Clients mit zu senden, sobald der Client im Browser geöffnet wird. Dazu wurde ein Websocket npm-Package benutzt, dank welchem sich ein Websocket-Server aufsetzen lässt, der wiederum Verbindungen von Clients über das Websocket-Protokoll zulässt und auf Nachrichten individuell reagieren kann. Wir haben uns für das Websocket-Protokoll entschieden, weil das Protokoll einige Vorteile gegenüber dem HTTP-Protokoll bietet wie:

- Sie sind Event-basiert und können daher für Echtzeit-Kommunikationen verwendet werden.

- Sie behalten eine persistente Voll-Duplex Verbindung, wodurch sich Client und Server gleichzeitig und unabhängig voneinander Daten senden können.

- Im Gegenzug zu HTTP haben sie keine Request/Response Methoden, die jedes Mal mit einem großen Header in der Anfrage gesendet werden.

- Websockets sind etwa 5 - 7 Mal schneller als das HTTP-Protokoll.

Diese Punkte sollten unserer Idee zu Gute kommen, wenn Bilder mit eventuell hohen Dateigrößen versendet werden. Durch die Geschwindigkeitsvorteile der Websockets dürften wir eine schnellere Übertragung erwarten und insgesamt die Benutzung des Systems schneller und angenehmer machen. Websockets sollten sich aber auch eignen, da eventuell viele Clients etwas gleichzeitig senden möchten und die Websockets die vielen Anfragen gleichzeitig senden können, weil das Protokoll voll-duplex ist. Wir verwenden dieses npm-Package: ,,https://www.npmjs.com/package/websocket" für die Websocket-Kommunikation, weil wir damit bereits aus einem früheren Projekt Erfahrungen gesammelt haben und somit etwas nehmen, das wir schon besser kennen um damit etwas neues bauen.

Quellen:

https://ably.com/topic/websockets-vs-http#:~:text=Unlike%20HTTP%2C%20where%20you%20have,request%2Fresponse%2Dbased%20methods.

https://browsee.io/blog/websocket-vs-http-calls-performance-study/#:~:text=As%20is%20clear%20from%20the,not%20much%20to%20choose%20from.


## Events und die dabei verwendeten Daten

Wie schon gesagt, wird bei jeder Interaktion eine Payload erstellt, die den Methodennamen des Events und die dazu benötigten Daten enthält, daher wird in den folgenden Events der Methodenname nicht extra erwähnt.

* Connect: Ein neu geöffneter Client versucht sich zu verbinden und speichert die Verbindung ab, sobald der Server die Verbindung akzeptiert, kommt vom Server eine neu erstellte Client-ID zurück, die sowohl vom Server als auch vom Client für zukünftige Interaktionen gespeichert werden.

* Create: eine neue Sitzung soll erstellt werden, wobei der Server seine Client-ID mitsendet, damit der Server anhand dieser wieder eine Antwort mit der Sitzungs-ID zurücksenden kann. Bei diesem Event erstellt der Server eine neue Sitzung, welche dann im Sitzungs-Cache des Servers gespeichert wird. Im Client wird die Sitzungs-ID vorläufig gespeichert um diese auf dem Front End anzuzeigen, jedoch wird sie wieder aktualisiert falls der Client einer Sitzung mit einer anderen ID beitritt oder eine neue Sitzung erstellt. Sobald der Client einer Sitzung richtig beitritt, speichert er diese ,,permanent" ab (zumindest solange der Client nicht beendet wird). 

* Join: Beim Join soll der Beitritt eines Clients in eine Sitzung ausgelöst werden. Dazu sendet der Client wieder seine Client-ID, die Session-ID dessen Sitzung er beitreten will und den Nutzernamen des Clients. Daraufhin wird der Client und die Session auf dem Server anhand der ID´s ausfindig gemacht  und dann wird die CLientID in das Array des Sitzungs-Objekts ,,gepusht". Damit wäre der Client aus Sicht des Servers nun der Sitzung beigetreten, aber um es dem Client noch klar zu machen, sendet er eine weitere Payload an alle Clients innerhalb der Sitzung. In dieser wird das Sitzungsobjekt mit gesendet, damit die Clients anhand derer alle alle Nutzernamen auf dem Frontend ausgeben können (und wenn schon ein Bild in der Sitzung vorhanden ist, auch das Bild direkt laden können).
 
* Upload/Get Image: Ein Bild soll von einem Client an alle anderen Clients übermittelt werden. Hierbei kann das Event entweder durch das direkte hochladen eines Bildes (vom Gerätespeicher aus) oder durch das annotieren des Bildes mit dem virtuellem Stift ausgelöst werden. Dafür muss der sendende Client eine Payload wieder mit seiner Client-ID, seiner Sitzungs-ID, dem Bild und einer Information ob das Bild an ganz neues Bild ist oder nur eine annotierte Version des Bildes. Dann lädt der Server das Bild in das Sitzungs-Objekt und sendet das Bild an alle Clients, außer an den sendenden Client zurück. Das Bild wird anschließend von allen Clients die es erhalten im Front End auf das HTML-Canvas gezeichnet. Das Bild wird in das Wiederherstellungsarray ,,gepusht", damit in anderen Events die einzelnen Annotationsschritte wieder rückgängig gemacht werden können. Anschließend speichern die Clients das Bild als das ,,InitialImage" ab, prüfen ob das Bild ein ,,komplett neues Bild" also nicht dasselbe Bild nur annotiert ist, und setzen das Wiederherstellungsarray zurück, da das neue Bild keine Annotationen die rückgängig gemacht werden können enthalten kann. Die Information darüber, ob das Bild ganz neu ist oder nicht, ist in der erhaltenen Payload enthalten.

* Undo Image: Ein Annotationsschritt des Bildes soll rückgängig gemacht werden. Dafür wird zuerst beim sendenden Client der neueste Eintrag aus dem Wiederherstellungsarray gelöscht und anschließend wird der vorletzte Eintrag auf das Canvas gezeichnet. Daraufhin wird eine Payload mit der Client- und Sitzungs-ID an den Server gesendet, der wiederum die Nachricht an alle betroffenen Clients innerhalb derselben Sitzung (außer wieder an den sendenden Client zurück) weitersendet, die alle dasselbe bei sich wiederholen. Dass man es auf diese Weise macht, hat den Vorteil, dass bei diesem Schritt aber auch beim Clear Image Event kein neues Bild gesendet werden muss und damit nicht unnötig große Datenmengen versendet werden müssen, sondern jeder Client lediglich auf sein bereits vorhandenes vorheriges Bild zurückkehren kann. Es wird auf diese Weise bei jedem Client der aktuelle Stand des Wiederherstellungsarrays synchron bzw. gleich gehalten. Wenn das Wiederherstellungsarray keine oder nur einen Eintrag hat, wird mit derselben Logik wie beim Clear Image Event fortgefahren.

* Clear Image: Das Wiederherstellen des Originalbildes für alle Clients. Im Grunde wird hierbei nur direkt das Wiederherstellungsarray zurückgesetzt und dann das gespeicherte Originalbild ,,initialImage" in das Canvas geladen. Dann wird eine Payload erstellt (enthält wieder nur die Client- und Server-ID), die wieder and alle anderen Clients derselben Sitzung weitergesendet wird, damit diese genau dasselbe bei sich tun.

* Error: Ein Fehler ist unterlaufen. Dies passiert in dem Fall, wenn beispielsweise versucht wird einer Sitzung beizutreten die nicht existiert oder dass es versucht wurde einer Sitzung beizutreten, ohne dass eine Nutzername eingegeben wurde.


## Interaktion und Kommunikation

Die Daten, die zwischen den Client(s) und dem Server versendet werden, sind allesamt zusammengefasste ,,Payloads" im JSON-Format. Darin befindet sich immer ein Methodenname (als String), welcher das konkrete Event kennzeichnet und die für die Methode benötigten Daten (können von jedem Datentyp sein, egal ob Integer, String, Arrays oder wie in unserem Fall auch ganze Bilder entweder im ,,base64" oder ,,ImageData" Format).

### Unterstützung von Endgeräten

Das entwickelte System kann auf allen browserfähigen Endgeräten laufen. Solange man eine Internetverbindung hat und eine Browser verwenden kann, sollte das System funktionieren. Der Arbeitsbereich des Canvas (Das Bild was man bemalen kann) wurde auch so erstellt, dass es sich an die Größe des Bildschirmes anpasst. Es bestehen ein paar Bugs und Probleme, die mit dem bestücken der Information zu tun haben. Im weiteren Verlauf der Dokumentation werden diese noch einmal aufgegriffen. 

# Frontend und UI des Systems

Das Frontend sollte die Funktionalen Ziele in sofern beachten, dass die Funktionen des Systems möglichst erkennbar und einfach durchzuführen sind. Es sollte nicht von den Hauptaufgaben der Gruppenarbeit ablenken und direkt ersichtlich machen, wie das System zu verwenden ist. Hinzu sollte es dem Benutzer die Kommunikation mit anderen Clients ersichtlich machen, wobei bei uns dabei der Fokus auf dem Austausch der Bilder und Annotationen liegt. Aber auch das Anzeigen der verbundenen Clients ist etwas, das mit dem Benutzer über das Frontend kommuniziert wird. So weiß man, wer in der Sitzung alles teilnimmt, und kann ausschließen, dass jemand aus der Gruppe noch nicht in der Sitzung beigetreten ist.

Das Frontend wurde daher auch eher simpler gehalten, um eben die Übersichtlichkeit und den Fokus auf die Hauptfunktion (dem, Bilderaustausch in der Live-Sitzung) zu wahren. Es wurde weniger auf eine konkrete Schriftart oder Farbe geachtet außer, dass diese nicht zu auffällig wirken sollten. Es geht, wie schon gesagt eher um ein funktionales Frontend, damit die Kommunikation zwischen den Clients über den Server ermöglicht wird. Dabei haben wir zum Beispiel dafür gesorgt, dass das Bildfenster mit der Leiste für das Annotieren erst erscheint, wenn man einer Sitzung beigetreten ist. Viel mehr ging es aber eher um die Proportionen auf dem Frontend. Der Hauptbestandteil, das hochgeladene Bild soll in der Mitte des Frontends erscheinen. Dabei sollte die Proportion des Bildes auf allen Geräten gleich gut aussehen, wenn es auch auf mobilen Endgeräten wie Tablets genau so gut aussehen soll. Dabei haben wir zum einen natürlich mit Media queries gesorgt, damit auf unterschiedlichen Größen das Frontend sich anpasst und dabei vor allem das Bild gleich gut erkennbar bleibt, aber wir mussten auch allgemein überlegen, wie man das Bild unabhängig von der Auflösung des Bildes immer auf jedem Gerät gut darstellen könnte (Dazu im Problemteil des Wikis mehr).

Allgemein ist das Frontend durch mehrere CSS-Dateien organisiert, sodass wir eine Datei für Variablen, eine als Reset- eine als die Base und noch eine für das gliedern der Komponenten nutzen. Die Komponenten bilden die Struktur des Frontends wie folgt:

- Die Bar an der oberen Bildschirmseite bietet die Funktionen für das Erstellen und Beitreten einer Sitzung durch entsprechende Eingabefelder und Knöpfe zum auslösen dieser Funktionen. Dazu folgt in derselben Bar unser Logo und ein Knopf zum Hochladen. Diese 3 Dinge (Sitzungsfunktionen, Logo und Upload-button) wurden auseinander gehalten, indem diese Bar als Flexbox dargestllt wird, mit einer Eigenschaft die die 3 Bestandteile dieser Bar im gleichen Abstand auseinanderhält. Die Sitzungsfunktionen bilden ebenfalls eine Flexbox, damit diese als ein Bestandteil in der Bar auseinandergehalten werden können.

- Das Hochgeladene Bild ist auf einem Canvas in der Mitte des Bildschirms. Es wird immer auf eine Breite von 60% der Bildschirmbreite erzwungen, sodass wir immer auf jedem Gerät dieselbe Proportion für das Bild haben, und kein Bildschirm durch ein zu große Darstellung des Bildes benachteiligt werden sollte.

- Über dem Canvas befindet sich eine Leiste mit den Einstellungen des Annotationswerkzeuges, wobei es sich auch nach der Breite des Canvas-Elements richtet. Das heißt, es sollte auch immer bei 60% der Bildschirmbreite liegen. Dies ist ebenfalls eine Flexbox, wobei die einzelnen zusammengehörigen funktionalen Bestandteile nochmal in einzelne Flexboxen unterteilt werden, um sie in vernünftigen Abständen voneinander zu halten.

- Die Darstellung der Namen wird durch eine absolute Position gehandhabt, wobei die Liste der Namen sich (je mehr Nutzer es gibt) nach unten erweitert. Sollte es zu viele Nutzer gleichzeitig geben, lässt sich diese Liste scrollen, um alle Namen trotzdem sehen zu können.

Insgesamt sollten die Komponenten eine möglichst gute Übersicht über die Funktionen und Bedienung des Systems liefern. Sie fokussieren sich auf die kommunikativen Ziele, bei denen vor allem alles Live sichtbar sein muss, aber auch leicht zu verstehen und schnell bedienbar ist. Das Frontend ist auch so ausgelegt, dass es der Gruppe an Nutzern möglich ist schnell zum Hauptbestandteil des Systems zu kommen, da wir das Ganze natürlich Ad-hoc machen wollen.



# Proof of Concepts

## Open-Space Sitzung
* Beschreibung:
Eine Sitzung in der sich eine Anzahl an Clients wiederfinden. Darin können Informationen zwischen Clients ausgetauscht werden.

* Exit-Kriterien:

Open-Space Sitzung finden statt, die Clients sind miteinander verbunden und können sich gegenseitig sehen.


* Fail-Kriterien:
Es gibt keine synchrone Open-Space Sitzung.
Beigetretene Nutzer sehen nicht direkt den aktuellen Stand.

* Fallbacks:
Kein Fallback möglich, da es eine essentielle Funktion ist.

## Erstellung einer Open-Space Sitzung

* Beschreibung:
Anwender können eine neue Open-Space Sitzung erstellen, in dem Sie durch einen Knopf einen Code erstellen.

* Exit-Kriterien:
Eine Open-Space Sitzung und dessen Beitrittscode wurde erstellt.

* Fail-Kriterien:
Einer Open-Space Sitzung lässt sich nicht erstellt.
Der Code für die open-Space Sitzung lässt sich nicht generieren.

* Fallbacks:
Erstellung einer alternativen Beitrittsmöglichkeit z.B. mit QR-Code Generierung.

## Beitritten einer Open-Space Sitzung

* Beschreibung:
Anwender können einem bereits erstellten Raum beitreten.

* Exit-Kriterien:
Anwender treten anhand eines "Codes" / "Links" einem Raum erfolgreich bei.
Anwender sieht den synchronisierten Stand (die Information) des Raumes nach dem beitreten.

* Fail-Kriterien:
Einer vorhandenen Sitzung kann der Anwender nicht beitreten.

* Fallbacks:
Da es eine essentielle Funktion ist, kann hierfür kein Fallback erstellt werden.

## Teilen von Information (Bild / Notizen)

* Beschreibung:
Der Anwender kann eigene Information teilen (Ein Bild hochladen / mit virtuellem Stift auf dem Bild malen)

* Exit-Kriterien:
Alle Anwender können die geteilte Information synchron sehen.
Jeder Anwender hat die Möglichkeit seine Information zu teilen (Bilder können nicht gleichzeitig geteilt werden)

* Fail-Kriterien:
Die geteilte Information wird nicht angezeigt oder nicht synchron angezeigt.
Die Anwender können nichts teilen.

* Fallbacks:
Andere Funktionsart für das Teilen von Information verwenden (Streaming).
Andere Dateienarten für das Teilen verwenden.	

## Bestückung von Information anhand von virtuellem Stift 

* Beschreibung:
Ermöglichen des Beschriften / Zeichnen auf der geteilten Fläche wie mit einem Stift, wobei das gezeichnete an alle Nutzer in der Sitzung synchron mitgeteilt wird.

* Exit-Kriterien:
Das zeichnen / Beschriften funktioniert und die daraus entstehende Grafik wird für alle Nutzer synchron dargestellt.

* Fail-Kriterien:
Die Zeichnungen / Beschriftungen werden nicht übermittelt.
Die Zeichnungen / Beschriftungen werden zwar übermittelt, werden aber nicht für alle korrekt synchron dargestellt.
Das Zeichnen / Beschriften funktioniert nicht.

* Fallbacks:
Stattdessen eine andere Art zum hinzufügen von Information erstellen (Text / Notizen)





# Probleme in der Entwicklung

Anfangs wurde versucht die Kommunikation zwischen den Clients über ,,Peer to Peer" zu ermöglichen. Dadurch hätte man es eventuell schöner darstellen können, wenn jemand zeichnet, dass alle anderen den Zeichnungsvorgang live mitverfolgen können. Leider klappte das nicht und wir mussten stattdessen das Aktualisieren von Informationen zwischen den Clients auf eher asynchroner Weise umsetzen. Wir konnten dies leider auf Grund des Websocket-packages nicht konkret umsetzen, da diese scheinbar (vermutlich) nicht damit kompatibel ist. Wir haben versucht einer Anleitung zu folgen, die den Peer to Peer Code erklärt hat, aber uns ist dann beim Versuch aufgefallen, dass dabei ein anderes Package für die Websockets benutzt wurde. Da wir nun aber schon den gesamten Code schon die Ganze Zeit mit dem von uns verwendeten package geschrieben haben, konnten wir die Idee mit Peer to Peer nicht mehr umsetzen. Ansonsten müssten wir unser gesamtes Projekt komplett neu schreiben, was wiederum viel zu viel Zeit kosten würde und wir nebenbei nicht mal unsere Ziele erreichen könnten. Andere Websocket-libaries unterstützen entweder unseren versuchten Ansatz, andere aber wie Websocket.IO haben peer to peer sogar bereits ab Werk mit enthalten.

Unser Ansatz es mit Peer to Peer umzusetzen sieht wie folgt aus, es ist ein Ausschnitt aus dem gesamten Code um es auf den Peer To Peer Anteil des Codes zu reduzieren:

Eingebunden wurde noch ein script für den Peer to Peer Code:

    <script src="https://unpkg.com/simple-peer@9.7.2/simplepeer.min.js"></script>

-

    //LOGIK FÜR PEER TO PEER CONNECTION
    function onPeerData(id, data) {
    console.log(`data from ${id}`, data);
    }
    function connect() {
        // cleanup peer connections not in peer ids
        Object.keys(peerConnections).forEach(id => {
            if (!peerIds.includes(id)) {
                peerConnections[id].destroy();
                delete peerConnections[id];
            }
    });
    if (peerIds.length === 1) {
        initiator = true;
    }
    peerIds.forEach(id => {
        if (id === clientId || peerConnections[id]) {
            return;
        }
        let peer = new SimplePeer({
            initiator: initiator
        });
        peer.on('error', console.error);
        peer.on('signal', data => {
            ws.send(JSON.stringify({
                "method" : 'signal',
                "id" : clientId,
                "sessionId": sessionId_for_image_send,
                data
            }));
        });
        peer.on('data', (data) => onPeerData(id, data));
        peerConnections[id] = peer;
    });
    }

    function signal(id, data) {
        if (peerConnections[id]) {
            peerConnections[id].signal(data);
        }
    }

    function broadcast(data) {
        Object.values(peerConnections).forEach(peer => {
            peer.send(data);
        });
    }

    function onPeerData(id, data) {
        drawLine(JSON.parse(data));
    }

    // LOGIK FÜR DEN IMAGE UPLOAD
    const image_input = document.querySelector("#image_input");
    //var uploaded_image = "";

    //image_input.addEventListener("change", function(){
    //    const reader = new FileReader();
    //    reader.addEventListener("load", () => {
    //        uploaded_image = reader.result;
    //        document.querySelector("#display_image").src = uploaded_image
        var imageLoader = document.getElementById('image_input');
        imageLoader.addEventListener('change', handleImage, false);
        var canvas = document.getElementById('imageCanvas');
        var context = canvas.getContext('2d');

        // DRAW FUNKTION NUR FÜR PEER TO PEER
        function draw(data) {
            context.beginPath();
            context.moveTo(data.lastPoint.x, data.lastPoint.y);
            context.lineTo(data.x, data.y);
            context.strokeStyle = data.color;
            context.lineWidth = Math.pow(data.force || 1, 4) * 2;
            context.lineCap = 'round';
            context.stroke();
        }


Als wir im Projekt an dem Punkt waren, dass das Annotieren von Informationen/Zeichnen auf dem Bild ermöglicht werden sollte, stießen wir auf ein Problem mit der konkreten Position zum Zeichnen. Die Position des gezeichneten Striches und der tatsächlichen Position der Maus war zu weit auseinander und schien immer größer zu werden, je weiter unten rechts auf dem Bild gezeichnet wird. Dies haben wir letztendlich behoben, indem wir einen Faktor errechnet haben, den man mit der bestimmten Mausposition multiplizieren muss, um die relative Position auf dem Canvas zu der Maus zu bekommen. Dazu wird die Länge und Breite des Canvas-Elements genommen und beide Werte dann durch die Originalgröße des hochgeladenen Bildes geteilt, anschließend wird der Kehrwert der daraus errechneten Werte ermittelt. Diese(r) Kehrwert(e) ist der Faktor, der noch mit der bestimmten Mausposition multipliziert werden muss. Dadurch konnten wir für alle Bilderauflösungen die relative Zeichnungsposition dynamisch ermitteln lassen und den gewünschten Effekt erzielen (nämlich dass der gezeichnete Strich immer auf der richtigen Mausposition erscheint). Der Code für das Zeichnen ist nicht direkt von uns (die Quelle dafür: ,,https://leimao.github.io/blog/HTML-Canvas-Mouse-Touch-Drawing/"). Allerdings wurde dieser stark an unser Ziel angepasst und es wurde sogar die Wahl für die Strichstärke verbessert.


Es gibt noch einen unbehobenen Bug, der damit zu tun hat, dass ein spät beigetretener Client die Undo Funktion nicht richtig benutzen kann. Das passiert nicht, wenn mehrere Clients erst der Sitzung beitreten und dann alle dasselbe Bild erhalten, sondern erst wenn ein Client beitritt, nachdem bereits ein Bild hochgeladen wurde. Dann erscheint das aktuelle Bild (auch mit den Annotationen) zwar auch für den neu beigetretenen Client, jedoch kann dieser neue Client die Undo Funktion nicht richtig benutzen, weil sein Wiederherstellungsarray nicht auf demselben Stand ist, wie das der anderen Clients. Angesichts der verbleibenden Zeit des Projekts können wir den Bug erst mal nicht beheben. Diesen Bug kann man aber eigentlich einfach beheben, indem man das Wiederherstellungsarray noch zusätzlich auf dem Server in der Sitzung speichert, und nur in dem Fall sendet, wenn ein neuer Client beitritt. Ansonsten speichern alle Clients ihr eigenes Wiederherstellungsarray und halten dieses auch synchron, damit wie schon gesagt nicht unnötigerweise ständig Bildinformationen vom Server extra heruntergeladen werden müssen.

Es musste eine Lösung dafür gefunden werden um ein Bild vernünftig anzeigen zu lassen, ohne dass es dabei entweder zu klein ist oder die Gesamtbreite des Bildschirmes einnimmt oder je nach Bild sogar darüber hinaus geht. Anfangs war es so, dass das Bild einfach in der Originalgröße auf das Front end eingefügt wird und dabei zu groß ist als dass es schön aussieht. Man musste also eine gute Größe finden, in der sich Bilder dynamisch anpassen und nie über eine fest gegebene Breite hinausgehen, aber dabei trotzdem gleichzeitig groß genug bleiben um Details darauf zu erkennen und daran arbeiten zu können. Ein Bild wird auf ein HTML-Canvas gezeichnet. Dieses Canvas muss also genauer betrachtet werden, wie es ein Bild nicht so anzeigt, als ob es einfach auf das Front end roh draufgeworden wurde. Mit einer CSS-Eigenschaft wurde das Canvas auf 60% der Bildschirmbreite erzwungen, sodass unabhängig vom Bild immer dieselbe Breite verwendet wird. Dies gilt aber nicht für die Höhe. Denn wenn man beispielsweise ein Bild im Hochkant-Format hat, wird ein solches Bild dann auch auf 60% der Bildschirmbreite erzwungen aber kann in der Höhe beliebig groß werden. Die Bilder sehen nicht gestreckt oder schlecht skaliert aus, haben keinen Overflow und werden alle auf eine Art ,,Universalgröße" in der Breite gebracht. Das Ergebnis ist (aus unserer Sicht) eigentlich gut genug, um darauf theoretisch eine kollaborative Arbeit auszuführen, und alle Teilnehmer in der Sitzung sehen das Bild gleichermaßen gut.

# Theoretische Zukunft des Projektes

Wenn man das Projekt noch weiter entwickeln würde, könnte man noch mehr Funktionen zum Annotieren von Bildern hinzufügen, und sogar darüber hinaus sich nicht nur auf Bilder beschränken, sondern auch weitere Formate unterstützen wie zum Beispiel Word Dokumente oder PDF´s. Aber Grundlegend würde man als nächstes mehr Funktionen hinzufügen, die das Canvas manipulieren können. Eventuell könnte man richtige "Textwörter" schreiben, die dann direkt auf dem Canvas als Bildinformation formatiert sind, so wie das Bild im Moment auf dem Canvas gezeichnet wird. Dann könnte man weiter überlegen, ob man dem Bild weitere Darstellungsmöglichkeiten geben könnte, (zum Beispiel Seitwärts drehen oder rein- und rauszoomen). Dazu wäre es auch gut, wenn man noch die Undo-Funktion verbessern könnte, und einen anderen Algorithmus dafür finden könnte damit jeder Nutzer nur seine Schritte entfernen könnte. Der Beitritt in eine Sitzung könnte dann auch relativ schnell durch ein QR-Code verbessern. Es wäre für Mobile Endgeräte von Vorteil über einen QR-Code schnell und einfach beizutreten, da diese meistens sowieso über eine Kamera verfügen und dadurch der Beitritt noch entspannter gestaltet werden könnte.

Aber wenn man das Projekt nochmal etwas reaktionsfähiger machen will, sollte man später sich die Zeit nehmen und das gesamte Projekt neu an eine andere Websocket-Libary anpassen, um doch die Peer to Peer Kommunikation umzusetzen. Dadurch könnte das Canvas sozusagen ,,gestreamt" werden, sodass die Nutzer die Zeichnungsvorgänge ebenfalls live sehen, und die Kommunikation somit noch schneller ablaufen könnte. Zur Zeit ist es nicht sofort möglich eine Session zu verlassen, aber es sollte am besten auch implementiert werden, wenn eine andere Websocket libary die Funktionen bieten würde um abzufragen welcher Nutzer konkret die Sitzung verlässt. Dadurch wäre es möglich eine Sitzung richtig beenden zu können, damit diese sich endgültig auflöst und alle darin enthaltenen Daten ebenfalls verschwinden. Die von uns verwendete libary bietet leider genau diese Abfrage nicht an, wer genau die Verbindung zum Websocket trennt, sondern nur dass die Verbindung zu einem Client überhaupt getrennt wurde (nicht von wem konkret).

Es gibt noch einen Bug, der das Zeichnen wieder ungenau macht, sobald die Größe des Browserfensters von seiner ursprünglich eingestellten Größe (zum Zeitpunkt an dem das Canvas geladen wird) verändert wird. Die Position wird wieder falsch übermittelt, sodass der Strich an der falschen Stelle erscheint. Dies wäre aber ebenfalls leicht zu beheben, da man lediglich dem Dokument ein ,,Window: resize event" hinzufügen müsste, der bei einer Browserfensterveränderung nur die Berechnung des Korrekturfaktors neu ausführen müsste.

Auf mobilen Endgeräten mit Touchscreen funktioniert das Annotieren leider nicht korrekt, was aber nur daran liegt, dass der Code nur die Position einer Maus korrigiert, aber nicht die eines Touchscreens. Wir vermuten, dass auch das sich eigentlich einfach beseitigen lässt, indem man den berechneten Korrekturfaktor auch mit der übermittelten Position des Event Targets der Touch-Eingaben multipliziert.

# Evaluation

Die Projektidee und die Ziele haben sich im Laufe der Zeit etwas geändert. Anfangs war es das Ziel eine Art Whiteboard mit einem Open und einem Private Space zu entwickeln, wobei noch Live-Sitzungen stattfinden sollen, worin sich Nutzer schnell und ohne Anmeldung treffen können und anschließend mehrere Bilder / Texte / Skizzen etc. gleichzeitig hochladen und bearbeiten können, und dann wiederum im Private Space dann für sich arbeiten können, ohne dass andere den Fortschritt sehen.

Die Idee wurde noch ein mal stark überarbeitet, da dies offensichtlich im Rahmen dieses Moduls zu viel und zu komplex gewesen wäre. Nach Absprache mit Professoren ergab sich eine viel kleinere Idee, in der es eher nur noch darum geht auf schnellem Wege (auf Ad-hoc Basis) ohne Anmeldung sich in einer Gruppe in Präsenz mittels mehrerer Endgeräte in einer Live Sitzung zu treffen, um darin wenigstens eine Form von Information miteinander auszutauschen, was aber bereits auch so eine Hilfe für Gruppenarbeiten sein soll. Dabei entschieden wir uns dafür Bilder untereinander austauschen zu können, wobei jeder dasselbe Bild sieht und wieder ein eigenes hochladen kann um das nächste Bild an alle gleichzeitig zu zeigen. Bei diesem Projekt lag der Fokus vor allem darauf, dass die gesamte Kommunikation im Multi-Screen-Paradigma: ,,Synchronität" über Live Sitzungen passiert. Allgemein sollte nun die Gruppenarbeit nicht hauptsächlich durch unser System erfolgen. Nun soll unser System viel eher die Kommunikation in einer Gruppenarbeit durch die Live Sitzung unterstützen.
Unsere Ziele sind:

1. Kollaboratives Arbeiten für Menschen ermöglichen.
2. Erleichterter Austausch von Information.
3. Privatsphäre für Menschen innerhalb einer kollaborativen Arbeit schaffen.

Wir haben diese Ziele eigentlich im großen und Ganzen mit unserem System erreicht, da wir es Menschen ermöglicht haben eine Kollaborative Arbeit durch die Live-Sitzungen besser auszuführen. Man kann im System eigene Sitzungen erstellen und ihnen beitreten. Was leider nicht sehr gut funktioniert hat, ist das manuelle Auflösen der Sitzungen. Dies wäre grundlegend nicht so schwer zu implementieren, aber es ist der benutzten websocket libary verschuldet, dass wir nicht einfach dem Server melden können, wenn jemand die Sitzung verlässt sobald die Verbindung zum Client beendet ist.

Das Austauschen von Informationen ist uns in einer Form ebenfalls gelungen. Wir haben sogar ein ,,nice to have - Feature" umgesetzt mit dem Annotieren der Bildinformationen. Dabei gab es aber auch viele Probleme, die zum einem die Darstellung der Bilder betraf und zum anderen das Annotieren. Dies wurde oben bereits genannt, aber um es nochmal kurz zu erwähnen, es ging es um die Darstellung des hochgeladenen Bildes auf dem Frontend, sodass es für möglichst alle Geräte gleich gut zu erkennen ist. Und auch ging es um das Problem mit der Zeichnungsposition, da diese Fehlerhaft war. Anschließend konnten wir zum Ende des Projekts, als wir uns vor allem nur noch auf das Front-end fokussiert haben diese Probleme doch zum Glück beheben. Diese Informationen (Bilder und Annotationen) müssen auch noch gleichzeitig für alle aktualisiert werden, damit alle dieselbe Information ,,live" sehen können. Allein das war bereits eine Herausforderung für uns, weil wir mit unserer Erfahrung, die wir hauptsächlich aus dem Studium haben noch viele Konzepte lernen mussten, bevor wir unsere Ziele auch wirklich erreichen konnten und unsere Ideen auch wirklich mit den von uns gewählten Technologien funktionieren. Letztendlich gelang uns aber auch die ,,erleichterte Kommunikation" durch direkten Austausch der Bilder und Annotationen, es war wie gesagt schon schwer genug es unter allen Nutzern live umzusetzen. Aber an sich die Funktionalität für das Zeichnen, bzw. Annotieren als zusätzliche Möglichkeit für den Austausch von Informationen war auch absolut nicht einfach. Wie schon gesagt, haben wir den Code um auf einem HTML-Canvas zu zeichnen von einer anderen Quelle entnommen. Jedoch haben wir diesen Code nochmal an unser Vorhaben anpassen müssen, damit nicht einfach auf einer weißen Fläche gezeichnet wird, sondern auf unserem hochgeladenen Bild, dann musste die Canvas-Größe sich dynamisch zum Bild verändern können und noch dazu musste die Zeichnungsposition dynamisch umgerechnet werden, damit das Zeichnen/Annotieren auf allen Bilderformaten gleich gut funktionieren kann.
Um es nochmal zusammenzufassen, es ist uns auch mit viel Mühe gelungen den Austausch von Informationen auf die von uns gewählte Weise umzusetzen.

Auch ist es uns gelungen die Privatsphäre umzusetzen, da wir zum einen natürlich nicht die gesammelten Bilder persistent speichern, aber zum anderen, weil es keine Möglichkeit gibt für Fremde an die Bilder ranzukommen, weil es dafür extra die Sitzungs-ID gibt, die vom Ersteller der Sitzung an andere Gruppenmitglieder übergeben werden kann, damit nur diese den Zugriff auf die Sitzung haben können. Ebenso können fremde natürlich nicht die Bilder empfangen, die nicht in der Sitzung beigetreten sind. Aber als einen weiteren Verbesserungsvorschlag für noch mehr erhöhte Sicherheit, könnte man noch ein Sitzungspasswort hinzufügen, sodass die reine Sitzungs-ID nicht reicht um beitreten zu können. Jedoch kann man als Nutzer auch im aktuellen Stand des Projekts davon ausgehen, dass kein dritter die Bilder aus der Sitzung empfangen und speichern kann.

Zwischendrin gab es Probleme damit bestimmte Ideen umzusetzen und wir haben manchmal einige Fehler bei der Entwicklung begangen, von denen wir aber den Großteil verbessern konnten um dennoch unsere Ziele erreichen zu können. Aber wir haben durch dieses Projekt dennoch viel Erfahrung sammeln können, die uns bei einem anderen Projekt wiederum behilflich sein kann. Zum Beispiel würden wir in Zukunft besser mehr aktuelle Beispiele angucken, welche libaries (für egal welchen Zweck, nicht nur wie bei den Websockets) existieren, bevor wir uns für etwas entscheiden was wir bereits kennen. Denn so haben wir erst später feststellen können, dass einige unserer Ideen und Funktionen nicht so umsetzbar sind, wie wir es geplant hatten.

Insgesamt denken wir aber, dass das Projekt in dem Sinne funktioniert hat, und wir alle unsere Ziele umsetzen konnten. Und mit etwas weiterer Entwicklung, in der wir weitere Funktionen hinzufügen würden das Projekt noch besser für den Alltag zu gebrauchen werden könnte.  
