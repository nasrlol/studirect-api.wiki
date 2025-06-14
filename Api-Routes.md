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

> De POST /companies verstuurd een mail naar het bedrijf met hun voorgemaakt wachtwoord.

---

### Appointment Routes

| Method | URI                      | Description              |
|--------|--------------------------|--------------------------|
| GET    | '''/appointments'''      | Get list of appointments |
| POST   | '''/appointments'''      | Create a new appointment |
| GET    | '''/appointments/{id}''' | Get appointment by ID    |
| PUT    | '''/appointments/{id}''' | Update appointment by ID |
| DELETE | '''/appointments/{id}''' | Delete appointment by ID |


> Als er een appointment wordt gemaakt word er een mail verstuurd naar de student.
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


### Diploma Endpoints

| Method | Endpoint             | Description                          | Request Body Fields                                                                                   | Response         |
|--------|----------------------|--------------------------------------|--------------------------------------------------------------------------------------------------------|------------------|
| GET    | `/diplomas`          | Haalt alle diploma's op              | _None_                                                                                                 | List of diplomas |
| POST   | `/diplomas`          | Maakt een nieuw diploma aan          | `student_id` (int, required)  <br> `type` (string, required) <br> `name` (string, required)            | Created diploma  |
| GET    | `/diplomas/{id}`     | Haalt één specifiek diploma op       | _None_                                                                                                 | One diploma      |
| PUT    | `/diplomas/{id}`     | Werkt een diploma gedeeltelijk bij   | `type` (string, optional) <br> `name` (string, optional)                                               | Updated diploma  |
| DELETE | `/diplomas/{id}`     | Verwijdert een diploma               | _None_                                                                                                 | Success message  |

