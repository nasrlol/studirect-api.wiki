<html><head></head><body><p>Thanks for sharing your migrations. You’re using <strong>separate tables for students, companies, and admins</strong>, so your login system is <strong>not based on a single users table</strong>. That means you need to determine the user <strong>type</strong> (Student, Company, Admin) at login and <strong>after authentication</strong>, especially for APIs.</p>
<hr>
<h3>Step-by-Step: Detect user type after login</h3>
<p>Assuming you're using <strong>Laravel Sanctum</strong> or a custom token system and users log in through a <strong>shared login route</strong>, here's how to handle it properly:</p>
<hr>
<h2>1. Define guards &amp; providers per user type in <code>config/auth.php</code></h2>
<pre><code class="language-php">'guards' =&gt; [
    'student' =&gt; [
        'driver' =&gt; 'session',
        'provider' =&gt; 'students',
    ],
    'company' =&gt; [
        'driver' =&gt; 'session',
        'provider' =&gt; 'companies',
    ],
    'admin' =&gt; [
        'driver' =&gt; 'session',
        'provider' =&gt; 'admins',
    ],
],

'providers' =&gt; [
    'students' =&gt; [
        'driver' =&gt; 'eloquent',
        'model' =&gt; App\Models\Student::class,
    ],
    'companies' =&gt; [
        'driver' =&gt; 'eloquent',
        'model' =&gt; App\Models\Company::class,
    ],
    'admins' =&gt; [
        'driver' =&gt; 'eloquent',
        'model' =&gt; App\Models\Admin::class,
    ],
],
</code></pre>
<hr>
<h2>2. Create a login controller that tries each user type</h2>
<p>This is typically done in one endpoint like <code>/api/login</code>:</p>
<pre><code class="language-php">public function login(Request $request)
{
    $credentials = $request-&gt;only('email', 'password');

    $userTypes = [
        'student' =&gt; \App\Models\Student::class,
        'company' =&gt; \App\Models\Company::class,
        'admin'   =&gt; \App\Models\Admin::class,
    ];

    foreach ($userTypes as $type =&gt; $model) {
        $user = $model::where('email', $credentials['email'])-&gt;first();

        if ($user &amp;&amp; Hash::check($credentials['password'], $user-&gt;password)) {
            $token = $user-&gt;createToken("{$type}-token")-&gt;plainTextToken;

            return response()-&gt;json([
                'access_token' =&gt; $token,
                'token_type' =&gt; 'Bearer',
                'user_type' =&gt; $type,
                'user' =&gt; $user
            ]);
        }
    }

    return response()-&gt;json(['message' =&gt; 'Invalid credentials'], 401);
}
</code></pre>
<hr>
<h2>✅ 3. After login: detect user type via <code>instanceof</code></h2>
<p>When handling an authenticated request (e.g. from a token):</p>
<pre><code class="language-php">$user = $request-&gt;user(); // Sanctum resolves this

if ($user instanceof \App\Models\Student) {
    // it's a student
} elseif ($user instanceof \App\Models\Company) {
    // it's a company
} elseif ($user instanceof \App\Models\Admin) {
    // it's an admin
}
</code></pre>
<p>You can also dynamically check with:</p>
<pre><code class="language-php">$type = class_basename($user); // returns 'Student', 'Company', or 'Admin'
</code></pre>
<hr>
<h3>Optional helper (in a trait):</h3>
<pre><code class="language-php">public function getUserType(): string
{
    return class_basename($this);
}
</code></pre>
<p>Then just do:</p>
<pre><code class="language-php">$user-&gt;getUserType(); // "Student" etc.
</code></pre>
<hr>
<h2>✅ Summary</h2>

Action | Recommended Solution
-- | --
Multiple user types | Yes — you use separate tables
Detect type on login | Try authenticating against all 3 models
Detect type after login | Use instanceof or class_basename($user)
Authentication system | Laravel Sanctum or multi-guard session login
Token-based login (API) | Prefer Laravel Sanctum with polymorphic tokens


