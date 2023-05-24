### What data types are you using based on your input fields?
De data types die ik gebruik zijn: <br>
* **username** en **password** in het inlogformulier: Dit zijn **strings**.
* **req.body.message **in het formulier voor chatberichten: Dit is ook een **string**.


### How did you structure your database (datamodel)?
**Database: chatlingo**

**Collectie "users":** Deze collectie wordt gebruikt om gebruikersinformatie (username & password) op te slaan. 

**Collectie "messages":** Deze collectie wordt gebruikt om chatberichten op te slaan. In de database staat het volgende:<br>
**chatName:** Slaat de naam van de chat op waartoe het bericht behoort.<br>
**sender:**Slaat de gebruikersnaam op van de afzender van het bericht.<br>
**content:** Slaat de inhoud van het bericht op.<br>
**read:** Geeft aan of het bericht is gelezen door de ontvanger.<br>


### What does the document structure look like in MongoDB?
**Users:**<br>
> {<br>
>   "_id": "646d2f513ae189c418eea87c",<br>
>   "username": "Deniz",<br>
>   "password": "b0$vwMQ2EBJdBZqeSDG80Gl1ufQxDsnnjJXVNBqrXSMlRzABVqjvIUx6"<br>
> }<br>

**Messages:** <br>
> {<br>
>   "_id": "646d18adcaef66003ce4edc4",<br>
>   "content": "Hoi",<br>
>   "chatName": "Mandarin",<br>
>   "sender": "Nina",<br>
>   "timestamp": 1684871341758,<br>
>   "read": true<br>
> }<br>

### Did you use multiple collections?
Ja, users en messages.
