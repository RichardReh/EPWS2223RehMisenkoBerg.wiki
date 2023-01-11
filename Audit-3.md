
# 1. Durchgeführte Proof of Concept´s

Für unseren dritten Audit haben wir einen einfachen Server implementiert, der die Erstellung von Sessions, mit einer eindeutigen Session-ID ermöglicht und den beitritt von Clients zu den erstellten Sessions über Websockets ermöglicht.

## 1.1 Erstellen einer Sitzung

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

## 1.2 Beitreten einer bereits vorhandenen Sitzung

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



# 2. Iterierte Domänenmodelle

## 2.1 Deskriptives Domänenmodell
![Iteriertes deskriptives Domänenmodell](https://github.com/RichardReh/EPWS2122RehMisenkoBerg/blob/main/Schaubilder/audit2/Deskriptives%20Dom%C3%A4nenmodell-1.png)
_Abb.1: Deskriptives Domänenmodell

## 2.2  Präskriptives Domänenmodell
![Iteriertes präskriptives Domänenmodell](https://github.com/RichardReh/EPWS2122RehMisenkoBerg/blob/main/Schaubilder/audit2/Pr%C3%A4skriptives%20Dom%C3%A4nenmodell-1.png)
_Abb.1: Präskriptives Domänenmodell

# 3. Projektplan

Deliverables für den 4. Audit

* Darstellung der Implementierung der modellierten Konzepte anhand der Demonstration des funktionalen Prototypes
* Codeinspektion des funktionalen Prototypes anhand des Repositories
* Fazit und kritisch reflektiertes Prozessassessment des gesamten Projektes anhand der ursprünglichen Zielsetzung
* Poster, das die darunter liegenden Fachkonzepte und Prozesse präsentiert