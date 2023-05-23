### What templating engines did you research?
Bij het onderzoeken van templating engines heb ik drie populaire opties verkend: Handlebars.js, EJS (Embedded JavaScript) en Pug (voorheen Jade).



|       Taal       |              Voordelen               |             Nadelen            |
|------------------|--------------------------------------|--------------------------------|
| Pug              | - Compacte syntaxis die de leesbaarheid van de code verbetert. | - Het kan een steile leercurve hebben, vooral voor ontwikkelaars die niet bekend zijn met de indentatiegebaseerde syntaxis. |
|                  | - Geen afsluitende tags nodig, waardoor de code korter en minder foutgevoelig is. | - Pug is minder gangbaar in de industrie, dus je kunt minder voorbeelden en ondersteuning vinden in vergelijking met andere template-engines. |
|                  | - Mogelijkheid voor het hergebruiken van codeblokken via mixins, waardoor je efficiënter kunt werken. | |
|                  | - Geavanceerde conditionele logica met ingebouwde mogelijkheden voor loops, condities en filters. | |
| EJS              | - Eenvoudige overgang van HTML, omdat EJS HTML-syntax toestaat en inline JavaScript mogelijk maakt. | - Minder krachtige logica in vergelijking met andere template-engines. Het mist geavanceerde mogelijkheden zoals loops en conditionele statements. |
|                  | - Inclusie van JavaScript-code direct in de sjablonen, waardoor je dynamische functionaliteit kunt toevoegen. | - De syntaxis kan soms lang en rommelig worden, vooral wanneer je veel JavaScript-code in de sjablonen hebt. |
|                  | - EJS is populair en breed ondersteund in de community, dus er zijn veel bronnen beschikbaar om te leren en problemen op te lossen. | |
|                  | - Geen extra stappen voorafgaand aan de implementatie, omdat het rechtstreeks kan worden gebruikt zonder extra tooling. | |
| Handlebars       | - Leesbare en intuïtieve syntax die gemakkelijk te begrijpen en te onderhouden is. | - Beperkte logica-mogelijkheden in vergelijking met sommige andere template-engines. Het is minder geschikt voor complexe conditionele logica. |
|                  | - Gebruiksvriendelijk voor ontwikkelaars, omdat het een goede balans biedt tussen functionaliteit en eenvoud. | - Handlebars ondersteunt geen inline JavaScript, wat betekent dat je meer code moet schrijven om complexe functionaliteit te bereiken. |
|                  | - Grote community en ondersteuning met veel documentatie, voorbeelden en hulpbronnen beschikbaar. | - De syntax van Handlebars is iets minder compact dan bijvoorbeeld Pug. |
|                  | - Ondersteuning voor de meeste JavaScript-frameworks, waardoor het veelzijdig inzetbaar is. | |


### Why did you pick a specific templating engine?


Ik heb besloten om voor Handlebars te kiezen, omdat ik nog nieuw ben in templating engines. Handlebars biedt een eenvoudige en overzichtelijke syntax met gebruik van dubbele accolades ({{}}), wat ik persoonlijk veel prettiger vind dan de syntax met <%= %> die sommige andere template-engines gebruiken. Daarnaast heeft Janno, Handlebars aanbevolen. 

### What are useful features of the templating engine?
* Eenvoudige expressies: Je kunt variabelen en eenvoudige berekeningen weergeven met behulp van dubbele accolades {{}}.

* Geneste invoerobjecten: Je kunt objecten en hun eigenschappen doorgeven aan je sjabloon, zelfs als ze genest zijn.

* Evaluatiecontext: Je hebt toegang tot de huidige context waarin je sjabloon wordt geëvalueerd, zodat je waarden en eigenschappen kunt ophalen.

* Sjabloonopmerkingen: Je kunt opmerkingen toevoegen aan je sjablonen om notities en uitleg toe te voegen. Deze worden genegeerd bij het renderen.

* Aangepaste helpers: Je kunt aangepaste functies maken om complexe logica uit te voeren tijdens het renderen van je sjabloon.

* Blokhelpers: Je kunt conditionele logica toepassen met behulp van blokhelpers, zoals if-else en loops.

* HTML-escapen: Handlebars zorgt ervoor dat speciale HTML-tekens veilig worden weergegeven in het sjabloon.

* Partials: Je kunt herbruikbare sjabloondelen maken en in andere sjablonen opnemen om codeherhaling te verminderen.

* Ingebouwde helpers: Handlebars bevat handige ingebouwde helpers voor veelvoorkomende taken, zoals iteraties en het formatteren van gegevens.

* API-referentie: Handlebars heeft een uitgebreide/ gedetailleerde documentatie.

***


**Bronnen:**

***

**Pug (voorheen Jade):<br>**
Documentatie: https://pugjs.org/api/getting-started.html<br>
GitHub: https://github.com/pugjs/pug<br>
***
**EJS (Embedded JavaScript Templates):<br>**
Documentatie: https://ejs.co/<br>
GitHub: https://github.com/mde/ejs<br>
***
**Handlebars:<br>**
Documentatie: https://handlebarsjs.com/<br>
GitHub: https://github.com/handlebars-lang/handlebars.js<br>
