# Studirect API – Routes & Data Documentation

_This is a technical overview, showing each API route, required input (POST/PUT/PATCH), and what is returned.  
For the most current details or missing fields, check the controllers and models directly: [See all route code](https://github.com/nasrlol/studirect-api/search?q=route)._

---

## Students

### GET `/students`
**Returns:**  
A list of all students.
```json
{
  "data": [
    {
      "id": ...,
      "first_name": "...",
      "last_name": "...",
      "email": "...",
      "study_direction": "...",
      "graduation_track": "...",
      "interests": "...",
      "job_preferences": "...",
      "cv": "...",
      "profile_complete": true|false,
      "created_at": "...",
      "updated_at": "..."
      // ... (see Student model)
    },
    ...
  ]
}
```

### POST `/students`
**Required JSON fields:**  
- `first_name`: string, required
- `last_name`: string, required
- `email`: string, required, unique
- `password`: string, required, min 8
- `study_direction`: string, required
- `graduation_track`: string, required
- `interests`: string, optional, default `"Nog niet ingevuld"`
- `job_preferences`: string, optional, default `"Nog niet ingevuld"`
- `cv`: string, optional
- `profile_complete`: boolean, optional, default `false`

**Returns:**  
```json
{
  "data": { ...student object... },
  "message": "Student created successfully"
}
```

### GET `/students/{id}`
**Returns:**  
```json
{ "data": { ...student object... } }
```
404 if not found.

### PUT/PATCH `/students/{id}`
- PUT requires all fields (same as POST)
- PATCH allows partial update

**Returns:**  
Updated student object and message.

### DELETE `/students/{id}`
**Returns:**  
```json
{ "message": "Student deleted successfully" }
```
404 if not found.


Example frontend usage:

    Fetch: GET /api/students
    Response contains 'next_cursor' (e.g., "eyJpZCI6MjB9")
    To get the next page, frontend requests: GET /api/students?cursor=eyJpZCI6MjB9



---

## Companies

### GET `/companies`
**Returns:**
```json
{ "data": [ ...company objects... ] }
```

### POST `/companies`
**Required JSON fields:**  
- `name`: string, required
- `email`: string, required, unique
- `password`: string, required, min 8
- `plan_type`: string, required
- `booth_location`: string, required
- `description`, `job_types`, `job_domain`, `photo`, `speeddate_duration`, `company_description`, `job_requirements`, `job_description`: all optional (see Company model)

**Returns:**
```json
{ "data": { ...company object... }, "message": "Company created successfully" }
```

### GET `/companies/{id}`
**Returns:**
```json
{ "data": { ...company object... } }
```
404 if not found.

### PUT/PATCH `/companies/{id}`
- PUT: all fields (see POST)
- PATCH: partial update

**Returns:**  
Updated company object and message.

### DELETE `/companies/{id}`
**Returns:**
```json
{ "message": "Company deleted successfully" }
```
404 if not found.


Example frontend usage:

    Fetch: GET /api/companies
    Response contains 'next_cursor' (e.g., "eyJpZCI6MjB9")
    To get the next page, frontend requests: GET /api/companies?cursor=eyJpZCI6MjB9




---

## Appointments

### GET `/appointments`
**Returns:**
```json
{ "data": [ ...appointment objects... ] }
```

### POST `/appointments`
**Required JSON fields:**  
- `student_id`: int, required, must exist
- `company_id`: int, required, must exist
- `time_slot`: string, required

**Returns:**
```json
{ "data": { ...appointment object... }, "message": "Appointment created successfully" }
```

### GET `/appointments/{id}`
**Returns:**
```json
{ "data": { ...appointment object... } }
```
404 if not found.

### PUT `/appointments/{id}`
**Required JSON fields:**  
- `time_slot`: string, required

**Returns:**
```json
{ "data": { ...appointment object... }, "message": "Appointment updated successfully" }
```

### DELETE `/appointments/{id}`
**Returns:**
```json
{ "message": "Appointment deleted successfully" }
```
404 if not found.

---

## Connections

### GET `/connections`
**Returns:**
```json
{ "data": [ ...connection objects... ] }
```

### POST `/connections`
**Required JSON fields:**  
- `student_id`: int, required, must exist
- `company_id`: int, required, must exist
- `status`: boolean, required

**Returns:**
```json
{ "data": { ...connection object... }, "message": "connection succesvol aangemaakt" }
```

### GET `/connections/{id}`
**Returns:**
```json
{ "data": { ...connection object... } }
```
404 if not found.

### PATCH `/connections/{id}`
**Required JSON fields:**  
- `student_id`: int, required
- `company_id`: int, required
- `status`: boolean, required

**Returns:**
```json
{ "data": { ...connection object... }, "message": "connection succesvol bijgewerkt" }
```
404 if not found.

### DELETE `/connections/{id}`
**Returns:**
```json
{ "message": "Connection deleted" }
```
404 if not found.

---

## Admin Logs

### GET `/admin/logs`
**Returns:**
```json
{ "data": [ { "actor": "...", "action": "...", "target_type": "...", "severity": "...", ... } ] }
```



Example frontend usage:

    Fetch: GET /api/logs
    Response contains 'next_cursor' (e.g., "eyJpZCI6MjB9")
    To get the next page, frontend requests: GET /api/logs?cursor=eyJpZCI6MjB9



---

## Messages

### POST `/messages/send`
**Required JSON fields:**  
- `sender_id`: int, required
- `sender_type`: string, required, e.g., 'App\Models\Student' or 'App\Models\Company'
- `receiver_id`: int, required
- `receiver_type`: string, required
- `content`: string, required

**Returns:**
```json
{ "message": "Bericht verzonden.", "data": { ...message object... } }
```

### GET `/messages/conversation`
**Required fields (query or body):**  
- `user1_id`: int, required
- `user1_type`: string, required
- `user2_id`: int, required
- `user2_type`: string, required

**Returns:**
```json
{ "conversation": [ ...message objects... ] }
```

---

## Throttling

- Most endpoints are rate-limited to 50 requests per minute, except appointments (200/min).

---

## Notes

- All POST/PUT/PATCH require a JSON body (`Content-Type: application/json`)
- All responses are in JSON.
- All endpoints return 404 with `{ "message": "... not found" }` if the resource does not exist.
- Fields in returned objects match the model fields in the codebase.

---

_For more: [Browse the controllers/models](https://github.com/nasrlol/studirect-api)_
