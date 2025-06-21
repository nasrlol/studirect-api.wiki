# Doelgroepen en Gebruikers

Ons project volgt drie groepen: admins, bedrijven en studenten.

Alle 3 groepen moeten kunnen inloggen met een mail en wachtwoord.

## Admins

- Er moet een pagina zijn waar ze in staat zijn accounts toe te voegen voor bedrijven die zich ingeschreven hebben, waarbij ze het bedrijf hun mail, tijdelijk wachtwoord, en naam ingeven. wanneer dit goed lukt komt er een vorm van feedback tevoorschijn (adding user succes fzo)
- Er moet ook een pagina zijn waar deze accounts getoond worden, met een knop/dropdown om de admin te laten kiezen tussen bedrijven en studenten. Verder zou een search functie voor de namen ook handig zijn.
    - Bij de bedrijven staat er korte informatie bij, maar ook een verwijder knop, voor bedrijven te verwijderen die bijvoorbeeld zich uitschrijven voor de carreerlaunch.
    - Bij de studenten moet hun informatie ook getoond worden, maar verwijdert de verwijder knop niet het account zelf, maar de informatie over de student, meer account deactiveren/bannen dan verwijderen
- Er moet een pagina zijn voor een logboek dat de administrator kan bekijken, waar hij acties kan bekijken zoals een student dat met een bedrijf matched en een account dat zijn informatie aanpast.
    - Uiteraard is een filteroptie op datum redelijk handig hierbij. Een zoekfunctie op naam is ook best aangeraden. Met eventuele kleur en icoon aanduidingen (kritieke meldingen springen er visueel uit)
- Bij het logboek een eventuele dashboard met het aantal aangemaakte accounts, aantal studenten dat aanwezig gaan zijn, aantal actieve gebruikers, aantal matches per bedrijf, meest populaire bedrijven/studenten, aantal geplande speeddates
- Bij het logboek een functie om de lijst met afspraken te exporteren indien nodig, bijvoorbeeld naar pdf of csv

Navigatiebalk admins:  
bedrijven beheren | studenten beheren | accounts aanmaken | logboek

---

## Bedrijven

- Als men naar de site gaat zonder inloggen, kan een bedrijf op een knop drukken om zich in te schrijven voor de career launch. Het bedrijf wordt dan herleid naar een invoerpagina, waar het bedrijf zijn naam en mail gevraagd wordt. Het bedrijf krijgt ook via een dropdown menu de keuze tussen drie betalingsplannen, met een grotere en betere plek voor de duurdere prijs. Er is uiteindelijk een knop om de aanvraag in te dienen.
- Bij het inloggen voor de eerste keer wordt er eerst gevraagd het wachtwoord van het bedrijf te veranderen. Dit is een simpel scherm met 2 text invoervelden, vragende voor een wachtwoord en een bevestiging wachtwoord, en dan een knop voor het veranderen van het wachtwoord. Vanaf de tweede keer wordt een email/gebruikersnaam vereist + wachtwoord; bij het ingeven van een verkeerd wachtwoord of email/username foutmelding dat een van de twee fout is.
- Na het veranderen van het wachtwoord wordt er een form gebruikt om meerdere dingen van het bedrijf te vragen, zoals een korte beschrijving, wat voor jobs ze vragen (stagiares, full-time, studentenjobs) via checkboxen, welk type jobs (programmeren, cybersecurity, AI) ze zoeken in de studenten (ook via checkboxen), en eventueel een mogelijkheid om een foto te uploaden. Hoe lang een speeddate zou duren wordt ook meegegeven (zoals 5, 10, 15 minuten), samen met andere relevante informatie.
- Op hun hoofdscherm krijgt het bedrijf enkele dingen te zien. Zo moeten ze een knop hebben om info te zien te krijgen over de career launch, zoals hun geplande locatie in de school. Verder is er een knop om berichten te kunnen bekijken, een knop om geplande afspraken te kunnen bekijken, en een knop om instellingen terug aan te passen. Deze knoppen kunnen in een navigatiebalk gezet worden, bij telefoon best onderaan en bij desktop best bovenaan.
    - De plattegrond van de career launch kan best een simpel scherm zijn, met gewoon de plattegrond en de informatiebalk. Veel meer moet er niet bij.
    - Het scherm voor berichten toont een lijst met alle chats, met een mogelijkheid om erop te klikken om ze te bekijken. Op de desktop kan de berichtenlijst aan de kant bewaard worden, op de telefoon wordt dit best verborgen tijdens het lezen van een chat, met een pijl om terug te gaan. Indien er nog geen chats zijn, wordt de tekst “nog geen berichten” getoond.
    - Het scherm voor de afspraken toont een tabel met aan de linkerkant de tijdstippen, met het aantal mogelijke tijdstippen getoond bovenaan. Er wordt getoond welke tijdstippen ingenomen zijn, met de naam van de student erbij. Op de student kan er eventueel geklikt worden om informatie over deze student te bekijken.

**Vb tabel:**

|         | Tijdslot 1         | Tijdslot 2         |
|---------|--------------------|--------------------|
| 9u-9u15 | Jarno Janssens     | Steven Deloof      |
| 9u15-9u30 | John Pardon      | Fred Raket         |