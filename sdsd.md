# Maandag 05/02/2024

## Analyseren:

Voor deze sprint moet ik mijn visitekaartje redesignen met Node en data uit de [whois.fdnd.nl](https://whois.fdnd.nl/) API.

Wij begonnen met de oude visitekaartje met Node te maken en daarna gaan we een nieuwe designen en ontwerpen.

Ik heb mijn Id in de member opgezocht [Directus](https://fdnd.directus.app/items/person/) en daarna in het admin formulier ingevuld [whois.api](https://whois.fdnd.nl/admin)

Daarna hebben we de node.js gedownloaden en daarna terminal openen door de toetscombinatie ^` (control + `) te gebruiken. Daarna npm install en dan enter.

### Aantekening presentatie:
### Het data driven web:

Hygraph: CMS
Interface open database

Clinet-side: Html, Css en Javascript.

Server-side: PHP, Paython,Java, C# en meer.

![MicrosoftTeams-image (31)3](https://github.com/Abeeryu/connect-your-tribe-profile-card/assets/144008500/186643f9-a72e-4c33-848d-1af00f77c8bc)

## Bouwen:

Ik heb hier mijn oude visitekaartje gezet en gemaakt met Node.

![Screenshot 2024-02-07 094055 1](https://github.com/Abeeryu/connect-your-tribe-profile-card/assets/144008500/ca309d0c-a5ee-40fc-9744-07c61e60b61b)

Hier heb ik mijn id nummer gezet om het te laten werken.

![Screenshot 2024-02-07 0941102](https://github.com/Abeeryu/connect-your-tribe-profile-card/assets/144008500/5d91f553-e0de-4621-b885-ed9028a59019)

# Woensdag 07/02/2024

## Analyseren:

### Aantekening presentatie:
### JS Struct: Values, types en operators

![MicrosoftTeams-image (32)1](https://github.com/Abeeryu/connect-your-tribe-profile-card/assets/144008500/9b87bb46-f4fc-4f9a-bc49-bb5a5451d429)

![MicrosoftTeams-image (33)2](https://github.com/Abeeryu/connect-your-tribe-profile-card/assets/144008500/aeb69260-1fc2-4da2-9360-94d0aaa28244)

## Ontwerpen:

### Schets:

Op woensdag begon ik met ideen te verzamelen over het maken van een nieuwe visitekaartje. Ik wilde iets simple en leuk om te doen, daarom heb heb ik voor hover gekozen.
Mijn idee is om een ronde container met een foto van mij erin. Als je op de foto hoevert, dan verandert de ronde container naar een rechthoek met mijn foto en info. Ook ga ik icons gebruiken om naar mijn githup en linkedin te gaan kijken [Font awesom](https://cdnjs.com/libraries/font-awesome).

![MicrosoftTeams-image (30)1](https://github.com/Abeeryu/connect-your-tribe-profile-card/assets/144008500/1d0214a6-b699-4f70-b6d3-dd6385c23eed)

### Font:

Ik ga een font gebruiken en het is Montserrat. Ik heb hem via [googlefonts](https://fonts.google.com/selection/embed) downloaden.

### Kleur:

Ik ben nog niet zeker over de kleur. Ik twijfel nog tussen groen of blue.

# Donderdag 08/02/2024

## Bouwen:

![Screenshot 2024-02-09 012502](https://github.com/Abeeryu/connect-your-tribe-profile-card/assets/144008500/382eb756-eeb9-4b96-bff5-352dad8de3b0)

## Integreren:

Ik heb mijn visitekaartje live gezet in Cyclic.

https://curious-duck-costume.cyclic.app/

## Testen:

### Html validator:

![Screenshot 2024-02-09 1045571](https://github.com/Abeeryu/connect-your-tribe-profile-card/assets/144008500/61779233-61c0-4a79-9cda-5fe7a8a5e818)

Ik heb wat erroes gekregen:

![Screenshot 2024-02-09 104849](https://github.com/Abeeryu/connect-your-tribe-profile-card/assets/144008500/db4cd35e-2c76-4ac7-8962-3fa5b71e30b0)

### Lighthouse test:

![Screenshot 2024-02-09 104122](https://github.com/Abeeryu/connect-your-tribe-profile-card/assets/144008500/d8961329-7d82-4a85-a42b-1dd7a54fa4d2)

Ik heb tuurlijk wat Errors gekregen en ik heb ze als isuues gezet.

![Screenshot 2024-02-09 104134](https://github.com/Abeeryu/connect-your-tribe-profile-card/assets/144008500/7787e3f4-2132-4c4a-9af2-56fdbc511875)

# Vrijdag 09/02/2024

## Code review 3 studenten:

### 1. Christophr:

Ik heb code review gedaan voor 3 studenten en ik heb wat isuues daarvoor ingeschoten. Hier moeten we de html en css en js checken:

### Html W3C Validator Test:

Ik heb wat isuues geschreven na het checken van W3C validator.

1. Attribute href not allowed on element button at this point.

https://github.com/christoph3r3w/connect-your-tribe-profile-card/issues/1

2. Bad value images / space is not allowed.

https://github.com/christoph3r3w/connect-your-tribe-profile-card/issues/2

3. Dublicate ID (explore).

https://github.com/christoph3r3w/connect-your-tribe-profile-card/issues/4

4. Section lacks heading.

https://github.com/christoph3r3w/connect-your-tribe-profile-card/issues/5

### Css:

Ik heb bij de Css van Christophr iets nieuws geleerd. Hij gebruikt inset als element. Ik heb een link in mdn gelezen. [Inset mdn](https://developer.mozilla.org/en-US/docs/Web/CSS/inset).

Ook has is een nieuwe element voor mij. Ik heb een link in mdn gelezen.[Has mdn](https://developer.mozilla.org/en-US/docs/Web/CSS/:has).

### Js:

Het is wel een duidelijke js code die ik zelf wil later gebruiken (if / else if).



## Reflectie op lerend vermogen:

2.5.3 Kent eigen capaciteiten en beperkingen, vergelijkt dit met het vermogen van anderen en maakt dit bespreekbaar.

### Het advice dat ik heb gekregen voor het S1 assesment:

### Tops

- Je zit lekker in de opleiding, grote stappen gemaakt al!
- Heel goed hoe je meer feedback op je code bent gaan vragen, en hoe je omgaat met issues.
- Je weet heel goed waar je verbeterpunt qua Mobile First zit.

### Tips

- Ga Mobile First werken.
- Blijf veel feedback op de kwaliteit van je werk vragen, want dan word je beter.
- Blijf langskomen bij de JS en CSS challenges (en ga ook vragen stellen aan Sanne!)
- Ga wel vanuit je schetsen werken naar je code, en probeer te variëren in schetsen.
- Ga zo door!

### Mijn plan:

Mijn plan is om mobile first te gaan werken. Ik ga voor elke project properen om dat te doen. Het leukt niet met het visitekaartje dat ik heb ontworpen, maar ik ge zeker voor de squad pagina mobile first beginnen. Dat geldt ook voor de aankomende projecten. Voor feedback, ik ga meer de docenten vragen voor feedback in plaat van mijn vrienden. Ook ge ik meer proberen om naar de challenges om te komen, maar ze begonnen nog niet dit semester. Voor schetsen, ik begon vanuit mijn schetsen aan mijn code werken, dat vond ik wat duidelijker. Ik heb dat gedaan voor mijn visitekaartje en ik zeker voor de rest van mijn werk dat doen.

## 2.4.3 2.4.3 Connect your tribe - Profile Card Feedback:

- Goed hoe je je voortgang bijhoudt in je wiki, stuk duidelijker dan voorheen!

Qua code:

- Je gebruikt deels de dynamische data uit de API; kijk voor het custom veld eens bij hoe Jason of Anna-Kyra het gedaan hebben.
- Je HTML is opgeknipt in partials; hierdoor kun je het beter structureren.
- Je hebt de public map onder de knie.
- Zet <button> elementen niet in <a> elementen; interactieve elementen mag je in HTML niet nesten.
- Probeer voor iconen geen Font Awesome te gebruiken: https://cloudfour.com/thinks/seriously-dont-use-icon-fonts/
- Bedenk eens naar hoe je jouw kaartje met een toetsenbord kunt bedienen.

### Wat kan ik volgende keer beter doen:

Ik ga volgende keer voor ik ga beginnen met mijn werk naar de werk van Anne-Kyra en Jason kijken om te zien hoe ze het custom veld hebben gedaan. Dat heb ik nodig, omdat ik nog moeite heb met Node en Jason. Ook ga ik geen Font Awesom gebruiken, maar allen SVG voor iconen. Ik ga deze link bekijken [SVG-tutorial](https://svg-tutorial.com/). Voor buttons, ik heb dit keer nieuwe manier gebruikt, maar het was niet handig. Ik ga het niet meer gebruiken. En toen ik de lighthouse test heb gedaan wist ik dat ze verkeerd heb geschreven en ook heb ik wat isuues van de tweede  jaar daarover gekregen met uitleg en ik ga ze wel oplossen. Dat ook heeft te maken met de screenreader test. Hij kon niet alles goed lezen. Ik ga volgende keer meer opleten daarop.

## Code review ( interessante dingen en wat heb ik meegenomen naar volgende keer):




