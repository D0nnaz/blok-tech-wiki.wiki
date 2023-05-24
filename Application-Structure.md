### How does the client / server flow work in your application?
1. De client (webbrowser) stuurt een HTTP-verzoek naar de server, dit doet de client door de site openen (URL).
2. De server, ontvangt met behulp van Express het verzoek en verwerkt het op basis van de gedefinieerde routes.
3. Als de client de inlogroute ("/login") gaat, rendert de server de inlogpagina en stuurt deze naar de client.
4. Als de client het inlogformulier indient, handelt de server het POST-verzoek af, valideert de gebruikersnaam en het wachtwoord, en maakt een sessie aan voor de gebruiker als de inloggegevens correct zijn.
5. Als de inloggegevens correct zijn, stuurt de server een redirect naar de client naar de home-route ("/").
6. Als de client de "/" (home) gaat, controleert de server eerst of de gebruiker geauthenticeerd is door de aanwezigheid van een geldige sessie te controleren. Als de gebruiker niet is ingelogd, stuurt de server de client terug naar /inlog.
7. Als de gebruiker is ingelogd, rendert de server de homepagina en stuurt deze naar de client, waarbij de nodige gegevens zoals de gebruikersnaam en chatinformatie worden doorgegeven.
9. De client ontvangt de homepagina en rendert deze in de browser, waarbij de chatinterface en relevante informatie worden weergegeven.
10. De client maakt een WebSocket-verbinding met de server met behulp van Socket.IO. Deze verbinding maakt real-time communicatie mogelijk tussen de client en de server.
11. Wanneer de gebruiker een bericht verzendt in een chatroom verstuurt de inhoud van het bericht via de WebSocket-verbinding naar de server.
12. De server ontvangt het bericht van de client en verwerkt het. Het bericht wordt toegevoegd aan de MongoDB-database, werkt de chatgeschiedenis bij en verstuurt het bericht naar alle verbonden clients in dezelfde chatroom.
13. De clients die zijn verbonden met dezelfde chatroom ontvangen het bericht van de server via de WebSocket-verbinding en tonen het in real-time in de chatinterface.
14. De server houdt ook de chatgeschiedenis bij voor elke chatroom en stuurt deze naar nieuwe clients wanneer ze verbinding maken met een chatroom, zodat ze eerdere berichten kunnen zien.


### What data gets send form the client to the server?
**Inloggegevens:** Wanneer de gebruiker het inlogformulier indient, stuurt de client de gebruikersnaam en het wachtwoord naar de server voor authenticatie.

**Chatberichten:** Wanneer de gebruiker een bericht verzendt in een chatroom, stuurt de client de inhoud van het bericht naar de server. De berichtinhoud wordt uit het invoerveld gehaald waarin de gebruiker het bericht typt.

### What do you do with the data on the server? (clean / filter etc.)
Inloggegevens: De server ontvangt de gebruikersnaam en het wachtwoord van de client. Vervolgens worden de inloggegevens gecontroleerd of ze overeen komen met de gegevens uit de database. Dit omvat het controleren of de gebruikersnaam en het wachtwoord overeenkomen met een geldige gebruiker in de database. Bovendien wordt het wachtwoord gehasht en vergeleken met de opgeslagen gehashte versie in de database om de authenticiteit te verifiëren. 

**Chatbericht:** Het ontvangen chatbericht wordt 'gezuiverd' om ervoor te zorgen dat het geen schadelijke inhoud bevat. Dit wordt gedaan met behulp van technieken zoals het verwijderen van schadelijke scripts (XSS-filters). 

### How did you structure your routes (did you mvc)?
1. Importeer dependencies en configureer de server met Express.
2. Voeg middleware-functies toe met app.use() voor extra functionaliteiten, als authenticatie en gegevensverwerking.
3. Definieer route-handlers met HTTP-methoden zoals app.get() en app.post() om specifieke URL-routes te maken.
4. Gebruik middlewarefuncties voor extra controle vóór de route-handlers, bijvoorbeeld om in te loggen.
5. Gebruik een fallbackroute (app.use()) (404 error).