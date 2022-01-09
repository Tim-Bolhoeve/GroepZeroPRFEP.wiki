Tim
___________________________________________________________________________

Use case


Use case templates
> UC-01
> Beschrijving
> Naam
> Vakken opzoeken
> Beschrijving
> Actor kan vakken filteren door middel van een zoekbalk
> Actors
> Student, Onderwijscoördinator, Examencommissie, Onderwijscommissie
> Preconditie
> Actor moet ingelogd zijn
> Scenario
> Het systeem start op
> Actor klikt op de zoekbalk
> Actor voert zoekterm(en) in
> Systeem sluit af
> Postconditie
> Systeem laat een tabel zien met daarin de juiste gegevens gebaseerd op de zoekterm(en)
> Alternatief Scenario
> n.v.t
> Exception scenario
> UC-E-01
> Trigger
> Actor heeft een zoekterm ingevoerd die geen resultaten geeft
> Scenario
> Systeem start op
> Actor klikt op de zoekbalk
> Actor voert zoekterm(en) in
> Systeem geeft foutmelding dat er niet is om te laten zien 
> Systeem stuurt actor terug naar stap 2
> E-Postconditie
> n.v.t







UC-02
Beschrijving
Naam
Vakken filteren
Beschrijving
Actor kan vakken filteren door middel van een dropdown
Actors
Student, Onderwijscoördinator, Examencommissie, Onderwijscommissie
Preconditie
Actor moet ingelogd zijn
Scenario
Het systeem start op
Actor klikt op de filter knop
Systeem toont verschillende opties
Actor kiest een van de gegeven opties
Systeem sluit af
Postconditie
Systeem laat een tabel zien met daarin de juiste gegevens gebaseerd op het filter
Alternatief Scenario
n.v.t
Exception scenario
n.v.t



Toestandsdiagrammen





Klassendiagram


___________________________________________________________________________
Jelle
___________________________________________________________________________
Klassendiagram

Bezem vak archiveren
“Als examencommissie kan ik een bezem vak archiveren zodat er zodra er een bezem vak niet meer gedoceerd wordt, deze geen verwarring kan brengen onder studenten en docenten.”
Use case diagram


Use case templates

UC-01
 
Naam
Cursus archiveren
Beschrijving
Actor kan een cursus archiveren.
Actors
Examencommissie
Main scenario

Pre conditie
Cursus moet zijn geactiveerd.
Scenario
1.      Systeem toont cursus.
2.      Als Actor is geautoriseerd.
2.1.   Systeem toont “archiveren” knop
2.2.   Actor drukt op “archiveren” knop
2.3.   Systeem archiveert cursus.
3.      Usecase eindigt.
Postconditie
Cursus is gearchiveerd.



Alternatief scenario

ID
Niet geautoriseerd
Trigger
Actor is in stap 2 niet geautoriseerd
Scenario
1. Systeem toont cursus
2. Usecase eindigt
Postconditie
n.v.t.



Exception scenario
n.v.t.

 




UC-02
 
Naam
Cursus activeren
Beschrijving
Actor kan een cursus activeren.
Actors
Examencommissie
Main scenario

Pre conditie
Actor is geautoriseerd
Scenario
1.      Systeem toont lijst met cursussen
2.      Actor selecteert cursussen die geactiveerd moeten worden.
3.      Actor drukt na selectie op “Activeren” knop.
4.      Systeem activeert geselecteerde cursussen.
5.      Usecase eindigt
Postconditie
Cursussen zijn geactiveerd.



Alternatief scenario

ID
Niet geautoriseerd
Trigger
Actor is in preconditie niet geautoriseerd
Scenario
1. Systeem laadt in plaats van pagina een 405 error zien.
2. Usecase eindigt.
Postconditie
n.v.t.



Exception scenario
n.v.t.



Toestandsdiagram




















Gegevens vervangend vak inzien
“Als gebruiker kan ik de gegevens van het vervangende vak inzien zodat ik deze informatie kan gebruiken voor het inschrijven.”
Zelfde klassendiagram gebruikt als Bezem vak archiveren.
Use case diagram


Use case template(s)

UC-04
 
Naam
Gegevens vervangend vak inzien
Beschrijving
Actor de gegevens van een gekozen vak bekijken.
Actors
Examencommissie, Student, enzo.
Main scenario

Pre conditie
-
Scenario
1.      Systeem toont lijst met cursussen.
2.      Actor selecteert cursus.
3.      Systeem toont cursus.
4.      Use case eindigt.
Postconditie
-



Alternatief scenario
n.v.t.
Exception scenario
n.v.t.

Toestandsdiagram



Damian
___________________________________________________________________________
Use case






















Use case templates
UC-03
Beschrijving
Naam
Opmerking plaatsen
Beschrijving
Actor kan een opmerking plaatsen onder een bezemvak
Actors
Onderwijscoördinator
Preconditie
Actor moet ingelogd zijn
Scenario
Het systeem start op
Actor gaat naar de vakkenlijst
Actor klikt op een vak
Actor schrijft een opmerking
Actor klikt op verzenden
Systeem sluit af
Postconditie
Er komt een opmerking te staan onder die aan een vak is gekoppeld
Alternatief Scenario
UC-A-03



Trigger
Actor wil zijn opmerking annuleren
Scenario
Het systeem start op
Actor gaat naar de vakkenlijst
Actor klikt op een vak
Actor schrijft een opmerking
Actor klikt op annuleren
Systeem sluit af
A-Postconditie
n.v.t
Exception scenario
UC-E-03
Trigger
Actor heeft een ongeldige invoer gegeven
Scenario
Het systeem start op
Actor gaat naar de vakkenlijst
Actor klikt op een vak
Actor schrijft een opmerking
er komt een foutmelding die aangeeft dat er niets is ingevuld / te veel is ingevuld
Systeem sluit af
E-Postconditie
n.v.t






