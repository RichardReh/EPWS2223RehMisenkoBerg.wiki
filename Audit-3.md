# 1. Erster vertikaler Prototype

Erster vertikaler Rapid Prototype 
(auch Inspektion im Code möglich)


# 2. Durchgeführte PoCs

## 2.1 Erstellen einer Sitzung

```javascript
       if (result.method === "create"){ 
            const clientId = result.clientId
            const sessionId = guid()
            sessions[sessionId] = {
                "id": sessionId,
                "clients": []
            }

            console.log("Neue Session ",sessions[sessionId]);

            const payLoad = {
                "method": "create",
                "session": sessions[sessionId]
            }

            const connection = clients[clientId].connection
            connection.send(JSON.stringify(payLoad))

        }
```

## 2.2 Beitreten einer bereits vorhandenen Sitzung

```javascript
if (result.method === "join"){ 
            const clientId = result.clientId
            const sessionId = result.sessionId
            const nutzername = result.nutzername
            let session = null

        
            session = sessions[sessionId]

            if (!sessions[sessionId]) {
                const errorPayload = {
                  "method": "error",
                  "message": "Session does not exist"
                }
                clients[clientId].connection.send(JSON.stringify(errorPayload));
              } else {
                session.clients.push({
                    "clientId" : clientId,
                    "nutzername" : nutzername
                })
    
                console.log(session)
    
                const payLoad = {
                    "method" : "join",
                    "session" : session
                }
    
                session.clients.forEach(c => {
                    clients[c.clientId].connection.send(JSON.stringify(payLoad))
                });
              }
        }
```



# 3. Iterierte Modellierungen und Modellierungsbegründungen

Iterierte Modellierungen und Modellierungsbegründungen 
(siehe fachperspektivenspezifische Anforderungen)


# 4. Modellierung der Anwendungslogik

Modellierung der Anwendungslogik, 
z. B. durch begründete Auswahl von Algorithmen und (Pseudo)code


# 5. Projektplan

Deliverables für den 4. Audit

* Darstellung der Implementierung der modellierten Konzepte anhand der Demonstration des funktionalen Prototypes
* Codeinspektion des funktionalen Prototypes anhand des Repositories
* Fazit und kritisch reflektiertes Prozessassessment des gesamten Projektes anhand der ursprünglichen Zielsetzung
* Poster, das die darunter liegenden Fachkonzepte und Prozesse präsentiert