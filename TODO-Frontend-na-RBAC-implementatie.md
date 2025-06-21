<html><head></head><body><p>If the frontend is already working with this unified login controller, here’s <strong>what needs to change</strong> (or be confirmed) now that <strong>RBAC using Sanctum token abilities</strong> is enforced.</p>
<hr>
<h2>✅ What Already Works</h2>
<p>Your backend already:</p>
<ul>
<li>
<p>Issues <strong>tokens with abilities</strong> (e.g., <code>['student']</code>, <code>['admin']</code>, <code>['company']</code>).</p>
</li>
<li>
<p>Returns the token and the <code>user_type</code> in the login response.</p>
</li>
<li>
<p>Uses <code>Sanctum</code> properly to generate scoped tokens.</p>
</li>
</ul>
<p>This is good and <strong>already compatible</strong> with RBAC.</p>
<hr>
<h2>🧠 What the Frontend Needs to Adapt for</h2>
<h3>1. <strong>Send the Token on Every Protected Request</strong></h3>
<p>All protected <code>fetch()</code> calls must include the token in the header:</p>
<pre><code class="language-js">fetch('/api/companies', {
  headers: {
    'Authorization': 'Bearer ' + localStorage.getItem('token'),
    'Content-Type': 'application/json'
  }
});
</code></pre>
<blockquote>
<p>✅ If they're already doing this, no change needed.</p>
</blockquote>
<hr>
<h3>2. <strong>Store and Use the <code>user_type</code></strong></h3>
<p>You're already sending:</p>
<pre><code class="language-json">"user_type": "admin"
</code></pre>
<p>The frontend should:</p>
<ul>
<li>
<p><strong>Store</strong> this in <code>localStorage</code> or <code>sessionStorage</code>:</p>
<pre><code class="language-js">localStorage.setItem('token', data.token);
localStorage.setItem('role', data.user_type);
</code></pre>
</li>
<li>
<p><strong>Use it for RBAC in the UI</strong>, e.g., to show/hide:</p>
<ul>
<li>
<p>Admin panel</p>
</li>
<li>
<p>Company dashboard</p>
</li>
<li>
<p>Student features</p>
</li>
</ul>
</li>
</ul>
<blockquote>
<p>✅ If the frontend doesn’t already distinguish roles, this needs to be added.</p>
</blockquote>
<hr>
<h3>3. <strong>Handle <code>403 Forbidden</code> (Unauthorized)</strong></h3>
<p>Now that you’re using policies and <code>ability:...</code> middleware, any requests made with the <strong>wrong role’s token</strong> will return a <code>403</code>.</p>
<p>The frontend should handle that gracefully:</p>
<pre><code class="language-js">if (response.status === 403) {
  // redirect to login or show "not authorized"
}
</code></pre>
<hr>
<h3>4. <strong>Only Login With the Correct Endpoint if You Use Role-Specific Logins</strong></h3>
<p>If they use role-specific login endpoints like:</p>
<ul>
<li>
<p><code>/api/students/login</code></p>
</li>
<li>
<p><code>/api/companies/login</code></p>
</li>
<li>
<p><code>/api/admins/login</code></p>
</li>
</ul>
<p>...you should confirm each endpoint still issues tokens with correct abilities:</p>
<pre><code class="language-php">$user-&gt;createToken('token', ['student']) // etc
</code></pre>
<blockquote>
<p>Your unified <code>/api/login</code> endpoint already handles that well, so this is just a check.</p>
</blockquote>
<hr>
<h3>✅ Summary of What to Confirm/Change</h3>

Frontend Task | Change Needed? | Explanation
-- | -- | --
Send token in Authorization header | ❓ Yes if not yet | Every request to protected endpoints
Use user_type from login response | ✅ Probably | Needed to show/hide pages by role
Handle 403 Forbidden responses | ✅ Yes | Happens if wrong role accesses route
Use correct login endpoints | ❌ No | Already OK if unified /login is used
Show role-specific views (e.g. admin UI) | ✅ Yes | If not already done

<p>
if (user.role !== 'admin') {
  navigate('/unauthorized'); // or back to home
}
</p>

<hr>
<p>Let me know if you want help refactoring an example frontend <code>fetch()</code> call or adding role checks to the UI.</p></body></html>