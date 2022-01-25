# Visie/Scope
## Visie
Een bezem / conversie vak applicatie waarin je kunt inloggen als:

* Student
* Onderwijscommissie
* Examencommissie
* Onderwijscoördinator
* Administrator 

Om zo vakken op te zoeken, te archiveren, keuren, een nieuw vak voor te stellen, een opmerking achter te laten, het importeren en exporteren van een Excel bestand, Het bekijken van de versiegeschiedenis van de geïmporteerde (oude) Excel bestanden en het aanmaken van nieuwe accounts voor verschillende rollen. 

## Scope
Een bezem / conversie vak applicatie waarin je vakken op kan zoeken , archiveren, keuren, een nieuw vak voor kan stellen, een opmerking achter kan laten, het import/exporteren van Excel bestanden en het bekijken van versiegeschiedenis.

Om zo vakken op te zoeken, te archiveren, keuren, een nieuw vak voor te stellen, een opmerking achter te laten, het importeren en exporteren van een Excel bestand, Het bekijken van de versiegeschiedenis van de geïmporteerde (oude) Excel bestanden en het aanmaken van nieuwe accounts voor verschillende rollen. 

# Opdracht
## MVP
### 1. Gebruikers kunnen van een cursus informatie bekijken.
Als een gebruiker op de homepagina op een cursus klikt, wordt er op een nieuwe pagina informatie over de cursus getoont. Deze informatie bevat: De cursus zelf (code, naam en ec-punten), de conversie cursus, de periode en de toetsen.
<hr/>

Deze MVP heeft invloed op de stap 
> Student zoekt naar regel met desbetreffende cursus 

uit het bedrijfsproces.

### 2. Cursus-coördinators kunnen een cursus archiveren.
Op de cursus informatie pagina is er knop genaamd "Archive". Wanneer hier op geklikt wordt, wordt de cursus gearchiveerd. Hierna kan niet meer voor de cursus worden ingeschreven en kan deze niet meer worden opgezocht, WEL kan de informatie van de cursus nog bekeken worden.
<hr/>

Deze MVP heeft invloed op de stap 
> coördinator past excel bestand aan 

uit het bedrijfsproces.

_Deze MVP is afhandelijk van 1. Gebruikers kunnen van een cursus informatie bekijken._

## User Story's
> Als {rol} wil ik {functionaliteit}, zodat {doel}.

