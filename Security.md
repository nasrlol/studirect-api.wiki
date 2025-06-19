Hier is een opgeschoonde en uitgebreide versie van jouw Laravel security-notities in Markdown-formaat, met verduidelijkingen en extra tips:

---

# Laravel Security Checklist

## 1. Dependencies beveiligen

Gebruik audit-tools om gekende kwetsbaarheden in je afhankelijkheden (packages) op te sporen:

```bash
# Voor Node.js dependencies
npm audit

# Voor PHP dependencies
composer audit
```

> **Tip:** Automatiseer deze in je CI/CD pipeline en overweeg tools zoals [[Snyk](https://snyk.io/)](https://snyk.io/) of [[Dependabot](https://docs.github.com/en/code-security/dependabot)](https://docs.github.com/en/code-security/dependabot) voor automatisch patchen.

---

## 2. HTTPS forceren

Forceer veilige verbindingen via HTTPS in de `AppServiceProvider`:

```php
use Illuminate\Support\Facades\URL;

public function boot()
{
    if (app()->environment('production')) {
        URL::forceScheme('https');
    }
}
```

> **Tip:** Combineer dit met HSTS headers en zorg dat je SSL-certificaten altijd up-to-date zijn (bv. met Let's Encrypt).

---

## 3. Veilige authenticatie

* Gebruik Laravel Sanctum of Laravel Passport voor API-authenticatie.
* Implementeer **login throttling** om brute-force aanvallen te beperken:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('login', function (Request $request) {
    return Limit::perMinute(5)->by($request->ip());
});
```

> **Let op:** Te agressieve throttling kan gebruikers frustreren. Bied eventueel een captcha aan na X pogingen.

---

## 4. Inputvalidatie & -sanitizatie

Gebruik Laravel Form Request classes of `request()->validate()` om alle input te valideren:

```php
$request->validate([
    'name' => 'required|string|max:255',
    'email' => 'required|email',
]);
```

> **Tip:** Vermijd blindelings `request()->all()` te gebruiken. Valideer én filter enkel de nodige velden.

---

## 5. Cross-Site Scripting (XSS) voorkomen

* Gebruik Blade's automatische escaping via `{{ $data }}`.
* Gebruik `@vite`, `@section`, `@yield`, etc. met zorg als je JavaScript inline injecteert.
* Wees voorzichtig met `@php`-blokken of `!! !!`.

> **Tip:** Als je toch HTML wil renderen (zoals vanuit een CMS), gebruik dan `strip_tags()`, `htmlspecialchars()`, of een whitelist.

---

## 6. CSRF-aanvallen voorkomen

* Voeg `@csrf` toe in al je HTML-forms:

```blade
<form method="POST" action="/example">
    @csrf
</form>
```

* Voor SPA’s of externe clients: zorg dat het CSRF-token correct meegegeven wordt via headers.

---

## 7. Routes & controllers beschermen

Gebruik middleware en policies om routes af te schermen op basis van authenticatie, rollen of permissies:

```php
Route::middleware(['auth', 'role:admin'])->group(function () {
    Route::get('/admin', [AdminController::class, 'index']);
});
```

> **Tip:** Overweeg Laravel Gates/Policies voor fijnmazige controle op model-niveau.

---

## 8. SQL-injectie vermijden via Eloquent

Gebruik Eloquent ORM of query builder in plaats van ruwe SQL:

**Veilig:**

```php
User::where('email', $email)->first();
```

**Onveilig:**

```php
DB::select("SELECT * FROM users WHERE email = '$email'");
```

> **Extra:** Gebruik `->where()` met bound parameters en `filter()` om dynamisch veilig te filteren.

---

## 9. Gevoelige data encrypteren

* Versleutel gevoelige gebruikersdata met Laravel's encryptie API:

```php
use Illuminate\Support\Facades\Crypt;

$encrypted = Crypt::encryptString('gevoelige data');
$decrypted = Crypt::decryptString($encrypted);
```

* Gebruik `.env` waarden voor gevoelige settings (zoals API-sleutels) en **nooit** hardcoded credentials.

> **Let op:** Encryptie ≠ hashing. Gebruik `Hash::make()` voor wachtwoorden.

---

## 10. Debug-modus uitschakelen in productie

Zet in `.env`:

```
APP_DEBUG=false
```

> **Waarom:** Debug-modus kan stacktraces, variabelen en configuraties tonen aan eindgebruikers.

---

## 11. Gebruik `request()->safe()` of expliciete velden

Vermijd:

```php
$data = $request->all();
```

Gebruik liever:

```php
$data = $request->only(['name', 'email']);
```

> **Waarom:** `all()` haalt alles op, inclusief onveilige of ongewenste data. Dit opent de deur voor Mass Assignment.

---

## Bonus Tips

* **Content Security Policy (CSP):** Voeg CSP headers toe om inline scripts te beperken.
* **Permissions Policy:** Beperk toegang tot camera, geolocatie, etc. met `Permissions-Policy` header.
* **Audit Logging:** Log acties van gebruikers (bv. logins, deletes) voor forensische doeleinden.
* **Security Headers Middleware:** Implementeer een eigen middleware om HTTP headers toe te voegen (zoals `X-Frame-Options`, `Referrer-Policy`, enz.).

```php
$response->headers->set('X-Frame-Options', 'DENY');
```

---

## Bronnen

* [[Laravel Security Guide – Laravel Docs](https://laravel.com/docs/security)](https://laravel.com/docs/security)
* [[OWASP Laravel Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Laravel_Cheat_Sheet.html)](https://cheatsheetseries.owasp.org/cheatsheets/Laravel_Cheat_Sheet.html)
* [[SaaSykit Laravel Security Tips](https://saasykit.com/blog/12-top-security-best-practices-for-your-laravel-application)](https://saasykit.com/blog/12-top-security-best-practices-for-your-laravel-application)
* [[Laravel Gates & Policies](https://laravel.com/docs/authorization#gates)](https://laravel.com/docs/authorization#gates)
* chatgpt