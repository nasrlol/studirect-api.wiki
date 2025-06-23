Welkom bij de documentatie van de **Studirect API**. Deze API is ontwikkeld als onderdeel van een programmeerproject en vormt de backend voor het Studirect-platform. Op deze pagina vind je een overzicht van het project, de belangrijkste functionaliteiten, gebruikte technologieën, en links naar verdere documentatie.

---

## Inhoud

- [Belangrijkste functionaliteiten](#belangrijkste-functionaliteiten)
- [Gebruikte technologieën](#gebruikte-technologieën)
- [Snelstart](#snelstart)
- [Belangrijke Wiki-pagina’s](#belangrijke-wiki-paginas)
- [Bronnen & Referenties](#bronnen--referenties)

---

## Belangrijkste functionaliteiten

- Gebruikersregistratie en -authenticatie (inclusief role-based access control)
- Match functionaliteit voor studenten en bedrijven
- Beveiligingsmaatregelen zoals CORS, login throttling, en beveiligde routes
- Ondersteuning voor pagination en PATCH-updates
- Profielbeheer
- Chat functie tussen bedrijven en studenten
- Bedrijven vinden op basis van kaart locatie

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

---

## ERD

+----------------+         +----------------+         +----------------+
| SKILL          |         | STUDENT        |         | DIPLOMA        |
|----------------|         |----------------|         |----------------|
| PK id          |<------->| PK id          |-------->| PK id          |
| name           |    *..* | first_name     |    0..1 | type           |
| description    |         | last_name      |         | created_at     |
| created_at     |         | email          |         | updated_at     |
| updated_at     |         | password       |         |                |
|                |         | study_direction|         |                |
|                |         | FK graduation_track      |                |
|                |         | job_preferences|         |                |
|                |         | cv             |         |                |
|                |         | profile_complete         |                |
|                |         | profile_photo  |         |                |
|                |         | role           |         |                |
|                |         | created_at     |         |                |
|                |         | updated_at     |         |                |
+----------------+         +----------------+         +----------------+
       |                         |    |
       |                         |    |
+----------------+               |    |               +----------------+
| COMPANY        |               |    |               | ADMIN          |
|----------------|               |    |               |----------------|
| PK id          |<--------------+----+-------------->| PK id          |
| name           |        *..* messages *..1          | email          |
| email          |                                    | password       |
| password       |                                    | profile_photo  |
| plan_type      |         +----------------+         | role           |
| job_types      |<------->| CONNECTION     |         | created_at     |
| job_domain     |    1..* |----------------|         | updated_at     |
| booth_location |         | PK id          |         |                |
| photo          |         | FK student_id  |         +----------------+
| speeddate_duration       | FK company_id  |
| company_description      | status         |
| job_title      |         | skill_match_percentage |
| job_requirements         | created_at     |
| job_description|         | updated_at     |
| company_location|        |                |
| role           |         +----------------+
| created_at     |
| updated_at     |         +----------------+
+----------------+         | APPOINTMENT    |
       |                   |----------------|
       |                   | PK id          |
       +------------------>| FK student_id   |
                     1..* | FK company_id   |
                          | time_start     |
                          | time_end       |
                          | created_at     |
                          | updated_at     |
                          |                |
                          +----------------+

+----------------+         +----------------+
| MESSAGE        |         | LOG            |
|----------------|         |----------------|
| PK id          |         | PK id          |
| sender_id      |         | actor          |
| sender_type    |         | actor_id       |
| receiver_id    |         | action         |
| receiver_type  |         | target_type    |
| content        |         | timestamp      |
| created_at     |         | severity       |
| updated_at     |         | created_at     |
|                |         | updated_at     |
+----------------+         +----------------+