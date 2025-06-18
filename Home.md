<html><head></head><body><h1>Studirect API – Projectdocumentatie</h1>
<p>Een Laravel-gebaseerde REST API voor het beheren van speeddates tussen studenten en bedrijven.</p>
<hr>
<h2>Inhoudstafel</h2>
<ol>
<li>
<p><a href="#beschrijving">Beschrijving</a></p>
</li>
<li>
<p><a href="#technologie%C3%ABn">Technologieën</a></p>
</li>
<li>
<p><a href="#setup-en-installatie">Setup en installatie</a></p>
</li>
<li>
<p><a href="#authenticatie">Authenticatie</a></p>
</li>
<li>
<p><a href="#api-routes">API Routes</a></p>
</li>
<li>
<p><a href="#services">Services</a></p>
</li>
<li>
<p><a href="#database-modeloverzicht">Database Modeloverzicht</a></p>
</li>
<li>
<p><a href="#mailable-templates">Mailable Templates</a></p>
</li>
<li>
<p><a href="#logging">Logging</a></p>
</li>
<li>
<p><a href="#seeder--fakerdata">Seeder- en Fakerdata</a></p>
</li>
<li>
<p><a href="#toekomstige-features">Toekomstige Features</a></p>
</li>
</ol>
<hr>
<h2>Beschrijving</h2>
<p><strong>Studirect API</strong> is de backend van een matchmakingplatform tussen studenten en bedrijven. Studenten kunnen speeddates plannen met bedrijven via een aparte frontend. De backend beheert de authenticatie, communicatie, logging, en databeheer.</p>
<hr>
<h2>Technologieën</h2>
<ul>
<li>
<p>Laravel 10 (PHP 8.2)</p>
</li>
<li>
<p>MySQL / MariaDB</p>
</li>
<li>
<p>Mail (SMTP via Mailtrap of Postfix)</p>
</li>
<li>
<p>RESTful API</p>
</li>
<li>
<p>Laravel Tinker &amp; Artisan CLI</p>
</li>
<li>
<p>Laravel Factories &amp; Seeders</p>
</li>
<li>
<p>Blade e-mail templates</p>
</li>
</ul>
<hr>
<h2>Setup en installatie</h2>
<ol>
<li>
<p>Clone de repository:</p>
<pre><code class="language-bash">git clone https://github.com/jouwrepo/studirect-api.git
cd studirect-api
</code></pre>
</li>
<li>
<p>Installeer afhankelijkheden:</p>
<pre><code class="language-bash">composer install
</code></pre>
</li>
<li>
<p>Kopieer de <code>.env</code> file:</p>
<pre><code class="language-bash">cp .env.example .env
</code></pre>
</li>
<li>
<p>Genereer de app key:</p>
<pre><code class="language-bash">php artisan key:generate
</code></pre>
</li>
<li>
<p>Migreer en seed de database:</p>
<pre><code class="language-bash">php artisan migrate --seed
</code></pre>
</li>
<li>
<p>Start de server:</p>
<pre><code class="language-bash">php artisan serve
</code></pre>
</li>
</ol>
<hr>
<h2>Authenticatie</h2>
<ul>
<li>
<p>Authenticatie gebeurt via e-mail en wachtwoord.</p>
</li>
<li>
<p>Laravel Sanctum wordt gebruikt voor token-gebaseerde authenticatie.</p>
</li>
<li>
<p>Bedrijven ontvangen een verificatie-e-mail bij registratie.</p>
</li>
<li>
<p>Studenten worden handmatig of automatisch via e-mail geverifieerd (zie <code>StudentVerification</code>).</p>
</li>
</ul>
<hr>
<h2>API Routes</h2>
<p>Alle routes zijn gedefinieerd in <code>routes/api.php</code>.</p>
<p>Belangrijke endpoints:</p>
<ul>
<li>
<p><code>/api/students</code></p>
</li>
<li>
<p><code>/api/companies</code></p>
</li>
<li>
<p><code>/api/appointments</code></p>
</li>
<li>
<p><code>/api/conversations</code></p>
</li>
<li>
<p><code>/api/messages</code></p>
</li>
<li>
<p><code>/api/logs</code></p>
</li>
</ul>
<p>Gebruik <code>php artisan route:list</code> voor het actuele overzicht.</p>
<hr>
<h2>Services</h2>
<p>Herbruikbare logica is gedefinieerd in <code>App\Services</code>, waaronder:</p>
<ul>
<li>
<p><code>MailService</code> – beheer van e-mailverzending</p>
</li>
<li>
<p><code>LogService</code> – logging van belangrijke acties</p>
</li>
<li>
<p>Andere domeinlogica buiten controllers</p>
</li>
</ul>
<hr>
<h2>Database Modeloverzicht</h2>

Model | Belangrijke attributen
-- | --
Student | first_name, last_name, email, track
Company | name, email, plan_type, booth_location
Appointment | student_id, company_id, time_slot
Message | sender_id, receiver_id, content
AdminLog | admin_id, action, target_type, severity


