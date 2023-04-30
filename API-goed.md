## API
Om een chatfunctie te implementeren in mijn webapplicatie, heb ik verschillende native web-API's onderzocht. Alle info komt van de eigen sites en extra onderzoek is gedaan op externe sites.

De WebSockets API maakt real-time communicatie mogelijk tussen de client (d.w.z. de webbrowser) en de server via een enkele TCP-verbinding. Dit maakt het een ideale keuze voor het implementeren van een chatfunctie die directe updates en reacties vereist.

TCP staat voor Transmission Control Protocol en is een protocol dat wordt gebruikt voor de communicatie tussen computers over een netwerk, zoals het internet. Een TCP-verbinding is een gevestigde connectie tussen twee computers, die wordt gebruikt om gegevens tussen hen uit te wisselen.

In het geval van de WebSockets API wordt er gebruik gemaakt van een enkele TCP-verbinding tussen de webbrowser van de gebruiker en de server waarop de applicatie draait. Deze verbinding wordt geopend wanneer de gebruiker de webapplicatie start en blijft open gedurende de sessie. Dit stelt de client (webbrowser) in staat om in real-time gegevens te verzenden en te ontvangen van de server zonder dat er steeds opnieuw verbinding hoeft te worden gemaakt.

Andere API's waar ik naar gekeken heb zijn:

WebRTC API: maakt peer-to-peer-communicatie mogelijk tussen webbrowsers, inclusief audio- en videostreaming. Deze API is echter meer geschikt voor videoconferencing en real-time mediadelen dan voor chat op basis van tekst.

Web Speech API: maakt spraakherkenning en -synthese mogelijk in de webbrowser, wat kan worden gebruikt om spraakgebaseerde chat te implementeren. Deze API is echter nog experimenteel en heeft beperkte ondersteuning in verschillende browsers.

Web Notifications API: maakt de weergave van desktopmeldingen aan de gebruiker mogelijk. Hoewel deze API kan worden gebruikt om de gebruiker op de hoogte te stellen van nieuwe chatberichten, biedt deze niet de real-time communicatiemogelijkheden van de WebSockets API.

Server-Sent Events (SSE) API
Die gebruikt eigenlijk een enkele verbinding om continue stromen van gegevens van de server naar de client te verzenden. SSE is voornamelijk geschikt voor het verzenden van één richting van gegevens van de server naar de client, terwijl WebSockets geschikt is voor tweerichtingsverkeer tussen de client en de server.


Ik koos voor de WebSockets API omdat het een betrouwbare en efficiënte manier biedt om real-time chatfunctionaliteit te implementeren in mijn webapplicatie. Om deze API te gebruiken, moet ik een WebSocket-verbinding tot stand brengen tussen de client en de server met behulp van het WebSocket-object in JavaScript. Zodra de verbinding tot stand is gebracht, kan ik berichten in realtime verzenden en ontvangen met behulp van de methoden send() en onmessage. Verder heb ik ook voor deze gekozen, omdat Ivo dit mij aangeraden heeft.

Een paar van de bovenstaande ga ik nog toepassen als het goed gaat en ik daar tijd voor heb. Denk aan een webRTC voor audio- en videostreamen en een web Notifications voor de meldingen.