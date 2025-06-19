<html><head></head><body><p>To allow the frontend to successfully interact with your <strong><code>auth:sanctum</code> protected appointment routes</strong>, they need to follow a specific flow to <strong>authenticate</strong> and <strong>send authorized requests</strong>. This depends on whether you’re using <strong>API tokens</strong> (for mobile or API clients) or <strong>SPA session-based auth</strong> (for web apps with cookies). I’ll give both flows.</p>
<hr>
<h2>🔐 Sanctum Frontend Requirements</h2>
<h3>🔧 Setup assumptions:</h3>
<ul>
<li>
<p>Sanctum is properly configured in Laravel</p>
</li>
<li>
<p>Sanctum middleware is applied to protected routes</p>
</li>
<li>
<p>The frontend is either a SPA (Vue, React, etc.) or a REST client (mobile/postman)</p>
</li>
</ul>
<hr>
<h2>✅ 1. If the frontend uses <strong>API tokens</strong> (most common for mobile or RESTful SPAs):</h2>
<h3>Step-by-step:</h3>
<h4>1. <strong>User logs in</strong> via <code>/login</code>, <code>/students/login</code>, etc.</h4>
<pre><code class="language-http">POST /students/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "secret"
}
</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "token": "abc123...",
  "user": {
    "id": 1,
    "name": "John"
  }
}
</code></pre>
<h4>2. <strong>Store the token</strong> securely (e.g., in memory, <code>localStorage</code>, or Vuex/Redux).</h4>
<pre><code class="language-js">localStorage.setItem('token', response.data.token)
</code></pre>
<h4>3. <strong>Send the token with all future requests</strong> to protected routes</h4>
<pre><code class="language-http">GET /appointments
Authorization: Bearer abc123...
</code></pre>
<p>In JavaScript:</p>
<pre><code class="language-js">axios.get('/appointments', {
  headers: {
    Authorization: `Bearer ${token}`
  }
});
</code></pre>
<hr>
<h2>✅ 2. If the frontend is a <strong>SPA using cookie-based auth</strong> (Laravel + Sanctum setup with CSRF)</h2>
<p>This method uses <strong>session cookies</strong> and requires CSRF protection.</p>
<h3>Steps:</h3>
<h4>1. <strong>Call Sanctum CSRF cookie endpoint first</strong></h4>
<pre><code class="language-js">await axios.get('/sanctum/csrf-cookie'); // sets the XSRF-TOKEN cookie
</code></pre>
<h4>2. <strong>Login using a <code>POST</code> to <code>/login</code></strong></h4>
<pre><code class="language-js">await axios.post('/login', {
  email: 'john@example.com',
  password: 'secret'
});
</code></pre>
<p>Laravel now issues a session-based cookie.</p>
<h4>3. <strong>Authenticated requests are now automatically sent with cookies</strong></h4>
<pre><code class="language-js">await axios.get('/appointments');
</code></pre>
<blockquote>
<p>Axios will automatically attach the <code>XSRF-TOKEN</code> and <code>laravel_session</code> cookies.</p>
</blockquote>
<hr>
<h2>🚧 What fails if the frontend does <em>not</em> do this correctly?</h2>
<ul>
<li>
<p>Calling <code>/appointments</code> without <code>Authorization</code> or cookies → <strong>401 Unauthorized</strong></p>
</li>
<li>
<p>Laravel will not know the user → policies using <code>auth()-&gt;user()</code> or <code>$this-&gt;authorize(...)</code> will fail</p>
</li>
</ul>
<hr>
<h2>✅ Summary: What the frontend must do</h2>

Step | Token-based Flow | Session-based SPA Flow
-- | -- | --
1 | Login to receive token | Call /sanctum/csrf-cookie
2 | Store token securely | Login using credentials (/login)
3 | Add Authorization: Bearer <token> | Allow browser to store auth cookies
4 | Include token in all API requests | CSRF token is auto-attached by Axios


<hr>
<p>Let me know which auth method your frontend is using — I can provide exact Axios code for your case, including logout and token refresh.</p></body></html>