### Tim
[UserStory #1](https://github.com/Tim-Bolhoeve/GroepZeroPRFEP/issues/1) <br/>
Als Student kan ik vakken opzoeken zodat ik informatie kan vinden over een vak.

[UserStory #2](https://github.com/Tim-Bolhoeve/GroepZeroPRFEP/issues/2) <br/>
Als Student kan ik zoekopdrachten filteren zodat ik gemakkelijk en snel precies kan zoeken waar ik naar zoek.

(Algemene UserStory) <br/>
Als Student kan ik vakken bekijken zodat ik het overzicht kan houden. 

### Jelle
[UserStory #7](https://github.com/Tim-Bolhoeve/GroepZeroPRFEP/issues/7) <br/>
Als Student kan ik de gegevens van het vervangende vak inzien zodat ik deze informatie kan gebruiken voor het inschrijven.

[UserStory #8](https://github.com/Tim-Bolhoeve/GroepZeroPRFEP/issues/8) <br/>
Als examencommissie kan ik een bezem vak archiveren zodat er zodra er een bezem vak niet meer gedoceerd wordt, deze geen verwarring kan brengen onder studenten en docenten.

(Algemene UserStory) <br/>
Als Student kan ik vakken bekijken zodat ik het overzicht kan houden. 

### Damian
[UserStory #5](https://github.com/Tim-Bolhoeve/GroepZeroPRFEP/issues/5) <br/>
Als onderwijscommissie kan ik een opmerking bij een vak achterlaten om zo extra informatie door te kunnen geven aan andere bevoegde leden.

[UserStory #6](https://github.com/Tim-Bolhoeve/GroepZeroPRFEP/issues/6) <br/>
Als onderwijscommissie kan ik een nieuw bezem vak voorstellen zodat de examencommissie dit goed kan keuren zodra zij het er mee eens zijn.

### Kevin
[UserStory #4](https://github.com/Tim-Bolhoeve/GroepZeroPRFEP/issues/4) <br/>
Als onderwijscommissie kan ik een excel template importeren om zo de gegevens in het systeem te zetten.

[UserStory #3](https://github.com/Tim-Bolhoeve/GroepZeroPRFEP/issues/3) <br/>
Als onderwijscommissie kan ik exporteren naar excel om informatie vanuit het systeem makkelijk in kan lezen.

### Ewout
Als examencommissie kan ik een bezem vak aanpassen zodat wanneer er een bezem vak wordt aangepast, dit zichtbaar is online.

Als examencommissie kan ik een voorstel beoordelen zodat degenen die dit voorstel hebben toegestuurd daar online antwoord op krijgen.

##  Learning Stories (individueel)

### Tim
Ik wil leren omgaan met LitElement, Vaadin-Router en Redux om dynamisch een tabel in te kunnen vullen zodat ik genoeg kennis heb voor het maken van mij user story (Als Student kan ik vakken opzoeken zodat ik informatie kan vinden over een vak).


***


#### Welke kennis is nodig?
Redux om zo de state van de cursussen op te halen, LitElement om zo de tabellen netjes in te kunnen vullen en Vaadin-Router om zo de juiste pagina te laten zien na het zoeken van een cursus.

#### Hoe kom ik aan deze kennis?
Veel informatie uit de les / slides van de presentatie (die op te zoeken zijn in [Canvas](https://canvas.hu.nl/)), [Youtube](https://www.youtube.com/), [Lit documentatie](https://lit.dev/), [Vaadin-Router](https://vaadin.github.io/router/vaadin-router/#/namespaces/Router), [Redux](https://redux.js.org/introduction/getting-started) en natuurlijk, niet te vergeten [StackOverflow](https://stackoverflow.com/).

#### Hoe toon ik aan dat ik over de kennis beschik?
Via de branch: [tim-devlopment-2](https://github.com/Tim-Bolhoeve/GroepZeroPRFEP/tree/tim-development-2) en daarin de commits die ik heb gemaakt.


***
***


### Jelle
Ik wil zelf meer leren over de basis van javascript zodat ik goed mijn web-componenten kan maken en om zo mijn user-stories af te kunnen ronden, ik merk dat ik nog te weinig kennis heb van simpele veel gebruikte dingen in javascript. Ik vind dat belangrijk om te leren zodat ik gemakkelijker lit-element, vaadin-router en redux kan gebruiken.


***


#### Welke kennis is nodig?
Veel gebruikte dingen in javascript zijn bijvoorbeeld arrow functies. Of het verschil tussen bijvoorbeeld Const en Let. Of dingen zoals Arrays en alle bijhorende functies daarbij (map bijvoorbeeld). Ook is het belangrijk om te weten hoe je events kan aanmaken en opvangen. Als laatste is het weten hoe objecten zijn opgebouwd erg belangrijk. 

#### Hoe kom ik aan deze kennis?
Deze kennis is te vinden door goed de officiële documentatie door te lezen en door naar meerdere bronnen te kijken zodat ik een goed beeld krijg van de opgezochte termen. Een goede bron om meer over de basis van javascript te leren is bijvoorbeeld: [Mozilla Developer](https://developer.mozilla.org).

Als ik snel en gemakkelijk een stukje javascript code wil ga ik naar de website [w3schools](https://www.w3schools.com/).
Als ik om een of andere reden de documentatie niet goed begrijp helpt het altijd om er op [YouTube](https://www.youtube.com/) een uitleg video over te kijken.

#### Hoe toon ik aan dat ik over de kennis beschik?
Door de opgenoemde items van javascript op meerdere plekken op de juiste manier in mijn code te gebruiken. En om ze terug te vinden in mijn branches: <br/>
[UserStory-8](https://github.com/Tim-Bolhoeve/GroepZeroPRFEP/tree/UserStory-8) <br/>
[UserStory-7](https://github.com/Tim-Bolhoeve/GroepZeroPRFEP/tree/UserStory-7) 


***
***


### Damian
Voor deze periode wil ik graag leren hoe ik met Lit-Element, redux en Vaadin-Router een custom component kan maken die data kan opslaan en actions kan uitvoeren die ervoor zorgt dat data gekeurd kan worden.


***


#### Welke kennis is nodig?
Via redux kan ik de state van een cursus bepalen. Vaadin router zorgt ervoor dat mijn pagina een pad heeft en ik dus mijn pagina kan laden. Via litElement kan ik zorgen dat de lijst goed ingevult is.

#### Hoe kom ik aan deze kennis?
De meeste informatie komt van de slides en google. Sites als w3school en StackOverflow hebben me erg geholpen. Maar ook verschillende youtube videos hebben me belangerijke dingen geleerd.

#### Hoe toon ik aan dat ik over de kennis beschik?
Alles wat ik gedaan heb en moest doen staan in de documentatie en de [damian-development](https://github.com/Tim-Bolhoeve/GroepZeroPRFEP/tree/damian-development) branch.

***
***

### Kevin
Deze periode wil ik graag leren over custom components in javascript met behulp van litelement. Verder wil ik ook graag leren hoe state management werkt met redux en hoe single page applications werken met vaadin router.

***

#### Welke kennis is nodig?
Om dit te bereiken is kennis nodig van javascript, redux en andere web gerelateerde onderdelen zoals HTML en CSS.

***
#### Hoe kom ik aan deze kennis?
Door het lezen van de slides op canvas, het lezen van documentatie en youtube video's

#### Hoe toon ik aan dat ik over de kennis beschik?
Door het uit op een correcte wijze uit te werken in het project 

***
***

### Ewout
Ik wil dit blok graag leren over hoe ik een lit-element kan integreren in javascript files, hoe een custom component gemaakt wordt en hoe daarmee gewerkt moet worden. Ik heb naar mijn mening nog niet zo veel kennis van javascript als ik zou willen dus dit is een goede manier om er meer over te weten te komen.


***


#### Welke kennis is nodig?
Een basiskennis van Javascript en de algemene en potentiële cohesie daarvan met html. Daarbij is het ook belangrijk om de samenhang en duidelijke indeling van javascript en html files onder de knie te hebben.

#### Hoe kom ik aan deze kennis?
Door veel documentatie te bekijken, veel te googlen en filmpjes te bekijken.

#### Hoe toon ik aan dat ik over de kennis beschik?
Door het bovenstaande goed uit te voeren op mijn branch: [ewout-development](https://github.com/Tim-Bolhoeve/GroepZeroPRFEP/tree/ewout-development).

***
***

## Enabler Stories
> Als team moeten we eerst {enabler}, zodat {doel}.

### Enabler Story 1.
Als team moeten we eerst de Vaadin-router implementatie werkend hebben, zodat de components goed ingeladen worden per url. <br/>
[Vaadin-router](https://github.com/Tim-Bolhoeve/GroepZeroPRFEP/blob/main/src/misc/routes.js)

### Enabler Story 2.
Als team moet elke html pagina (wireframe) omgezet worden naar een custom component, zodat deze in javascript met data/objecten kunnen werken. <br/>
[Components](https://github.com/Tim-Bolhoeve/GroepZeroPRFEP/tree/main/src/components)

### Enabler Story 3.
Als team moet de applicatie online worden gezet, zodat gekeken kan worden of die online nog werkt. <br/>
[Heroku](https://groepzeroprfep.herokuapp.com/)