<p>Let me know if you're using Sanctum or sessions for auth, then I can tailor it even further.</p></body></html><html><head></head><body><p>Thanks for sharing your migrations. You’re using <strong>separate tables for students, companies, and admins</strong>, so your login system is <strong>not based on a single users table</strong>. That means you need to determine the user <strong>type</strong> (Student, Company, Admin) at login and <strong>after authentication</strong>, especially for APIs.</p>
<hr>
<h3>Step-by-Step: Detect user type after login</h3>
<p>Assuming you're using <strong>Laravel Sanctum</strong> or a custom token system and users log in through a <strong>shared login route</strong>, here's how to handle it properly:</p>
<hr>
<h2>1. Define guards &amp; providers per user type in <code>config/auth.php</code></h2>
<pre><code class="language-php">'guards' =&gt; [
    'student' =&gt; [
        'driver' =&gt; 'session',
        'provider' =&gt; 'students',
    ],
    'company' =&gt; [
        'driver' =&gt; 'session',
        'provider' =&gt; 'companies',
    ],
    'admin' =&gt; [
        'driver' =&gt; 'session',
        'provider' =&gt; 'admins',
    ],
],

'providers' =&gt; [
    'students' =&gt; [
        'driver' =&gt; 'eloquent',
        'model' =&gt; App\Models\Student::class,
    ],
    'companies' =&gt; [
        'driver' =&gt; 'eloquent',
        'model' =&gt; App\Models\Company::class,
    ],
    'admins' =&gt; [
        'driver' =&gt; 'eloquent',
        'model' =&gt; App\Models\Admin::class,
    ],
],
</code></pre>
<hr>
<h2>2. Create a login controller that tries each user type</h2>
<p>This is typically done in one endpoint like <code>/api/login</code>:</p>
<pre><code class="language-php">public function login(Request $request)
{
    $credentials = $request-&gt;only('email', 'password');

    $userTypes = [
        'student' =&gt; \App\Models\Student::class,
        'company' =&gt; \App\Models\Company::class,
        'admin'   =&gt; \App\Models\Admin::class,
    ];

    foreach ($userTypes as $type =&gt; $model) {
        $user = $model::where('email', $credentials['email'])-&gt;first();

        if ($user &amp;&amp; Hash::check($credentials['password'], $user-&gt;password)) {
            $token = $user-&gt;createToken("{$type}-token")-&gt;plainTextToken;

            return response()-&gt;json([
                'access_token' =&gt; $token,
                'token_type' =&gt; 'Bearer',
                'user_type' =&gt; $type,
                'user' =&gt; $user
            ]);
        }
    }

    return response()-&gt;json(['message' =&gt; 'Invalid credentials'], 401);
}
</code></pre>
<hr>
<h2>3. After login: detect user type via <code>instanceof</code></h2>
<p>When handling an authenticated request (e.g. from a token):</p>
<pre><code class="language-php">$user = $request-&gt;user(); // Sanctum resolves this

if ($user instanceof \App\Models\Student) {
    // it's a student
} elseif ($user instanceof \App\Models\Company) {
    // it's a company
} elseif ($user instanceof \App\Models\Admin) {
    // it's an admin
}
</code></pre>
<p>You can also dynamically check with:</p>
<pre><code class="language-php">$type = class_basename($user); // returns 'Student', 'Company', or 'Admin'
</code></pre>
<hr>
<h3>Optional helper (in a trait):</h3>
<pre><code class="language-php">public function getUserType(): string
{
    return class_basename($this);
}
</code></pre>
<p>Then just do:</p>
<pre><code class="language-php">$user-&gt;getUserType(); // "Student" etc.
</code></pre>
<hr>
<h2>Summary</h2>

Action | Recommended Solution
-- | --
Multiple user types | Yes — you use separate tables
Detect type on login | Try authenticating against all 3 models
Detect type after login | Use instanceof or class_basename($user)
Authentication system | Laravel Sanctum or multi-guard session login
Token-based login (API) | Prefer Laravel Sanctum with polymorphic tokens


