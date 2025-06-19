RBAC of Rolebased authentication


<html><head></head><body><p>Let's go in-depth on <strong>Step 2: Role-Based Access Control (RBAC) and Gate/Policy Checks</strong> in Laravel.</p>
<hr>
<h1>✅ STEP 2 — RBAC &amp; Gate/Policy Checks in Laravel</h1>
<h2>🎯 Goal:</h2>
<p>Secure actions (like viewing, updating, or deleting resources) <strong>based on user roles and permissions</strong>, while keeping the logic clean, centralized, and testable.</p>
<hr>
<h2>🔍 2.1. <strong>Why use RBAC instead of manual checks everywhere?</strong></h2>
<h3>❌ Naive way (anti-pattern):</h3>
<p>You check roles manually in each controller:</p>
<pre><code class="language-php">if (auth()-&gt;user()-&gt;role !== 'admin') {
    abort(403);
}
</code></pre>
<p>This approach:</p>
<ul>
<li>
<p>Clutters controllers</p>
</li>
<li>
<p>Repeats logic</p>
</li>
<li>
<p>Makes it hard to test or change access rules globally</p>
</li>
</ul>
<h3>✅ Better: centralized RBAC using Laravel's <strong>Gates</strong> and <strong>Policies</strong></h3>
<hr>
<h2>🧠 Key Concepts</h2>
<h3>1. <strong>RBAC</strong>: Assign roles (e.g., <code>admin</code>, <code>student</code>, <code>company</code>) to users and grant access to actions based on those roles.</h3>
<h3>2. <strong>Gates</strong>: Simple authorization checks that aren't model-specific.</h3>
<h3>3. <strong>Policies</strong>: Class-based logic to authorize actions on specific Eloquent models (<code>Student</code>, <code>Appointment</code>, <code>Company</code>, etc.).</h3>
<hr>
<h2>🧱 Step-by-Step Implementation</h2>
<hr>
<h3>🔹 <strong>1. Add Role Column (if needed)</strong></h3>
<p>In your <code>users</code>, <code>admins</code>, or <code>students</code> table, add a <code>role</code>:</p>
<pre><code class="language-bash">php artisan make:migration add_role_to_users_table
</code></pre>
<p>Migration:</p>
<pre><code class="language-php">Schema::table('users', function (Blueprint $table) {
    $table-&gt;string('role')-&gt;default('student');
});
</code></pre>
<p>Seed users with roles like: <code>'admin'</code>, <code>'student'</code>, <code>'company'</code>.</p>
<hr>
<h3>🔹 <strong>2. Define Authorization Logic</strong></h3>
<h4>🅰️ Option A: Gates (lightweight, logic-based)</h4>
<p><strong>Use when:</strong></p>
<ul>
<li>
<p>Access doesn't depend on a model (e.g., can view dashboard)</p>
</li>
</ul>
<pre><code class="language-php">// App\Providers\AuthServiceProvider
Gate::define('view-dashboard', fn(User $user) =&gt; $user-&gt;role === 'admin');
</code></pre>
<p>Usage:</p>
<pre><code class="language-php">if (Gate::denies('view-dashboard')) {
    abort(403);
}
</code></pre>
<h4>🅱️ Option B: Policies (resource-based, clean)</h4>
<p><strong>Use when:</strong></p>
<ul>
<li>
<p>Access relates to a model: appointments, students, companies</p>
</li>
</ul>
<hr>
<h3>🔹 <strong>3. Create a Policy</strong></h3>
<pre><code class="language-bash">php artisan make:policy AppointmentPolicy --model=Appointment
</code></pre>
<p>This creates:</p>
<pre><code class="language-php">class AppointmentPolicy
{
    public function view(User $user, Appointment $appointment): bool
    {
        // example: only admins and owner can view
        return $user-&gt;role === 'admin' || $appointment-&gt;student_id === $user-&gt;id;
    }

    public function delete(User $user, Appointment $appointment): bool
    {
        return $user-&gt;role === 'admin';
    }
}
</code></pre>
<hr>
<h3>🔹 <strong>4. Register the Policy</strong></h3>
<p>In <code>App\Providers\AuthServiceProvider.php</code>:</p>
<pre><code class="language-php">protected $policies = [
    Appointment::class =&gt; AppointmentPolicy::class,
];
</code></pre>
<hr>
<h3>🔹 <strong>5. Use <code>authorize()</code> or <code>Gate::allows()</code> in Controllers</strong></h3>
<pre><code class="language-php">public function show(Appointment $appointment)
{
    $this-&gt;authorize('view', $appointment);
    return response()-&gt;json($appointment);
}
</code></pre>
<p>Laravel will:</p>
<ul>
<li>
<p>Automatically load the logged-in user</p>
</li>
<li>
<p>Call the corresponding method in the policy (<code>view</code> in this case)</p>
</li>
</ul>
<hr>
<h3>🔹 <strong>6. Add <code>@can</code> or <code>@cannot</code> in Blade views</strong></h3>
<pre><code class="language-blade">@can('delete', $appointment)
    &lt;button&gt;Delete&lt;/button&gt;
