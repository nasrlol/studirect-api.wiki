<html>
<head>

</head>
<body>

<p class="p1">Hier is de volledige versie van je tekst <span class="s1"><b>zonder emojis</b></span>, opgeschoond en netjes gestructureerd in Markdown-stijl. Je kan dit zo in je GitHub wiki of README.md plakken.</p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h1><b>studirect-api Wiki</b></h1></span></p>
<p class="p3"><br></p>
<p class="p1">Hieronder is een goede aanvulling op je studirect-api wiki. Ik splits het op in logische secties die je kan toevoegen per stuk. Deze structuur helpt om nieuwe developers snel op weg te helpen en het project overzichtelijk te houden.</p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>Inhoudstafel</b></h2></span></p>
<p class="p2"><span class="s2"><ol start="1"><li>
<p class="p1"><a href="#beschrijving">Beschrijving</a></p>
</li><li>
<p class="p1"><a href="#technologie%C3%ABn">Technologieën</a></p>
</li><li>
<p class="p1"><a href="#setup-en-installatie">Setup en installatie</a></p>
</li><li>
<p class="p1"><a href="#authenticatie">Authenticatie</a></p>
</li><li>
<p class="p1"><a href="#api-routes">API Routes</a></p>
</li><li>
<p class="p1"><a href="#services">Services</a></p>
</li><li>
<p class="p1"><a href="#database-modeloverzicht">Database Modeloverzicht</a></p>
</li><li>
<p class="p1"><a href="#mailable-templates">Mailable templates</a></p>
</li><li>
<p class="p1"><a href="#logging">Logging</a></p>
</li><li>
<p class="p1"><a href="#seeder--fakerdata">Seeder- en fakerdata</a></p>
</li><li>
<p class="p1"><a href="#toekomstige-features">Toekomstige features</a></p>
</li></ol></span></p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>Beschrijving</b></h2></span></p>
<p class="p3"><br></p>
<p class="p1"><span class="s1"><b>Studirect API</b></span> is de backend van een matchmakingplatform tussen studenten en bedrijven. Studenten kunnen speeddates plannen met bedrijven via een frontend (buiten deze repo), en dit wordt beheerd via deze Laravel API.</p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>Technologieën</b></h2></span></p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1">Laravel 10 (PHP 8.2)</p>
</li><li>
<p class="p1">MySQL / MariaDB</p>
</li><li>
<p class="p1">Mail (SMTP via Mailtrap)</p>
</li><li>
<p class="p1">RESTful API</p>
</li><li>
<p class="p1">Tinker &amp; Artisan CLI</p>
</li><li>
<p class="p1">Laravel Factories &amp; Seeders</p>
</li><li>
<p class="p1">Blade e-mail templates</p>
</li></ul></span></p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>Setup en installatie</b></h2></span></p>
<p class="p2"><span class="s2"><ol start="1"><li>
<p class="p1">Clone de repo:</p>
</li></ol></span></p>


<pre><code>git clone https://github.com/jouwrepo/studirect-api.git
cd studirect-api</code></pre>


<p class="p1"><span class="s1"><ol start="1"><li>
<p class="p1"><br></p>
</li><li>
<p class="p1">Installeer afhankelijkheden:</p>
</li></ol></span></p>


<pre><code>composer install</code></pre>


<p class="p1"><span class="s1"><ol start="2"><li>
<p class="p1"><br></p>
</li><li>
<p class="p1">Kopieer <span class="s1">.env</span>:</p>
</li></ol></span></p>


<pre><code>cp .env.example .env</code></pre>


<p class="p1"><span class="s1"><ol start="3"><li>
<p class="p1"><br></p>
</li><li>
<p class="p1">Genereer app key:</p>
</li></ol></span></p>


<pre><code>php artisan key:generate</code></pre>


<p class="p1"><span class="s1"><ol start="4"><li>
<p class="p1"><br></p>
</li><li>
<p class="p1">Setup database:</p>
</li></ol></span></p>


<pre><code>php artisan migrate --seed</code></pre>


<p class="p1"><span class="s1"><ol start="5"><li>
<p class="p1"><br></p>
</li><li>
<p class="p1">Start de server:</p>
</li></ol></span></p>


<pre><code>php artisan serve</code></pre>


<p class="p1"><br></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>Authenticatie</b></h2></span></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">Authenticatie gebeurt voorlopig op basis van e-mail en wachtwoord.</p>
</li><li>
<p class="p1">Er wordt gebruik gemaakt van Laravel Sanctum of JWT (vermeld wat van toepassing is).</p>
</li><li>
<p class="p1">Bedrijven krijgen een verificatiemail bij registratie.</p>
</li><li>
<p class="p1">Studenten worden handmatig geverifieerd of automatisch via mail (zie <span class="s1">StudentVerification</span>).</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>API Routes</b></h2></span></p>
<p class="p1"><br></p>
<p class="p3">Alle routes bevinden zich in <span class="s2">routes/api.php</span>. Belangrijke endpoints:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">/api/students</p>
</li><li>
<p class="p1">/api/companies</p>
</li><li>
<p class="p1">/api/appointments</p>
</li><li>
<p class="p1">/api/conversations</p>
</li><li>
<p class="p1">/api/messages</p>
</li><li>
<p class="p1">/api/logs</p>
</li></ul></span></p>
<p class="p1"><br></p>
<p class="p3">Gebruik <span class="s2">php artisan route:list</span> voor het actuele overzicht.</p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>Services</b></h2></span></p>
<p class="p1"><br></p>
<p class="p3">Services in <span class="s2">App\Services</span> bevatten herbruikbare logica zoals mailverzending (<span class="s2">MailService</span>), logging (<span class="s2">LogService</span>) en andere bedrijfsregels. Ze scheiden domeinlogica van controllers.</p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>Database Modeloverzicht</b></h2></span></p>



