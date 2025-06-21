<html><head></head><body><p>Exactly. Now that your backend is secured and working with RBAC and Sanctum, here's what your <strong>frontend</strong> should do:</p>
<hr>
<h2>✅ 1. <strong>On login:</strong></h2>
<ul>
<li>
<p>Send the credentials (<code>email</code>, <code>password</code>) to your Laravel login route.</p>
</li>
<li>
<p>Store the returned <code>access_token</code> in <code>localStorage</code> or <code>sessionStorage</code> (or memory, depending on how secure you want it).</p>
</li>
</ul>
<pre><code class="language-ts">localStorage.setItem('token', 'Bearer YOUR_ACCESS_TOKEN_HERE');
</code></pre>
<hr>
<h2>✅ 2. <strong>For every API call:</strong></h2>
<ul>
<li>
<p>Add the <code>Authorization</code> header:</p>
</li>
</ul>
<pre><code class="language-ts">Authorization: Bearer YOUR_ACCESS_TOKEN_HERE
</code></pre>
<p>In <code>fetch</code> or <code>axios</code>:</p>
<pre><code class="language-ts">axios.get('/api/students', {
  headers: {
    Authorization: localStorage.getItem('token'),
  }
});
</code></pre>
<hr>
<h2>✅ 3. <strong>On route/url change (e.g. React Router):</strong></h2>
<ul>
<li>
<p>Check if the user has the correct role. You can do this <strong>in 3 ways</strong>:</p>
</li>
</ul>
<h3>Option A: Role is returned in login response</h3>
<p>If your login returns user info:</p>
<pre><code class="language-json">{
  "access_token": "...",
  "user": {
    "role": "admin"
  }
}
</code></pre>
<p>You store role:</p>
<pre><code class="language-ts">localStorage.setItem("role", response.data.user.role);
</code></pre>
<p>And guard routes:</p>
<pre><code class="language-ts">if (localStorage.getItem("role") !== "admin") {
  navigate("/unauthorized");
}
</code></pre>
<hr>
<h3>Option B: Decode role from token (if you're embedding roles in JWT manually — optional)</h3>
<hr>
<h3>Option C: Use <code>/api/me</code> endpoint</h3>
<p>You can create a backend route:</p>
<pre><code class="language-php">Route::middleware(['auth:sanctum'])-&gt;get('/me', function (Request $request) {
    return response()-&gt;json([
        'role' =&gt; $request-&gt;user()-&gt;role
    ]);
});
</code></pre>
<p>Call it on page load and cache the role.</p>
<hr>
<h2>✅ 4. <strong>Logout</strong></h2>
<ul>
<li>
<p>Clear the token and role:</p>
</li>
</ul>
<pre><code class="language-ts">localStorage.removeItem('token');
localStorage.removeItem('role');
</code></pre>
<hr>
<h2>Summary</h2>

Task | Frontend Responsibility
-- | --
Logging in | Send credentials, store token/role
Making requests | Add Authorization header
Navigating to pages | Check role before showing
Logging out | Remove token/role from storage


<p>Let me know if you're using React or something else, I can give you a quick setup with route guards and auth context.</p></body></html>