@endcan
</code></pre>
<hr>
<h2>🧼 Best Practices Summary</h2>

Principle | Best Practice
-- | --
Keep logic out of controllers | Use policies for anything model-based
DRY (Don't Repeat Yourself) | Centralize logic in policies
Scalability | Define roles via constants/enums and group permissions
Testing | Test policy logic independently of controllers
Clean views | Use @can/@cannot in Blade templates for conditional UI
Strict fallback | Configure Laravel to deny access by default (Gate::before, Gate::after)
Custom Response | Override unauthorized() for custom messages or redirects


<hr>
<h2>🔐 Advanced Tip: Role + Permission system</h2>
<p>If you want fine-grained control:</p>
<ul>
<li>
<p>Use a library like <a href="https://github.com/spatie/laravel-permission">spatie/laravel-permission</a></p>
</li>
<li>
<p>Supports many-to-many permissions (<code>user-&gt;hasPermissionTo('edit posts')</code>)</p>
</li>
<li>
<p>Integrates with <code>@can</code> and policies</p>
</li>
</ul>
<hr>
<h2>🧪 Test Example</h2>
<p>You can write tests like:</p>
<pre><code class="language-php">public function test_student_cannot_delete_appointment()
{
    $user = User::factory()-&gt;create(['role' =&gt; 'student']);
    $appointment = Appointment::factory()-&gt;create();

    $response = $this-&gt;actingAs($user)-&gt;delete("/appointments/{$appointment-&gt;id}");
    $response-&gt;assertForbidden();
}
</code></pre>
<hr>
<h2>📌 TL;DR</h2>
<ul>
<li>
<p><strong>Use Gates</strong>: for global checks (non-model logic)</p>
</li>
<li>
<p><strong>Use Policies</strong>: for model-level access</p>
</li>
<li>
<p><strong>Avoid <code>if ($user-&gt;role === 'admin')</code> in controllers</strong></p>
</li>
<li>
<p>Centralize access control to keep your code clean, consistent, and maintainable</p>
</li>
</ul>
<p>Laat me weten als je ook een voorbeeld wil waarin je een <code>CompanyPolicy</code> of <code>StudentPolicy</code> uitschrijft met meerdere niveaus van permissies.</p></body></html>Let's go in-depth on **Step 2: Role-Based Access Control (RBAC) and Gate/Policy Checks** in Laravel.

---

# ✅ STEP 2 — RBAC & Gate/Policy Checks in Laravel

## 🎯 Goal:

Secure actions (like viewing, updating, or deleting resources) **based on user roles and permissions**, while keeping the logic clean, centralized, and testable.

---

## 🔍 2.1. **Why use RBAC instead of manual checks everywhere?**

### ❌ Naive way (anti-pattern):

You check roles manually in each controller:

```php
if (auth()->user()->role !== 'admin') {
    abort(403);
}
```

This approach:

* Clutters controllers
* Repeats logic
* Makes it hard to test or change access rules globally

### ✅ Better: centralized RBAC using Laravel's **Gates** and **Policies**

---

## 🧠 Key Concepts

### 1. **RBAC**: Assign roles (e.g., `admin`, `student`, `company`) to users and grant access to actions based on those roles.

### 2. **Gates**: Simple authorization checks that aren't model-specific.

### 3. **Policies**: Class-based logic to authorize actions on specific Eloquent models (`Student`, `Appointment`, `Company`, etc.).

---

## 🧱 Step-by-Step Implementation

---

### 🔹 **1. Add Role Column (if needed)**

In your `users`, `admins`, or `students` table, add a `role`:

```bash
php artisan make:migration add_role_to_users_table
```

Migration:

```php
Schema::table('users', function (Blueprint $table) {
    $table->string('role')->default('student');
});
```

Seed users with roles like: `'admin'`, `'student'`, `'company'`.

---

### 🔹 **2. Define Authorization Logic**

#### 🅰️ Option A: Gates (lightweight, logic-based)

**Use when:**

* Access doesn't depend on a model (e.g., can view dashboard)

```php
// App\Providers\AuthServiceProvider
Gate::define('view-dashboard', fn(User $user) => $user->role === 'admin');
```

Usage:

```php
if (Gate::denies('view-dashboard')) {
    abort(403);
}
```

#### 🅱️ Option B: Policies (resource-based, clean)

**Use when:**

* Access relates to a model: appointments, students, companies

---

### 🔹 **3. Create a Policy**

```bash
php artisan make:policy AppointmentPolicy --model=Appointment
```

This creates:

```php
class AppointmentPolicy
{
    public function view(User $user, Appointment $appointment): bool
    {
        // example: only admins and owner can view
        return $user->role === 'admin' || $appointment->student_id === $user->id;
    }

    public function delete(User $user, Appointment $appointment): bool
    {
        return $user->role === 'admin';
    }
}
```

---

### 🔹 **4. Register the Policy**

In `App\Providers\AuthServiceProvider.php`:

```php
protected $policies = [
    Appointment::class => AppointmentPolicy::class,
];
```

---

### 🔹 **5. Use `authorize()` or `Gate::allows()` in Controllers**

```php
public function show(Appointment $appointment)
{
    $this->authorize('view', $appointment);
    return response()->json($appointment);
}
```

Laravel will:

* Automatically load the logged-in user
* Call the corresponding method in the policy (`view` in this case)

---

### 🔹 **6. Add `@can` or `@cannot` in Blade views**

```blade
@can('delete', $appointment)
    <button>Delete</button>
@endcan
```

---

## 🧼 Best Practices Summary

| Principle                         | Best Practice                                                               |
| --------------------------------- | --------------------------------------------------------------------------- |
| **Keep logic out of controllers** | Use policies for anything model-based                                       |
| **DRY** (Don't Repeat Yourself)   | Centralize logic in policies                                                |
| **Scalability**                   | Define roles via constants/enums and group permissions                      |
| **Testing**                       | Test policy logic independently of controllers                              |
| **Clean views**                   | Use `@can`/`@cannot` in Blade templates for conditional UI                  |
| **Strict fallback**               | Configure Laravel to deny access by default (`Gate::before`, `Gate::after`) |
| **Custom Response**               | Override `unauthorized()` for custom messages or redirects                  |

---

## 🔐 Advanced Tip: Role + Permission system

If you want fine-grained control:

* Use a library like [[spatie/laravel-permission](https://github.com/spatie/laravel-permission)](https://github.com/spatie/laravel-permission)
* Supports many-to-many permissions (`user->hasPermissionTo('edit posts')`)
* Integrates with `@can` and policies

---

## 🧪 Test Example

You can write tests like:

```php
public function test_student_cannot_delete_appointment()
{
    $user = User::factory()->create(['role' => 'student']);
    $appointment = Appointment::factory()->create();

    $response = $this->actingAs($user)->delete("/appointments/{$appointment->id}");
    $response->assertForbidden();
}
```

---

## 📌 TL;DR

* **Use Gates**: for global checks (non-model logic)
* **Use Policies**: for model-level access
* **Avoid `if ($user->role === 'admin')` in controllers**
* Centralize access control to keep your code clean, consistent, and maintainable

Bron: chatgpt