Model | Belangrijkste attributen
-- | --
Student | first_name, last_name, email, track
Company | name, email, plan_type, booth_location
Appointment | student_id, company_id, time_slot
Message | sender_id, receiver_id, content
AdminLog | admin_id, action, target_type, severity




<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>Mailable templates</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3">Alle e-mails worden gestuurd vanuit <span class="s2">App\Mail</span>:</p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">StudentVerification</p>
</li><li>
<p class="p1">AppointmentConfirmation</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p3">Gebruik <span class="s2">MailService</span> om mails te versturen vanuit controllers.</p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>Logging</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3">Er is een <span class="s2">AdminLog</span> model voor audit logging. Bij acties zoals create/delete worden logs opgeslagen met <span class="s2">target_type</span>, <span class="s2">target_id</span>, <span class="s2">severity</span>, enz.</p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>Seeder &amp; Fakerdata</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3">Seeders bevinden zich in <span class="s2">database/seeders</span>. Je kan fakerdata genereren voor:</p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">Studenten</p>
</li><li>
<p class="p1">Bedrijven</p>
</li><li>
<p class="p1">Afspraken</p>
</li><li>
<p class="p1">Logs</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p3">Gebruik:</p>

<pre><code>php artisan db:seed</code></pre>

<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>Toekomstige features</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">Real-time chat via WebSockets (bijv. Laravel Echo + Pusher)</p>
</li><li>
<p class="p1">Admin-dashboard</p>
</li><li>
<p class="p1">Notificatiesysteem</p>
</li><li>
<p class="p1">Automatische matching tussen student en bedrijf</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p2">Laat het me weten als je dit ook in aparte <span class="s2">.md</span> bestanden of een gestructureerde Wiki-pagina wil indelen.</p>

</body>
</html>Hier is de volledige versie van je tekst zonder emojis, opgeschoond en netjes gestructureerd in Markdown-stijl. Je kan dit zo in je GitHub wiki of README.md plakken.

⸻

studirect-api Wiki

Hieronder is een goede aanvulling op je studirect-api wiki. Ik splits het op in logische secties die je kan toevoegen per stuk. Deze structuur helpt om nieuwe developers snel op weg te helpen en het project overzichtelijk te houden.

⸻

Inhoudstafel
	1.	[Beschrijving](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#beschrijving)
	2.	[Technologieën](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#technologie%C3%ABn)
	3.	[Setup en installatie](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#setup-en-installatie)
	4.	[Authenticatie](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#authenticatie)
	5.	[API Routes](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#api-routes)
	6.	[Services](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#services)
	7.	[Database Modeloverzicht](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#database-modeloverzicht)
	8.	[Mailable templates](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#mailable-templates)
	9.	[Logging](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#logging)
	10.	[Seeder- en fakerdata](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#seeder--fakerdata)
	11.	[Toekomstige features](https://github.com/nasrlol/studirect-api/wiki/Home/_edit#toekomstige-features)

⸻

Beschrijving

Studirect API is de backend van een matchmakingplatform tussen studenten en bedrijven. Studenten kunnen speeddates plannen met bedrijven via een frontend (buiten deze repo), en dit wordt beheerd via deze Laravel API.

⸻

Technologieën
	•	Laravel 10 (PHP 8.2)
	•	MySQL / MariaDB
	•	Mail (SMTP via Postfix of externe provider)
	•	RESTful API
	•	Tinker & Artisan CLI
	•	Laravel Factories & Seeders
	•	Blade e-mail templates

⸻

Setup en installatie
	1.	Clone de repo:

git clone https://github.com/jouwrepo/studirect-api.git
cd studirect-api


	2.	Installeer afhankelijkheden:

composer install


	3.	Kopieer .env:

cp .env.example .env


	4.	Genereer app key:

php artisan key:generate


	5.	Setup database:

php artisan migrate --seed


	6.	Start de server:

php artisan serve



⸻

Authenticatie
	•	Authenticatie gebeurt voorlopig op basis van e-mail en wachtwoord.
	•	Er wordt gebruik gemaakt van Laravel Sanctum of JWT (vermeld wat van toepassing is).
	•	Bedrijven krijgen een verificatiemail bij registratie.
	•	Studenten worden handmatig geverifieerd of automatisch via mail (zie StudentVerification).

⸻

API Routes

Alle routes bevinden zich in routes/api.php. Belangrijke endpoints:
	•	/api/students
	•	/api/companies
	•	/api/appointments
	•	/api/conversations
	•	/api/messages
	•	/api/logs

Gebruik php artisan route:list voor het actuele overzicht.

⸻

Services

Services in App\Services bevatten herbruikbare logica zoals mailverzending (MailService), logging (LogService) en andere bedrijfsregels. Ze scheiden domeinlogica van controllers.

⸻

Database Modeloverzicht

Model	Belangrijkste attributen
Student	first_name, last_name, email, track
Company	name, email, plan_type, booth_location
Appointment	student_id, company_id, time_slot
Message	sender_id, receiver_id, content
AdminLog	admin_id, action, target_type, severity


⸻

Mailable templates

Alle e-mails worden gestuurd vanuit App\Mail:
	•	StudentVerification
	•	AppointmentConfirmation

Gebruik MailService om mails te versturen vanuit controllers.

⸻

Logging

Er is een AdminLog model voor audit logging. Bij acties zoals create/delete worden logs opgeslagen met target_type, target_id, severity, enz.

⸻

Seeder & Fakerdata

Seeders bevinden zich in database/seeders. Je kan fakerdata genereren voor:
	•	Studenten
	•	Bedrijven
	•	Afspraken
	•	Logs

Gebruik:

php artisan db:seed

⸻