<html>
<head>

</head>
<body>

<p class="p1">Here’s a cleaned-up and more professional version of your documentation. I’ve preserved the structure and content, only refining formatting, grammar, consistency, and clarity where needed.</p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h1><b>Studirect API – Routes &amp; Data Documentation</b></h1></span></p>
<p class="p3"><br></p>
<p class="p1"><i>This technical overview summarizes available API routes, required inputs, and return formats. For the most accurate and up-to-date information, refer directly to the controllers and models:</i><i></i></p>
<p class="p1">🔗 <a href="https://github.com/nasrlol/studirect-api/search?q=route">View route code on GitHub</a></p>
<p class="p2"><span class="s1"><hr></span></p>
<p class="p2"><span class="s1"><h2><b>General Notes</b></h2></span></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1"><span class="s1">All requests must use </span>Content-Type: application/json<span class="s1">.</span></p>
</li><li>
<p class="p1">All responses are in JSON format.</p>
</li><li>
<p class="p1"><span class="s1">404</span> responses follow the format:</p>
</li></ul></span></p>


<pre><code>{ &quot;message&quot;: &quot;... not found&quot; }</code></pre>


<p class="p1"><span class="s1"><ul><li>
<p class="p1"><br></p>
</li><li>
<p class="p1">Field names match those in the corresponding Eloquent models.</p>
</li><li>
<p class="p1">Rate limits:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1"><span class="s1">Most routes: </span><b>50 requests/min</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">/appointments</span><span class="s2">: </span><b>200 requests/min</b></p>
</li></ul></span></p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>Students</b></h2></span></p>



Method | Endpoint | Parameters | Returns
-- | -- | -- | --
GET | /students | — | List of students
POST | /students | JSON body (student) | Created student object
GET | /students/{id} | id (URL) | Student object
PUT | /students/{id} | id (URL), full JSON body | Updated student object
PATCH | /students/{id} | id (URL), partial body | Partially updated object
DELETE | /students/{id} | id (URL) | Deletion status message




<p class="p1"><span class="s1"><h3><b>POST<span class="Apple-converted-space"> </span></b></h3><h3><b>/messages/send</b></h3></span></p>
<p class="p2"><br></p>
<p class="p3"><b>Required fields:</b><b></b></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">sender_id<span class="s1">: int</span></p>
</li><li>
<p class="p1">sender_type<span class="s1">: string (e.g. </span>App\Models\Student<span class="s1">)</span></p>
</li><li>
<p class="p1">receiver_id<span class="s1">: int</span></p>
</li><li>
<p class="p1">receiver_type<span class="s1">: string</span></p>
</li><li>
<p class="p1"><span class="s1">content</span>: string</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p3"><b>Returns:</b></p>


<pre><code>{
  &quot;message&quot;: &quot;Bericht verzonden.&quot;,
  &quot;data&quot;: { ...message object... }
}</code></pre>


<p class="p1"><span class="s1"><h3><b>GET<span class="Apple-converted-space"> </span></b></h3><h3><b>/messages/conversation</b></h3></span></p>
<p class="p2"><br></p>
<p class="p3"><b>Required fields:</b><b></b></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">user1_id<span class="s1">, </span>user2_id<span class="s1">: int</span></p>
</li><li>
<p class="p1">user1_type<span class="s1">, </span>user2_type<span class="s1">: string</span></p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p3"><b>Returns:</b></p>


<pre><code>{ &quot;conversation&quot;: [ ...message objects... ] }</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p2"><i>For full route definitions, parameters, and validations, refer to the source:</i><i></i></p>
<p class="p2">🔗 <a href="https://github.com/nasrlol/studirect-api/search?q=route">Browse all route code</a></p>

</body>
</html>Here’s a cleaned-up and more professional version of your documentation. I’ve preserved the structure and content, only refining formatting, grammar, consistency, and clarity where needed.

⸻

Studirect API – Routes & Data Documentation

