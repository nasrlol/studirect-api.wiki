1. First, make a login request to get the token:
// Example with fetch API

``` php 
const response = await fetch('/api/students/login', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    email: 'student@example.com',
    password: 'password123',
  }),
});

const data = await response.json();
const token = data.token;

```
2. Then use the token in subsequent requests:
``` php
const protectedResponse = await fetch('/api/protected-endpoint', {
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json',
  },
});

```