<p>Let me know if you're using Sanctum or sessions for auth, then I can tailor it even further.</p></body></html><html><head></head><body><p>Thanks for sharing your migrations. You’re using <strong>separate tables for students, companies, and admins</strong>, so your login system is <strong>not based on a single users table</strong>. That means you need to determine the user <strong>type</strong> (Student, Company, Admin) at login and <strong>after authentication</strong>, especially for APIs.</p>
<hr>
<h3>✅ Step-by-Step: Detect user type after login</h3>
<p>Assuming you're using <strong>Laravel Sanctum</strong> or a custom token system and users log in through a <strong>shared login route</strong>, here's how to handle it properly:</p>
<hr>
<h2>✅ 1. Define guards &amp; providers per user type in <code>config/auth.php</code></h2>
<pre><code class="language-php">'guards' =&gt; [
    'student' =&gt; [
        'driver' =&gt; 'session',
        'provider' =&gt; 'students',
    ],
    'company' =&gt; [
        'driver' =&gt; 'session',
        'provider' =&gt; 'companies',
    ],
    'admin' =&gt; [
        'driver' =&gt; 'session',
        'provider' =&gt; 'admins',
    ],
],

'providers' =&gt; [
    'students' =&gt; [
        'driver' =&gt; 'eloquent',
        'model' =&gt; App\Models\Student::class,
    ],
    'companies' =&gt; [
        'driver' =&gt; 'eloquent',
        'model' =&gt; App\Models\Company::class,
    ],
    'admins' =&gt; [
        'driver' =&gt; 'eloquent',
        'model' =&gt; App\Models\Admin::class,
    ],
],
</code></pre>
<hr>
<h2>2. Create a login controller that tries each user type</h2>
<p>This is typically done in one endpoint like <code>/api/login</code>:</p>
<pre><code class="language-php">public function login(Request $request)
{
    $credentials = $request-&gt;only('email', 'password');

    $userTypes = [
        'student' =&gt; \App\Models\Student::class,
        'company' =&gt; \App\Models\Company::class,
        'admin'   =&gt; \App\Models\Admin::class,
    ];

    foreach ($userTypes as $type =&gt; $model) {
        $user = $model::where('email', $credentials['email'])-&gt;first();

        if ($user &amp;&amp; Hash::check($credentials['password'], $user-&gt;password)) {
            $token = $user-&gt;createToken("{$type}-token")-&gt;plainTextToken;

            return response()-&gt;json([
                'access_token' =&gt; $token,
                'token_type' =&gt; 'Bearer',
                'user_type' =&gt; $type,
                'user' =&gt; $user
            ]);
        }
    }

    return response()-&gt;json(['message' =&gt; 'Invalid credentials'], 401);
}
</code></pre>
<hr>
<h2>3. After login: detect user type via <code>instanceof</code></h2>
<p>When handling an authenticated request (e.g. from a token):</p>
<pre><code class="language-php">$user = $request-&gt;user(); // Sanctum resolves this

if ($user instanceof \App\Models\Student) {
    // it's a student
} elseif ($user instanceof \App\Models\Company) {
    // it's a company
} elseif ($user instanceof \App\Models\Admin) {
    // it's an admin
}
</code></pre>
<p>You can also dynamically check with:</p>
<pre><code class="language-php">$type = class_basename($user); // returns 'Student', 'Company', or 'Admin'
</code></pre>
<hr>
<h3>Optional helper (in a trait):</h3>
<pre><code class="language-php">public function getUserType(): string
{
    return class_basename($this);
}
</code></pre>
<p>Then just do:</p>
<pre><code class="language-php">$user-&gt;getUserType(); // "Student" etc.
</code></pre>
<hr>
<h2>Summary</h2>

Action | Recommended Solution
-- | --
Multiple user types | Yes — you use separate tables
Detect type on login | Try authenticating against all 3 models
Detect type after login | Use instanceof or class_basename($user)
Authentication system | Laravel Sanctum or multi-guard session login
Token-based login (API) | Prefer Laravel Sanctum with polymorphic tokens


