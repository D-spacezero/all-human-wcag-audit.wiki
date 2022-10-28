# 1. Lighthouse Audit

<img width="100%" alt="" src="https://user-images.githubusercontent.com/112856412/198566043-d88a176d-f69c-4ecf-8bb6-7215b7101f29.png">

Voor het testen van de site toegankelijkheid  starten we met de klassieke Lighthouse test ingebouwd in Chrome zelf. Voor dat we starten zorgen we ervoor dat tijdens de test alleen “Accessibility” geselecteerd is. Dit om enkel relevante resultaten weer te geven voor dit onderzoek.

De huidige website van Vervoerregio Amsterdam scoort een 95/100 op het gebied van Accessibility! Zeker niet verkeerd. Maar nog niet perfect. Er zijn een paar onderdelen die aandacht vereisen. Deze zullen we nu 1 voor 1 behandelen.


***


## Aria

<img width="100%" alt="" src="https://user-images.githubusercontent.com/112856412/198566651-3ae4eb63-6abb-4283-9ab2-d56eddff42d5.png">

Er zijn verschillende elementen op de website die toewijzende naam gekregen hebben binnen de code. Dus voor een screenreader is niet duidelijk wat dit is en zal deze benoemen als element naam in plaats van wat het doet.

Hierboven kan je zien dat dit 3 maal voorkomt allen in het selectie menu van de website. Super onhandig want als je niet kan zien weet je niet welke opties je kan selecteren. 

“Input field” is niet iets waar je veel aan hebt. Geef je deze input fields een alt met daar benaming als “Gebied” “Thema” of “Type”. Weet de gebruiker wat de keuzes zijn.

Dit kan simpelweg door binnen de html een [alt=“gebied”] toe te voegen  per k-dropdown.


***


## Names and labels

<img width="100%" alt="" src="https://user-images.githubusercontent.com/112856412/198566807-111683ae-7531-4fd8-9a39-9df51fdd30ee.png">

Geef attributen op je pagina altijd een [Alt] tag om gebruiksvriendelijk te blijven voor mensen die screen reader gebruiken.

In voorbeeld hierboven is dat bijvoorbeeld niet gedaan. Er is zelfs een doorverwijzing die naar niks lijd.

[a id="SocialShare" href="#"]

Inplaats van dat deze link verwijst naar een pagina loopt deze dood. Een ook word niet in [Alt] gezegd waar het naartoe zou gaan mocht het wel werken.

Los dit op door naar verwijzen en alt toe te voegen. Bijvoorbeeld zo:

