To configure **CORS (Cross-Origin Resource Sharing)** in Laravel (especially when using Sanctum or developing a frontend/backend separately), follow these steps carefully.

---

## ✅ 1. **Check `barryvdh/laravel-cors`**

Modern Laravel (7.x+) uses **built-in CORS support** via `fruitcake/laravel-cors`, no extra package is needed.

---

## ✅ 2. **Edit `config/cors.php`**

Open the CORS config:

```bash
config/cors.php
```

And configure the following:

```php
return [

    'paths' => [
        'api/*',
        'sanctum/csrf-cookie', // important for SPA
        'login',
        'logout',
    ],

    'allowed_methods' => ['*'], // or specify: ['GET', 'POST', 'PUT', 'DELETE']

    'allowed_origins' => [
        'http://localhost:3000',       // your frontend app in dev
        'https://your-frontend.com',   // production domain
    ],

    'allowed_origins_patterns' => [],

    'allowed_headers' => ['*'],

    'exposed_headers' => [],

    'max_age' => 0,

    'supports_credentials' => true, // required for Sanctum (cookies)
];
```

---

## ✅ 3. **Ensure middleware is loaded**

The CORS middleware is automatically loaded in `app/Http/Kernel.php`:

```php
\Fruitcake\Cors\HandleCors::class,
```

You don’t need to add this manually — Laravel does it by default in the global middleware stack.

---

## ✅ 4. **Sanctum-specific: publish config and use correct driver**

If using Sanctum with SPA:

```bash
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
```

Then in `.env`:

```env
SESSION_DRIVER=cookie
SANCTUM_STATEFUL_DOMAINS=localhost:3000
```

And in `config/sanctum.php`:

```php
'stateful' => explode(',', env('SANCTUM_STATEFUL_DOMAINS', 'localhost:3000')),
```

---

## ✅ 5. **Frontend Axios setup (important)**

```js
axios.defaults.withCredentials = true;
axios.get('http://localhost:8000/sanctum/csrf-cookie'); // must be called before login
```

This ensures cookies are sent and read properly.

---

## ✅ 6. **Restart Laravel dev server**

CORS changes don’t require config caching, but restarting helps avoid weird issues:

```bash
php artisan serve
```

---

## 🧪 Test CORS

From a frontend (e.g. React/Vue running at `localhost:3000`):

```js
axios.get('http://localhost:8000/api/students', { withCredentials: true })
```

If CORS is working:

* You won’t get `CORS policy blocked...`
* Cookies are stored
* 200 or 401 responses are received as expected

---

Let me know if your frontend is on a different port, or if you want to use **Bearer token auth** instead of Sanctum cookie/session.
