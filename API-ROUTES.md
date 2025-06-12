###  Mail Routes

| Method | URI                       | Description                        |
|--------|---------------------------|------------------------------------|
| POST   | /mail/students/{id}       | Send verification email to student |
| POST   | /mail/companies/{id}      | Send password email to company     |

---

###  Student Routes

| Method | URI                   | Description           |
|--------|-----------------------|-----------------------|
| GET    | /students             | Get list of students  |
| POST   | /students             | Create a new student  |
| GET    | /students/{id}        | Get student by ID     |
| PUT    | /students/{id}        | Update student by ID  |
| DELETE | /students/{id}        | Delete student by ID  |

---

###  Company Routes

| Method | URI                    | Description            |
|--------|------------------------|------------------------|
| GET    | /companies             | Get list of companies  |
| POST   | /companies             | Create a new company   |
| GET    | /companies/{id}        | Get company by ID      |
| PUT    | /companies/{id}        | Update company by ID   |
| DELETE | /companies/{id}        | Delete company by ID   |

---

### Appointment Routes

| Method | URI                      | Description              |
|--------|--------------------------|--------------------------|
| GET    | /appointments            | Get list of appointments |
| POST   | /appointments            | Create a new appointment |
| GET    | /appointments/{id}       | Get appointment by ID    |
| PUT    | /appointments/{id}       | Update appointment by ID |
| DELETE | /appointments/{id}       | Delete appointment by ID |

---

###  Connection Routes

| Method | URI                      | Description                 |
|--------|--------------------------|-----------------------------|
| GET    | /connections             | Get list of connections     |
| POST   | /connections             | Create a new connection     |
| GET    | /connections/{id}        | Get connection by ID        |
| PATCH  | /connections/{id}        | Update connection time only |
| DELETE | /connections/{id}        | Delete connection by ID     |

---

### Admin Log Routes

| Method | URI             | Description     |
|--------|-----------------|-----------------|
| GET    | /admin/logs     | Get admin logs  |

---

###  Message Routes

| Method | URI                          | Description              |
|--------|------------------------------|--------------------------|
| POST   | /messages/send               | Send a message           |
| GET    | /messages/conversation       | Get conversation history |
