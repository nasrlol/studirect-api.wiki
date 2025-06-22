Welkom bij de documentatie van de **Studirect API**. Deze API is ontwikkeld als onderdeel van een programmeerproject en vormt de backend voor het Studirect-platform. Op deze pagina vind je een overzicht van het project, de belangrijkste functionaliteiten, gebruikte technologieën, en links naar verdere documentatie.

---

## Inhoud

- [Overzicht](#overzicht)
- [Belangrijkste functionaliteiten](#belangrijkste-functionaliteiten)
- [Gebruikte technologieën](#gebruikte-technologieën)
- [Snelstart](#snelstart)
- [Belangrijke Wiki-pagina’s](#belangrijke-wiki-paginas)
- [Bronnen & Referenties](#bronnen--referenties)

---

## Overzicht

De Studirect API biedt endpoints voor authenticatie, gebruikersbeheer, bestandsuploads, en meer. Het is gebouwd met een focus op veiligheid, schaalbaarheid en onderhoudbaarheid.

---

## Belangrijkste functionaliteiten

- Gebruikersregistratie en -authenticatie (inclusief role-based access control)
- Bestanden uploaden en beheren
- Match functionaliteit voor studenten en bedrijven
- Beveiligingsmaatregelen zoals CORS, login throttling, en beveiligde routes
- Ondersteuning voor pagination en PATCH-updates
- Profielbeheer, inclusief profielfoto’s

---

## Gebruikte technologieën

- **Backend:** PHP (Laravel framework)
- **Templating:** Blade
- **Overig:** Diverse PHP-libraries voor beveiliging, validatie, en logging

---

## Snelstart

```bash
git clone https://github.com/nasrlol/studirect-api.git
cd studirect-api
composer install
cp .env.example .env
# Configureer je .env bestand met de juiste database- en API-sleutels
php artisan key:generate
php artisan migrate
php artisan serve
```

Voor meer details, zie de [Projectdocumentatie](Studirect-API-–-Projectdocumentatie).

---

## Belangrijke Wiki-pagina’s

- [Projectdocumentatie](Studirect-API-–-Projectdocumentatie)
- [Authenticatie & Autorisatie](Authenticatie-&-Autorisatie)
- [Bestanden uploaden](Bestanden-uploaden)
- [ROUTES & API endpoints](ROUTES)
- [Security](Security)
- [Match Functionaliteit](Match-Functionaliteit)
- [Services](Services)

Voor overige onderwerpen, zie het volledige menu.

---

## Bronnen & Referenties

- [Laravel officiële documentatie](https://laravel.com/docs)
- [PHP officiële documentatie](https://www.php.net/docs.php)
- [OWASP Security Practices](https://owasp.org/www-project-top-ten/)
- [Composer](https://getcomposer.org/)
- [ChatGPT](https://chatgpt.com/)
- [Copilot](https://github.com/copilot)
