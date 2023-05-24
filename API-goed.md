## API
Om een chatfunctie te implementeren in mijn webapplicatie, heb ik verschillende native web-API's onderzocht. 

WebSocket-bibliotheek | GitHub-repository | Werkt met HTTP | Ondersteunt fallback | Bidirectionele communicatie | Ondersteunde transportschema's | Andere kenmerken
-- | -- | -- | -- | -- | -- | --
Socket.IO | socketio/socket.io | Ja | Ja | Ja | WebSocket, HTTP Long Polling | Ondersteuning voor namespaces, rooms, broadcasting
ws | websockets/ws | Nee | Nee | Ja | WebSocket | Eenvoudig en lichtgewicht, geen externe afhankelijkheden
uWebSockets.js | uNetworking/uWebSockets.js | Nee | Nee | Ja | WebSocket | Hoge prestaties, lage latentie, ondersteuning voor SSL/TLS
sockjs | sockjs/sockjs-node | Ja | Ja | Ja | WebSocket, HTTP Streaming | Ondersteuning voor heartbeats, fallback naar polling
Primus | primus/primus | Ja | Ja | Ja | Meerdere transportschema's | Aanpasbaar met verschillende plugins, uitgebreide fallback-opties

Andere API's waar ik naar gekeken heb zijn:

WebRTC API: maakt peer-to-peer-communicatie mogelijk tussen webbrowsers, inclusief audio- en videostreaming. Deze API is echter meer geschikt voor videoconferencing en real-time mediadelen dan voor chat op basis van tekst.

Web Speech API: maakt spraakherkenning en -synthese mogelijk in de webbrowser, wat kan worden gebruikt om spraakgebaseerde chat te implementeren. Deze API is echter nog experimenteel en heeft beperkte ondersteuning in verschillende browsers.

Web Notifications API: maakt de weergave van desktopmeldingen aan de gebruiker mogelijk. Hoewel deze API kan worden gebruikt om de gebruiker op de hoogte te stellen van nieuwe chatberichten, biedt deze niet de real-time communicatiemogelijkheden van de WebSockets API.

Server-Sent Events (SSE) API
Die gebruikt eigenlijk een enkele verbinding om continue stromen van gegevens van de server naar de client te verzenden. SSE is voornamelijk geschikt voor het verzenden van één richting van gegevens van de server naar de client, terwijl WebSockets geschikt is voor tweerichtingsverkeer tussen de client en de server.

Ik koos voor Socket.IO API omdat het een betrouwbare API is om real-time chatfunctionaliteit te implementeren. Het is een populaire API, dus er is veel over te vinden en het is mogelijk om vragen te stellen aan de community. Verder is de "rooms" functionaliteit erg handig, zo kan je clients in verschillende rooms/ kanalen organiseren en heb je dus een berichten sturen naar bepaalde clients. Ook zijn er namespaces, je kunt onderwerpen scheiden met namespaces en rooms daar voor aanmaken. Verder heb ik ook voor deze gekozen, omdat Ivo dit mij aangeraden heeft.

Een paar van de bovenstaande ga ik nog toepassen als het goed gaat en ik daar tijd voor heb. Denk aan een webRTC voor audio- en videostreamen en een web Notifications voor de meldingen.