This technical overview summarizes available API routes, required inputs, and return formats. For the most accurate and up-to-date information, refer directly to the controllers and models:
🔗 [View route code on GitHub](https://github.com/nasrlol/studirect-api/search?q=route)

⸻

General Notes
	•	All requests must use Content-Type: application/json.
	•	All responses are in JSON format.
	•	404 responses follow the format:

{ "message": "... not found" }


	•	Field names match those in the corresponding Eloquent models.
	•	Rate limits:
	•	Most routes: 50 requests/min
	•	/appointments: 200 requests/min

⸻

Students

Method	Endpoint	Parameters	Returns
GET	/students	—	List of students
POST	/students	JSON body (student)	Created student object
GET	/students/{id}	id (URL)	Student object
PUT	/students/{id}	id (URL), full JSON body	Updated student object
PATCH	/students/{id}	id (URL), partial body	Partially updated object
DELETE	/students/{id}	id (URL)	Deletion status message

POST /students

Required fields:
	•	first_name: string
	•	last_name: string
	•	email: unique email
	•	password: string (min 8)
	•	study_direction: string
	•	graduation_track: string
Optional fields:
	•	interests: string (default: "Nog niet ingevuld")
	•	job_preferences: string (default: "Nog niet ingevuld")
	•	cv: string
	•	profile_complete: boolean (default: false)

Returns:

{
  "data": { ...student object... },
  "message": "Student created successfully"
}


⸻

Companies

Method	Endpoint	Parameters	Returns
GET	/companies	—	List of companies
POST	/companies	JSON body (company)	Created company object
GET	/companies/{id}	id (URL)	Company object
PUT	/companies/{id}	id (URL), full body	Updated company object
PATCH	/companies/{id}	id (URL), partial body	Partially updated object
DELETE	/companies/{id}	id (URL)	Deletion status message

POST /companies

Required fields:
	•	name, email (unique), password (min 8), plan_type, booth_location
Optional fields:
	•	description, job_types, job_domain, photo, speeddate_duration, company_description, job_requirements, job_description

Returns:

{
  "data": { ...company object... },
  "message": "Company created successfully"
}


⸻

Appointments

Method	Endpoint	Parameters	Returns
GET	/appointments	—	List of appointments
POST	/appointments	JSON body (appointment)	Created appointment object
GET	/appointments/{id}	id (URL)	Appointment object
PUT	/appointments/{id}	id, full body	Updated appointment
DELETE	/appointments/{id}	id	Deletion status message

POST /appointments

Required fields:
	•	student_id: int, must exist
	•	company_id: int, must exist
	•	time_slot: string

Returns:

{
  "data": { ...appointment object... },
  "message": "Appointment created successfully"
}


⸻

Connections

Method	Endpoint	Parameters	Returns
GET	/connections	—	List of connections
POST	/connections	JSON body	Created connection
GET	/connections/{id}	id	Connection object
PATCH	/connections/{id}	JSON body	Updated connection
DELETE	/connections/{id}	id	Deletion status message

POST /connections

Required fields:
	•	student_id, company_id: int, must exist
	•	status: boolean

Returns:

{
  "data": { ...connection object... },
  "message": "Connection succesvol aangemaakt"
}


⸻

Admin Logs

Method	Endpoint	Parameters	Returns
GET	/admin/logs	—	List of logs

Returns:

{
  "data": [
    {
      "actor": "...",
      "action": "...",
      "target_type": "...",
      "severity": "...",
      ...
    }
  ]
}


⸻

Messages

Method	Endpoint	Parameters	Returns
POST	/messages/send	JSON body (message)	Send confirmation & object
GET	/messages/conversation	Query/body params	Messages between 2 users

POST /messages/send

Required fields:
	•	sender_id: int
	•	sender_type: string (e.g. App\Models\Student)
	•	receiver_id: int
	•	receiver_type: string
	•	content: string

Returns:

{
  "message": "Bericht verzonden.",
  "data": { ...message object... }
}

GET /messages/conversation

Required fields:
	•	user1_id, user2_id: int
	•	user1_type, user2_type: string

Returns:

{ "conversation": [ ...message objects... ] }


⸻

For full route definitions, parameters, and validations, refer to the source:
🔗 [Browse all route code](https://github.com/nasrlol/studirect-api/search?q=route)