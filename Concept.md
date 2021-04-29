# Onderwerp: Photographs

## 📋 Concept
_What does your app do, what is the goal? (passing butter)_ 

### Huidig Concept
> Users kunnen uit 4x2 foto's uit een zelfgekozen categorie kiezen, en stemmen op de beste hiervan.

Op Unsplash zijn er binnen bepaalde keywords/categories, een bijgehouden top-x populaire foto's. Deze haal ik op en laat de users in mijn app onderling beslissen welke daarvan beter zijn.

Twee users krijgen 2 foto's te  zien en kiezen hieruit de mooiste foto, en doen hier 4 rondes van. De mooiste foto van de 2 wint en welke foto's na zo'n vote-session winnen, wordt door de server bijgehouden in bijv een array van objecten. Dit wordt opgeslagen in een database om een scoreboard samen te stellen. 

Interactie:
- User komt binnen, voert username in en selecteert een categorie van foto's 
- Client stuurt deze keuze naar de server 
- Server doet een request met deze query naar de api, ontvangt data en cleant dit
- Server kijkt of er al een open Room is en laat de client ofwel joinen of maakt een nieuwe aan
- Server stuurt naar de client of deze moet wachten op een andere user of dat het spel kan beginnen
- Server bundelt de twee gecleande data-arrays en zet dit om naar een form en stuurt dit naar een 'new_game'-socket in de room
- Client zet dit om naar een formulier en serveer dit aan de users
- User selecteert de 'beste' foto en deze data wordt door de client teruggestuurd naar de server en bijgehouden in een (tijdelijke) array met de score
- Server matcht de keuzes aan de foto's in de roomData
- Server zet de tijdelijke array om tot een eindscore en stuurt dit naar de clients in de room
- Server stuurt dit ook naar de database

Multi-user support; er zit al een default in socket.io zodra de user binnenkomt, dat diegene een personal ID toegewezen krijgt. Bij het binnentreden op de website komt iedereen in de 'general' room terecht; hier kunnen ze een scoreboard zien met de top-10-foto's, hun username invullen en een categorie invullen. Na het invullen van de categorie, doet de server met deze query een request naar de API. Hierna wordt de user aan een room toegevoegd met een andere user; de client krijgt de status hierover terug over een private verbinding. Zo worden de 1v1-groepen samengesteld, zodra de vote-sessie klaar is (of alle user disconnecten) worden de resultaten ontvangen en verwerkt op de server, de 'winning pictures'-data-array teruggestuurd naar de server en geupdatet in de database.


<details>
  <summary><strong>Vorige versie</strong> (click to expand)</summary>
Twee (of meer) users krijgen 4 foto's te  zien en kiezen hieruit de mooiste foto, en doen hier 4 rondes van. De mooiste foto wint en welke foto's na zo'n vote-session winnen, wordt door de server bijgehouden in bijv een array van objecten. Dit kan nog opgeslagen worden in een database om een scoreboard samen te stellen. 

Interactie:
- User komt binnen, voert username in en selecteert een categorie van foto's 
- Client stuurt deze keuze naar de server 
- Server doet een request met deze query naar de api, ontvangt data en cleant dit
- Server stuurt deze data terug naar de client
- User selecteert de 'beste' foto en deze data wordt door de client teruggestuurd naar de server en bijgehouden in een (tijdelijke) array met de score
- Volgende 4 foto's worden door de server naar de client gestuurd en dit wordt herhaald voor 4 sessies
- Na afloop van de 4 sessies reducet de server de tijdelijke array tot een eindscore en stuurt dit naar de clients in de room
- Dit blijft 1 minuut op het scherm staan, daarna wordt de room destroyed
- De eindscore wordt wellicht in de database nog gestored

Multi-user support; er zit al een default in zodra de user binnenkomt, dat diegene een personal ID toegewezen krijgt. Bij het binnentreden op we website komt iedereen in de 'general' room terecht; hier kunnen ze een scoreboard zien met de top-10-foto's, hun username invullen en een categorie invullen. Na het invullen van de categorie, doet de server met deze query een request naar de API. De client krijgt deze data terug over een priveverbinding. Hierna wordt de user aan een room toegevoegd met een andere user; zo worden de 1v1 (of meer) -groepen samengesteld, zodra de vote-sessie klaar is (of alle user disconnecten) wordt deze destroyed en de 'winning pictures'-data-array teruggestuurd naar de server.
</details>

#### DLC
![data life cycle sketch](https://github.com/deannabosschert/real-time-web-2021/blob/main/public/assets/img/documentation/data-life-cycles/DLC_final.jpg)


<details>
  <summary><strong>Vorige versie</strong> (click to expand)</summary>
![data life cycle sketch](https://github.com/deannabosschert/real-time-web-2021/blob/main/public/assets/img/documentation/data-life-cycles/Data%20Flow%20Diagram%20-%20concept%203_%20popular%20photos.jpg)
</details>

### Concept 2
Na het concept van Dropbox heb ik besloten voor een veel simpelere api/structure te gaan;
Ik wilde gaan voor gebruik van https://quizapi.io/ als Trivia-API, laat mensen in rooms potjes tegen elkaar spelen van like 5 vragen, en store de resultaten in een database voor het genereren van een leaderboard. Is een beter haalbare MVP, en er kan alsnog uitgebouwd worden met kekke CSS en categories etc.

Moest wel nog checken of/hoe de real-time functionaliteit voldoende aan de orde komt dan.

- Volgens de Dropbox Paper API kunnen maximaal 500 users connecten in dev, daarna moet je voor een Production-pack gaan


#### DLC
<img src="https://github.com/deannabosschert/real-time-web-2021/blob/main/public/assets/img/documentation/data-life-cycles/Data%20Flow%20Diagram%20-%20concept%202_%20trivia.jpg" alt="data life cycle sketch" style="display: inline-block;"  width="546.5" height="520.4">

### Concept 3
GitHub/Paper/anything-connectie voor maken van docs, zodat ik de docs kan schrijven in bijv Markdown via de Wiki en het weergeven wordt op mijn website in kek blogformaat

Ik heb heel lang GitBook, Dropbox Paper, GitHub Wiki of andere document editing-programma's gebruikt. Laatst ben ik Figma gaan gebruiken om m'n documenten eindelijk eens geheel in eigen stijl/opmaak op te kunnen leveren. Nu typt dat alleen niet bepaald lekker weg en is het daardoor niet de meest ideale situatie voor grotere docs. Ik vond het juist wel 'lekker doortypen' in iets als GitBook of Dropbox Paper, maar daar kon die eigen opmaak dus niet in gebruikt worden. Stom! 

Daarom lijkt het mij tof om een realtime connectie te maken tussen één van deze editors en een eigen output/website:

- Ik typ m'n teksten gewoon in bijv Dropbox Paper
- Ik kan de teksten inclusief custom vormgeving realtime terugvinden op m'n eigen blogpost-site
- Ook op m'n eigen site kan ik de teksten aanpassen, waarbij de teksten eveneens realtime geüpdatet worden in Dropbox Paper

#### DLC
<img src="https://github.com/deannabosschert/real-time-web-2021/blob/main/public/assets/img/documentation/data-life-cycles/Data%20Flow%20Diagram%20-%20concept%201_%20dropbox%20paper.jpg" alt="data life cycle sketch" style="display: inline-block;"  width="502.8" height="565.6">