<p>Let me know if you're using Sanctum or sessions for auth, then I can tailor it even further.</p></body></html><html><head></head><body><p>Thanks for sharing your migrations. You’re using <strong>separate tables for students, companies, and admins</strong>, so your login system is <strong>not based on a single users table</strong>. That means you need to determine the user <strong>type</strong> (Student, Company, Admin) at login and <strong>after authentication</strong>, especially for APIs.</p>
<hr>
<h3>Step-by-Step: Detect user type after login</h3>
<p>Assuming you're using <strong>Laravel Sanctum</strong> or a custom token system and users log in through a <strong>shared login route</strong>, here's how to handle it properly:</p>
<hr>
<h2>1. Define guards &amp; providers per user type in <code>config/auth.php</code></h2>
<pre><code class="language-php">'guards' =&gt; [
    'student' =&gt; [
        'driver' =&gt; 'session',
        'provider' =&gt; 'students',
    ],
    'company' =&gt; [
        'driver' =&gt; 'session',
        'provider' =&gt; 'companies',
    ],
    'admin' =&gt; [
        'driver' =&gt; 'session',
        'provider' =&gt; 'admins',
    ],
],

'providers' =&gt; [
    'students' =&gt; [
        'driver' =&gt; 'eloquent',
        'model' =&gt; App\Models\Student::class,
    ],
    'companies' =&gt; [
        'driver' =&gt; 'eloquent',
        'model' =&gt; App\Models\Company::class,
    ],
    'admins' =&gt; [
        'driver' =&gt; 'eloquent',
        'model' =&gt; App\Models\Admin::class,
    ],
],
</code></pre>
<hr>
<h2>2. Create a login controller that tries each user type</h2>
<p>This is typically done in one endpoint like <code>/api/login</code>:</p>
<pre><code class="language-php">public function login(Request $request)
{
    $credentials = $request-&gt;only('email', 'password');

    $userTypes = [
        'student' =&gt; \App\Models\Student::class,
        'company' =&gt; \App\Models\Company::class,
        'admin'   =&gt; \App\Models\Admin::class,
    ];

    foreach ($userTypes as $type =&gt; $model) {
        $user = $model::where('email', $credentials['email'])-&gt;first();

        if ($user &amp;&amp; Hash::check($credentials['password'], $user-&gt;password)) {
            $token = $user-&gt;createToken("{$type}-token")-&gt;plainTextToken;

            return response()-&gt;json([
                'access_token' =&gt; $token,
                'token_type' =&gt; 'Bearer',
                'user_type' =&gt; $type,
                'user' =&gt; $user
            ]);
        }
    }

    return response()-&gt;json(['message' =&gt; 'Invalid credentials'], 401);
}
</code></pre>
<hr>
<h2>3. After login: detect user type via <code>instanceof</code></h2>
<p>When handling an authenticated request (e.g. from a token):</p>
<pre><code class="language-php">$user = $request-&gt;user(); // Sanctum resolves this

if ($user instanceof \App\Models\Student) {
    // it's a student
} elseif ($user instanceof \App\Models\Company) {
    // it's a company
} elseif ($user instanceof \App\Models\Admin) {
    // it's an admin
}
</code></pre>
<p>You can also dynamically check with:</p>
<pre><code class="language-php">$type = class_basename($user); // returns 'Student', 'Company', or 'Admin'
</code></pre>
<hr>
<h3>Optional helper (in a trait):</h3>
<pre><code class="language-php">public function getUserType(): string
{
    return class_basename($this);
}
</code></pre>
<p>Then just do:</p>
<pre><code class="language-php">$user-&gt;getUserType(); // "Student" etc.
</code></pre>
<hr>

Action | Recommended Solution
-- | --
Multiple user types | Yes — you use separate tables
Detect type on login | Try authenticating against all 3 models
Detect type after login | Use instanceof or class_basename($user)
Authentication system | Laravel Sanctum or multi-guard session login
Token-based login (API) | Prefer Laravel Sanctum with polymorphic tokens


<p>Let me know if you're using Sanctum or sessions for auth, then I can tailor it even further.</p></body></html>