UC-04
Beschrijving
Naam
Bezemvak voorstellen
Beschrijving
Actor kan een Bezemvak voorstellen
Actors
Onderwijscoördinator
Preconditie
Actor moet ingelogd zijn
Scenario
Het systeem start op
Actor gaat naar bezemvak aanmaken en voorstellen
Actor maakt een volledig bezemvak aan
Actor stelt de bezemvak voor
het systeem sluit af
Postconditie
Bezemvak is voorgesteld
Alternatief Scenario
UC-A-04



trigger
Actor wil bezemvak tijdelijk opslaan
scenario
Het systeem start op
Actor gaat naar bezemvak aanmaken en voorstellen
Actor maakt niet volledige bezemvak aan
Actor klikt op tijdelijk opslaan
actor maakt de bezemvak af
Actor stelt de bezemvak voor
het systeem sluit af
Exception scenario
UC-E-04
Trigger
Actor heeft een ongeldige invoer gegeven
Scenario
Het systeem start op
Actor gaat naar de vakkenlijst
Actor klikt op een vak
Actor schrijft een opmerking
er komt een foutmelding die aangeeft dat er niets is ingevuld / te veel is ingevuld
Systeem sluit af
E-Postconditie
n.v.t









UC-05
Beschrijving
Naam
Bezemvak goedkeuren
Beschrijving
Actor kan een Bezemvak goedkeuren
Actors
Examencommisie
Preconditie
Actor moet ingelogd en de juiste rol hebben
Scenario
Het systeem start op
Actor gaat naar de voorgestelde bezemvakken pagina
Actor keurt bezemvak goed
Het systeem sluit af
Postconditie
De bezemvak is toegevoegd aan de lijst met bezemvakken
Alternatief Scenario
UC-A-05



trigger
Actor wil bezemvak weigeren
scenario
Het systeem start op
Actor gaat naar de voorgestelde bezemvakken pagina
Actor weigerd de bezemvak
bezemvak
Het systeem sluit af
Postconditie
n.v.t
Exception scenario
n.v.t



Toestandsdiagrammen









Klassendiagram











Kevin
___________________________________________________________________________

Use case











Use case templates

UC-10
Beschrijving
Naam
Excel sheet importeren 
Beschrijving
Actor kan een excel sheet met bezemvakken importeren in het systeem
Actors
Onderwijscommissie
Preconditie
Actor moet ingelogd zijn
Scenario
Systeem start op
Actor drukt op importeren knop
Actor selecteert excel bestand
Systeem sluit af
Postconditie
De bezemvakken zijn geïmporteerd en opgeslagen op het systeem
Alternatief Scenario

n.v.t


Exception scenario
UC-E-10


trigger
Actor selecteer onjuist bestand
scenario
Het systeem start op
Actor drukt op importeren knop
Actor selecteert bestand
Systeem toont foutmelding
Systeem sluit af
postconditie
n.v.t
















UC-11
Beschrijving
Naam
Bezemvakken exporteren naar excel sheet
Beschrijving
Actor kan alle bezemvakken exporten tot een excel sheet
Actors
Onderwijscommissie
Preconditie
Actor moet ingelogd zijn
Scenario
Systeem start op
Actor drukt op exporteren knop
Systeem sluit af
Postconditie
De actor heeft een excel sheet met bezemvakken
Alternatief Scenario

n.v.t


Exception scenario
n.v.t




Toestandsdiagrammen




Klassendiagram




































Ewout
___________________________________________________________________________

Use case










Use case templates

UC-05
Beschrijving
Naam
Bezemvak aanpassen
Beschrijving
Actor kan een Bezemvak aanpassen
Actors
Examencommissie
Preconditie
Actor moet ingelogd zijn
Scenario
Het systeem start op.
 Actor gaat naar bezemvakken overzicht scherm.
Actor maakt een kiest bij het aan te passen bezemvak “aanpassen”.
Actor gaat naar bezemvak aanpassen scherm.
Actor past het bezemvak aan.
Actor selecteert “submit”.
het systeem sluit af
Postconditie
Het bezemvak is aangepast.
Alternatief Scenario
n.v.t.








Exception scenario
UC-E-05
Trigger
Actor heeft niets aangepast
Scenario
Het systeem start op.
Actor gaat naar bezemvak aanpassen scherm.
Actor past niets aan.
Actor klikt op “submit”.
er komt een foutmelding die aangeeft dat er niets is veranderd
Systeem sluit af
E-Postconditie
n.v.t









UC-06
Beschrijving
Naam
Voorstel beoordelen
Beschrijving
Actor kan een voorstel beoordelen
Actors
Examencommissie
Preconditie
Actor moet ingelogd zijn
Scenario
Het systeem start op.
Actor gaat naar het voorstel beoordelen scherm.
Actor leest het voorstel door.
Actor klikt op goedkeuren of afkeuren.
het systeem sluit af
Postconditie
Het voorstel is beoordeeld
Alternatief Scenario
n.v.t.








Exception scenario
UC-E-06
Trigger
Er is geen voorstel om te beoordelen
Scenario
Het systeem start op.
Actor gaat naar voorstel beoordelen scherm.
Systeem heeft geen voorstellen.
Systeem geeft een foutmelding die aangeeft dat alle voorstellen al beoordeeld zijn.
Actor wordt teruggestuurd naar hoofdscherm.
Systeem sluit af
E-Postconditie
n.v.t




Toestandsdiagrammen







Klassendiagram