[a id="SocialShare" href="#socialshare” alt=“Social Share”]


***


## Navigation

<img width="100%" alt="" src="https://user-images.githubusercontent.com/112856412/198566939-dce7b7a5-95da-423e-a4e0-86b578bc8b60.png">

Op een website staat (over het algemeen) veel tekst. Van Headings tot links. Deze tekst word binnen html een bepaalde rang orde toegediend. In de zin als “Hoe belangrijk is deze tekst op de pagina”. 

Dit doe je door in de html tekst binnen een tag van H1, H2  . . . H6 etc te zetten.

Zorg ervoor dat je geen sprongen maakt in je <H1,2,3,4,5,6> tags. Ga nooit meer dan 1 stap in een keer naar beneden om structuur is je pagina te houden voor mensen met screen readers. Dus zet boven in je pagina geen headers als H5 maar begin met H1 en werk vanaf daar af naar beneden.


***


# 2. Handmatige tests

### "How To Do an Accessibility Review - Start with the keyboard"

Als gebruiker zijn er verschillende manieren om door een website te navigeren. Dit kan door middel van je muis, toetsen bord en ook via audio. 

Door op de [Tab] knop te drukken op je toetsenbord zal er een zogeheten “Focus ring” verschijnen. Dit is eigenlijk niets meer dan een outline om het element dat op de pagina geselecteerd word. Zo weet je waar je op gaat klikken.

Belangrijk is dat 1. Je door middel van het drukken op [Tab] en [Enter] je door de website heen kan, en 2. Natuurlijk ook dat deze “Focus ring” duidelijk zichtbaar is. Zonder die outline is onmogelijk voor de gebruiker te bepalen de “focus” op dat moment op de pagina ligt.

Dat er op elementen op de site “Focus” kan worden gelegd is echter nog niet alles. Dit is allemaal wel leuk en aardig alleen bekentent dit nog niet dat deze elementen bruikbaar zijn. Op de website van Vervoerregio Amsterdam ondervond ik echter  dat alle elementen te gebruiken waren. Drop down menu’s, links en knoppen waren alle bruikbaar voor de gebruiker door middel van [Tab] [Enter] [Pijl toetsen] en [Spacebar]. Geen klachten.


***


### "How To Do an Accessibility Review - Try it with a screen reader"

Voor screen readers is het erg belangrijk dat bij elementen op de website goed vermeld is wat het is en wat het doet. Dit geld voor Menu’s, Knoppen, Formulieren, Links maar ook afbeeldingen. 

Afbeeldingen worden maar al te vaak vergeten op websites. Er dan word de hele url van de afbeeldingen voorgelezen. En mocht dit img-29382910291.jpg zijn kan je begrijpen dat dit na 10 afbeeldingen op de site al gauw vervelend word. Op de website van Vervoerregio Amsterdam gaat dit nog best goed. Absoluut het grootste deel van de afbeelding heeft een toepasselijk en specifieke naam te zien bij de eerste afbeelding hieronder. Alleen op afbeelding 2 is een slechter voorbeeld te zien. Deze afbeelding van een kaart heet gewoon “Vervoerregio Amsterdam” dit is veel te algemeen en deze alt word wel op meer plekken in de site gebruikt. Iets in de lijnen van “Regio kaart Vervoerregio Amsterdam” was al een stuk beter geweest.

<img width="25%" alt="Screenshot 2022-10-28 at 10 55 45" src="https://user-images.githubusercontent.com/112856412/198568051-7729121d-79f0-4069-941d-61f21722b5a3.png">

<img width="25%" alt="Screenshot 2022-10-28 at 10 55 30" src="https://user-images.githubusercontent.com/112856412/198568069-21a331b1-cc70-468b-b50e-055fa5bd6f78.png">


<img width="45%" alt="Screenshot 2022-10-28 at 10 57 11" src="https://user-images.githubusercontent.com/112856412/198568466-bc391f88-21ae-48fd-b864-b56d3fbba6d7.png">



Een ander klein punt van aandacht is dat in de “Hoofd navigatie” van de site dit niet gemeld staat. De navigatie heeft geen naam dus zal gewoon vermeld worden als “list” net als andere lijsten op de website.

Verder gaat het aardig goed op de website. Knoppen, formulieren etc werken zoals eerder vermeld naar behoren. En daarom scoorde de website eerder al een 95/10 op accessibility.


<img width="100%" alt="Screenshot 2022-10-28 at 10 56 49" src="https://user-images.githubusercontent.com/112856412/198568337-44f76d5f-6b22-400d-b18e-39a112634a50.png">


***


### "How To Do an Accessibility Review - Interactive elements”


De interactieve elementen zijn goed te gebruiken. Ze voldoen 1. Aan een hover effect waardoor wanneer over het element heen gegaan word met de muis deze van kleur of uiterlijk veranderd en 2. De muis veranderd van de standaard cursor naar een pointer (Handje). Door de combinatie van deze 2 is voor de gebruiker ten alle tijden duidelijk dat het hier om een klik baar element gaat.


***


### "How To Do an Accessibility Review - Headings and landmarks”

Headings zijn van nature essentieel op de website. Ze beschikken over de meest belangrijke informatie en informeren de bezoek over de onderwerpen die op de website besproken/ getoond worden. Het is erg belangrijk van uit een toegankelijkheid aspect dat deze headings op een goeie manier gebruikt worden. Gebruik een heading level als H1 maar 1 keer en daal stap afwaarts naar h2, h3, h4 etc. 

Sla hierin gaan heading levels over. En zorg ervoor dat deze georganiseerd staan. Zet geen h5 boven aan de website en h2 onder. Dit is niet logisch. Als iemand de headings beluisterd dan klopt er niks van de volgorde waarin de pagina in werkelijkheid getoond word. Dit kan super verwarrend zijn. Tijdens deel 1. “Lighthouse Audit” bleek al dat er iets mis was met de heading order op de website en kaarten ik dit ook al aan.

Deel de website ook op in zogeheten “landmarks”. Dan heb ik het over blokken binnen die html ingedeeld met bijv. <Main><Section><Footer>. Zo kan de gebruiker snel navigeren door de website i.p.v. van elk kopje en link 1 voor 1 te hoeven doorklikken. Zorg er dus voor dat deze “landmarks” de juiste benaming hebben en de gebruiker meteen weet waar op de pagina ze zich bevinden.

