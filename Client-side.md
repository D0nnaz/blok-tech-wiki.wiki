### What client-side JavaScript are you using? Explain your code.
1. Selectie van DOM-elementen:
    * inputField, sendButton, chatBox: Deze variabelen halen elementen op in de DOM met behulp van querySelector(). Ze vertegenwoordigen respectievelijk het invoerveld, de verzendknop en de chatbox.
    * fallbackMessage: Deze variabele vertegenwoordigt een fallback bericht.

2. Socket.IO-initialisatie:
    * socket = io(): Deze regel initialiseert een Socket.IO-client en legt een verbinding met de server.

3. Event Listeners:
    * Eventlistener voor het submit-evenement op het formulier: De code voorkomt het standaardgedrag van het verzenden van het formulier, zodat de formulierinzending handmatig kan worden afgehandeld. Ik heb dit gedaan, zodat de pagina niet gaat refreshen. 
    * Eventlistener voor het click-evenement op sendButton: Wanneer er op de verzendknop wordt geklikt, wordt de functie sendMessage() aangeroepen.
    * Eventlistener voor het keypress-evenement op inputField: Als de gebruiker op de Enter-toets drukt, wordt de functie sendMessage() aangeroepen.

4. Socket Event Listeners:
    * Eventlistener voor het connect-evenement: Wordt geactiveerd wanneer de client succesvol verbinding maakt met de server. Er wordt een bericht naar de console gelogd.
    * Eventlistener voor het message-evenement: Wordt geactiveerd wanneer er een nieuw chatbericht van de server wordt ontvangen. De functie displayMessage() wordt aangeroepen om het bericht weer te geven en er wordt naar de onderkant van de chatbox gescrold.
    * Eventlistener voor het chatHistory: Wordt geactiveerd wanneer de client chatgeschiedenis van de server ontvangt. Het doorloopt de chatgeschiedenis en roept displayMessage() aan om elk bericht weer te geven. Er wordt ook naar de onderkant van de chatbox gescrold.
    * Eventlistener voor het loggedInUser: Wordt geactiveerd wanneer de client de ingelogde gebruikersnaam van de server ontvangt. De ontvangen gebruikersnaam wordt toegewezen aan de variabele username.

5. Functie sendMessage(): Deze functie wordt aangeroepen wanneer de gebruiker een bericht verstuurt. Het haalt de inhoud van het bericht op uit het invoerveld, verzendt een message-event naar de server met de inhoud en maakt het invoerveld leeg.

6. Functie displayMessage(): Deze functie is verantwoordelijk voor het weergeven van een chatbericht in de chatbox. Het maakt een nieuw chatbubble (div) aan, stelt de juiste klassen in op basis van de afzender, voegt de username toe, stelt de inhoud van de chatbubbel in en voegt het toe aan de chatbox.

7. Overige hulpprogrammafuncties:
    * Functie getMessageClass(): Geeft de class terug op basis van de afzender van het bericht, waarmee de uitlijning van de chatbubbel wordt bepaald (rechts of links).
    * Functie addUsername(): Zorgt er voor dat de username in beeld komt van de sender en voegt een class toe om te zorgend at het rechts of links wordt uitgelijnd.
    * Functie getFormattedTimestamp(): Geeft een opgemaakte tijdstempel terug op basis van de gegeven tijdstempel.
    * Functie scrollToBottom(): Scrolt naar de onderkant van de chatbox, zodat het meest recente bericht zichtbaar is.

8. Audio
   * Functie die hello-audio afspeelt als er op het element met de id "click-me" wordt geklikt. 

### What features of ES6 are you using?
1. Wat betreft de ES6 features gebruik in mijn client side:
Variabele declareer ik met const en let.

1. Arrow functies: De code maakt gebruik van arrow functies (() => {}) voor de event listeners en enkele utility functions, zoals (sender) => {getMessageClass(sender);, () => { sendMessage(); }, en (message) => { displayMessage(message); }.

1. Template literals: Template literals worden gebruikt om dynamische teksten samen te stellen, zoals ${message.sender} - ${getFormattedTimestamp(message.timestamp)} en ${hours}:${minutes}.

1. Destructuring assignment: De code maakt geen gebruik van destructuring assignment. **function displayMessage({ sender, content, timestamp }, isSocketMessage = true) {**

1. Array methods: Er wordt gebruik gemaakt van array methods zoals forEach() voor het doorlopen van chatHistory, zoals chatHistory.forEach((message) => { displayMessage(message); }).

### What did you enhance with CSS?
* De algehele stijl van de pagina is verbeterd met behulp van CSS-eigenschappen zoals background-color, font-family, padding, margin, color en border-radius etc.

* De chatbubbels zijn gedesigned met achtergrondkleuren, border-radius, padding, margin en teksteigenschappen om onderscheid te maken tussen berichten van de afzender en ontvanger.

* De scrollbar-styling is verbeterd met behulp van de overflow-y eigenschap en vloeiend scrollend gedrag.

* Mediaquery's zijn gebruikt voor verschillende schermformaten om het responsive te maken.

Deze CSS-verbeteringen verbeteren de visuele presentatie en gebruikerservaring van de chatinterface.

### What is the fallback when JavaScript is not being used?
Wanneer JavaScript niet wordt gebruikt, komt er een afbeelding en tekst in beeld die aangeven dat JavaScript moet worden ingeschakeld. Ondanks het ontbreken van JavaScript-functionaliteit kunnen gebruikers nog steeds berichten versturen, die ook worden opgeslagen in de database. Deze berichten zijn alleen niet zichtbaar in de chat als JS uit staat. Zodra JavaScript weer is ingeschakeld, worden de opgeslagen berichten alsnog zichtbaar in de chat. Op deze manier wordt de functionaliteit behouden, maar krijgen gebruikers een herinnering om JavaScript in te schakelen voor de optimale ervaring.

### How is browser support? Does the feature work in all browsers?
Ik heb mijn chatfunctie in Google Chrome, Safari, Microsoft Edge, Mozilla Firefox en Chromium getest en daar werkte alles prima. 