<hr>
<h2>Mailable Templates</h2>
<p>Alle mailable classes bevinden zich in <code>App\Mail</code>. Belangrijkste templates:</p>
<ul>
<li>
<p><code>StudentVerification</code></p>
</li>
<li>
<p><code>AppointmentConfirmation</code></p>
</li>
</ul>
<p>Gebruik <code>MailService</code> om deze templates aan te sturen vanuit controllers.</p>
<hr>
<h2>Logging</h2>
<p>Het <code>AdminLog</code> model houdt audit logging bij van acties binnen het systeem. Attributen zoals <code>target_type</code>, <code>target_id</code>, <code>severity</code>, en <code>action</code> worden opgeslagen bij create-, update- en delete-acties.</p>
<hr>
<h2>Seeder- en Fakerdata</h2>
<p>Seeders bevinden zich in <code>database/seeders</code>. Fakerdata wordt gegenereerd voor:</p>
<ul>
<li>
<p>Studenten</p>
</li>
<li>
<p>Bedrijven</p>
</li>
<li>
<p>Afspraken</p>
</li>
<li>
<p>Logs</p>
</li>
</ul>
<p>Seed de database via:</p>
<pre><code class="language-bash">php artisan db:seed
</code></pre>
<hr></body></html># Studirect API – Projectdocumentatie

Een Laravel-gebaseerde REST API voor het beheren van speeddates tussen studenten en bedrijven.

---

## Inhoudstafel

1. [[Beschrijving](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#beschrijving)](#beschrijving)
2. [[Technologieën](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#technologie%C3%ABn)](#technologieën)
3. [[Setup en installatie](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#setup-en-installatie)](#setup-en-installatie)
4. [[Authenticatie](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#authenticatie)](#authenticatie)
5. [[API Routes](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#api-routes)](#api-routes)
6. [[Services](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#services)](#services)
7. [[Database Modeloverzicht](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#database-modeloverzicht)](#database-modeloverzicht)
8. [[Mailable Templates](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#mailable-templates)](#mailable-templates)
9. [[Logging](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#logging)](#logging)
10. [[Seeder- en Fakerdata](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#seeder--fakerdata)](#seeder--fakerdata)
11. [[Toekomstige Features](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#toekomstige-features)](#toekomstige-features)

---

## Beschrijving

**Studirect API** is de backend van een matchmakingplatform tussen studenten en bedrijven. Studenten kunnen speeddates plannen met bedrijven via een aparte frontend. De backend beheert de authenticatie, communicatie, logging, en databeheer.

---

## Technologieën

* Laravel 10 (PHP 8.2)
* MySQL / MariaDB
* Mail (SMTP via Mailtrap of Postfix)
* RESTful API
* Laravel Tinker & Artisan CLI
* Laravel Factories & Seeders
* Blade e-mail templates

---

## Setup en installatie

1. Clone de repository:

   ```bash
   git clone https://github.com/jouwrepo/studirect-api.git
   cd studirect-api
   ```

2. Installeer afhankelijkheden:

   ```bash
   composer install
   ```

3. Kopieer de `.env` file:

   ```bash
   cp .env.example .env
   ```

4. Genereer de app key:

   ```bash
   php artisan key:generate
   ```

5. Migreer en seed de database:

   ```bash
   php artisan migrate --seed
   ```

6. Start de server:

   ```bash
   php artisan serve
   ```

---

## Authenticatie

* Authenticatie gebeurt via e-mail en wachtwoord.
* Laravel Sanctum wordt gebruikt voor token-gebaseerde authenticatie.
* Bedrijven ontvangen een verificatie-e-mail bij registratie.
* Studenten worden handmatig of automatisch via e-mail geverifieerd (zie `StudentVerification`).

---

## API Routes

Alle routes zijn gedefinieerd in `routes/api.php`.

Belangrijke endpoints:

* `/api/students`
* `/api/companies`
* `/api/appointments`
* `/api/conversations`
* `/api/messages`
* `/api/logs`

Gebruik `php artisan route:list` voor het actuele overzicht.

---

## Services

Herbruikbare logica is gedefinieerd in `App\Services`, waaronder:

* `MailService` – beheer van e-mailverzending
* `LogService` – logging van belangrijke acties
* Andere domeinlogica buiten controllers

---

## Database Modeloverzicht

| Model       | Belangrijke attributen                          |
| ----------- | ----------------------------------------------- |
| Student     | `first_name`, `last_name`, `email`, `track`     |
| Company     | `name`, `email`, `plan_type`, `booth_location`  |
| Appointment | `student_id`, `company_id`, `time_slot`         |
| Message     | `sender_id`, `receiver_id`, `content`           |
| AdminLog    | `admin_id`, `action`, `target_type`, `severity` |

---

## Mailable Templates

Alle mailable classes bevinden zich in `App\Mail`. Belangrijkste templates:

* `StudentVerification`
* `AppointmentConfirmation`

Gebruik `MailService` om deze templates aan te sturen vanuit controllers.

---

## Logging

Het `AdminLog` model houdt audit logging bij van acties binnen het systeem. Attributen zoals `target_type`, `target_id`, `severity`, en `action` worden opgeslagen bij create-, update- en delete-acties.

---

## Seeder- en Fakerdata

Seeders bevinden zich in `database/seeders`. Fakerdata wordt gegenereerd voor:

* Studenten
* Bedrijven
* Afspraken
* Logs

Seed de database via:

```bash
php artisan db:seed
```

---