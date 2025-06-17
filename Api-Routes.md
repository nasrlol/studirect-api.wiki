# Studirect API — Updated Routes & Data Documentation

_This is a technical overview auto-generated from the actual codebase (routes/api.php and controllers).  
For full accuracy, always review the actual [route code](https://github.com/nasrlol/studirect-api/blob/main/source/routes/api.php) and controllers in `/app/Http/Controllers/Api/`._

---

## Students

### GET `/students`
- **Returns:** All students  
  ```json
  { "data": [ ...student objects... ] }
  ```
- **Rate limit:** 300/min

### POST `/students`
- **Required JSON fields:**
  - `first_name` (string, required)
  - `last_name` (string, required)
  - `email` (string, required, unique)
  - `password` (string, required, min 8)
  - `study_direction` (string, required)
  - `graduation_track` (string, required)
  - `interests` (string, optional, default: "Nog niet ingevuld")
  - `job_preferences` (string, optional, default: "Nog niet ingevuld")
  - `cv` (string, optional)
  - `profile_complete` (boolean, optional, default: false)
- **Returns:**
  ```json
  { "data": { ...student object... }, "message": "Student created successfully" }
  ```
- **Rate limit:** 300/min

### GET `/students/{id}`
- **Returns:** Single student or 404  
  ```json
  { "data": { ...student object... } }
  ```

### PUT `/students/{id}`
- **Required:** All fields as in POST
- **Returns:** Updated student

### PATCH `/students/{id}`
- **Partial update:** Only fields to update
- **Returns:** Updated student

### DELETE `/students/{id}`
- **Returns:**  
  ```json
  { "message": "Student deleted successfully" }
  ```
  404 if not found

### GET `/students/{id}/verify`
- Email verification endpoint (signed URL required)
- **Returns:** No content or redirect (for email verification)

---

## Companies

### GET `/companies`
- **Returns:**  
  ```json
  { "data": [ ...company objects... ] }
  ```
- **Rate limit:** 300/min

### POST `/companies`
- **Required JSON fields:**
  - `name` (string, required)
  - `email` (string, required, unique)
  - `password` (string, required, min 8)
  - `plan_type` (string, required)
  - `booth_location` (string, required)
  - Optional fields (filled with defaults if missing):  
    `description`, `job_types`, `job_domain`, `photo`, `speeddate_duration`, `company_description`, `job_requirements`, `job_description`
- **Returns:**
  ```json
  { "data": { ...company object... }, "message": "Company created successfully" }
  ```

### GET `/companies/{id}`
- **Returns:** Company object or  
  ```json
  { "message": "Company not found" }
  ```

### PUT `/companies/{id}`
- **Required:** All fields as in POST
- **Returns:** Updated company

### PATCH `/companies/{id}`
- **Partial update:** Only fields to update
- **Returns:** Updated company

### DELETE `/companies/{id}`
- **Returns:**  
  ```json
  { "message": "Company deleted successfully" }
  ```

---

## Appointments

### GET `/appointments`
- **Returns:**  
  ```json
  { "data": [ ...appointment objects... ] }
  ```
- **Rate limit:** 500/min

### POST `/appointments`
- **Required JSON fields:**
  - `student_id` (int, required, must exist)
  - `company_id` (int, required, must exist)
  - `time_slot` (string, required)
- **Returns:**
  ```json
  { "data": { ...appointment object... }, "message": "Appointment created successfully" }
  ```

### GET `/appointments/{id}`
- **Returns:** Appointment object or 404  
  ```json
  { "data": { ...appointment object... } }
  ```

### PUT `/appointments/{id}`
- **Required JSON fields:**
  - `time_slot` (string, required)
- **Returns:**  
  ```json
  { "data": { ...appointment object... }, "message": "Appointment updated successfully" }
  ```

### DELETE `/appointments/{id}`
- **Returns:**  
  ```json
  { "message": "Appointment deleted successfully" }
  ```

---

## Connections

### GET `/connections`
- **Returns:**  
  ```json
  { "data": [ ...connection objects... ] }
  ```
- **Rate limit:** 500/min

### POST `/connections`
- **Required JSON fields:**
  - `student_id` (int, required, must exist)
  - `company_id` (int, required, must exist)
  - `status` (boolean, required)
- **Returns:**  
  ```json
  { "data": { ...connection object... }, "message": "Connection created" }
  ```

### GET `/connections/{id}`
- **Returns:**  
  ```json
  { "data": { ...connection object... } }
  ```

### PATCH `/connections/{id}`
- **Required JSON fields:**
  - `student_id` (int, required)
  - `company_id` (int, required)
  - `status` (boolean, required)
- **Returns:**  
  ```json
  { "data": { ...connection object... }, "message": "Connection updated" }
  ```

### DELETE `/connections/{id}`
- **Returns:**  
  ```json
  { "message": "Connection deleted" }
  ```

---

## Diplomas

### GET `/diplomas`
- **Returns:**  
  ```json
  { "data": [ ...diploma objects with student relation... ] }
  ```

### GET `/diplomas/{id}`
- **Returns:**  
  ```json
  { "data": { ...diploma object with student relation... } }
  ```

---

## Admin Logs

### GET `/admin/logs`
- **Returns:**  
  ```json
  { "data": [ ...log objects... ] }
  ```
  - Cursor pagination applied (15 per page)

### GET `/admin/logs/students/{id}`
- **Returns:** Logs for a student  
  ```json
  { "data": [ ...log objects... ] }
  ```

### GET `/admin/logs/companies/{id}`
- **Returns:** Logs for a company  
  ```json
  { "data": [ ...log objects... ] }
  ```

### GET `/admin/logs/admins/{id}`
- **Returns:** Logs for an admin  
  ```json
  { "data": [ ...log objects... ] }
  ```

---

## Messages

### POST `/messages/send`
- **Required JSON fields:**
  - `sender_id` (int, required)
  - `sender_type` (string, required, e.g., 'App\Models\Student' or 'App\Models\Company')
  - `receiver_id` (int, required)
  - `receiver_type` (string, required)
  - `content` (string, required)
- **Returns:**  
  ```json
  { "message": "Bericht verzonden.", "data": { ...message object... } }
  ```

### POST `/messages/conversation`
- **Required JSON fields:**
  - `user1_id` (int, required)
  - `user1_type` (string, required)
  - `user2_id` (int, required)
  - `user2_type` (string, required)
- **Returns:**  
  ```json
  { "conversation": [ ...message objects... ] }
  ```

---

## Authentication

### POST `/students/login`
### POST `/companies/login`
### POST `/admins/login`
- **Required JSON fields:**
  - `email` (string, required)
  - `password` (string, required)
- **Returns:**  
  ```json
  { "user": { ...user object... }, "token": "...", "user_type": "student|company|admin" }
  ```

### POST `/students/logout`
### POST `/companies/logout`
### POST `/admins/logout`
- **Protected:** Requires valid token (auth:sanctum)

---

## Throttling

- Most endpoints are rate-limited to 300 requests/minute (students, companies), 500/minute (appointments, connections).
- See above, or check `api.php` for route-specific throttling.

---

## Notes

- All POST/PUT/PATCH endpoints require a JSON body (`Content-Type: application/json`)
- All responses are in JSON.
- All endpoints return 404 with `{ "message": "... not found" }` if the resource does not exist.
- Returned object fields match model fields—see `/app/Models/`.

---

**For the latest details, always check:**  
- [api.php routes](https://github.com/nasrlol/studirect-api/blob/main/source/routes/api.php)  
- [Controllers](https://github.com/nasrlol/studirect-api/tree/main/source/app/Http/Controllers/Api)