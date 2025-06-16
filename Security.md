### authenticatie

In summary, if your application will be accessed using a browser and you are building a monolithic Laravel application, your application will use Laravel's built-in authentication services.

Next, if your application offers an API that will be consumed by third parties, you will choose between [Passport](https://laravel.com/docs/11.x/passport) or [Sanctum](https://laravel.com/docs/11.x/sanctum) to provide API token authentication for your application. In general, Sanctum should be preferred when possible since it is a simple, complete solution for API authentication, SPA authentication, and mobile authentication, including support for "scopes" or "abilities".

---

If you are building a single-page application (SPA) that will be powered by a Laravel backend, you should use [Laravel Sanctum](https://laravel.com/docs/11.x/sanctum). When using Sanctum, you will either need to [manually implement your own backend authentication routes](https://laravel.com/docs/11.x/authentication#authenticating-users) or utilize [Laravel Fortify](https://laravel.com/docs/11.x/fortify) as a headless authentication backend service that provides routes and controllers for features such as registration, password reset, email verification, and more.

source: https://laravel.com/docs/11.x/authentication


### Login

https://medium.com/@abdelra7manabdullah/api-authentication-using-laravel-sanctum-v10-x-21dfe130cda