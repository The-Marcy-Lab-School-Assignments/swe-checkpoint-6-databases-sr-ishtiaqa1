# Short Response: Databases Checkpoint

Answer each question below in complete sentences. Aim for 3–5 sentences per answer — enough to show that you understand the concept, not just that you memorized a definition. Use the exact terms and concepts from the lessons, but write in your own words. Specific examples and analogies are encouraged.

---

## Question 1

What is the difference between **authentication** and **authorization**? Give a concrete example of how a user would encounter each in the context of a fullstack web application.

**Your answer:**

**Authentication** is the process of verifying who a user is, for example, when you submit your email and password on a login form, the server checks those credentials against the database to confirm your identity. **Authorization**, on the other hand, determines what an authenticated user is allowed to do, for instance, after logging in, a regular user trying to access an `/admin` dashboard would be blocked because they lack the required permissions. You must be authenticated before authorization even applies, but being authenticated doesn't automatically grant you access to every resource.

---

## Question 2

Why should passwords **never** be stored as plaintext in a database? Explain what hashing is and its key properties that allow a server to verify a password without ever storing the original?

**Your answer:**

Storing passwords as plaintext means that if your database is ever breached, an attacker instantly has every user's real password, which is catastrophic because many people reuse passwords across sites. **Hashing** is a one-way transformation that converts a password into a fixed-length string using an algorithm like `bcrypt`; it is one-way, meaning you cannot reverse the hash back into the original password. When a user logs in, the server hashes the submitted password with the same algorithm and **salt**, then compares the resulting digest to the stored hash, if they match, the password is correct, and the plaintext never needs to be stored.

---

## Question 3

Explain what it means when we say that "HTTP is stateless"? Explain why cookies are necessary in order to keep users logged-in across multiple sessions and how a server and a client work together to achieve this functionality.

**Your answer:**

**HTTP** is **stateless**, meaning every request the client sends to the server is completely independent, the server has no built-in memory of previous requests, so it cannot know on its own that you were just logged in a moment ago. **Cookies** solve this by allowing the server to send a small piece of data to the browser after a successful login, which the browser then automatically attaches to every subsequent request. The server uses that **session ID** to look up your session in its store and confirm you are still **authenticated**, effectively simulating persistent state on top of a stateless protocol.

---

## Question 4

A frontend can hide a "Delete Account" button from users who aren't logged in. Why isn't that enough to protect the `DELETE /api/users/:id` route on the server? What are the two layers of protection that the backend implements to protect against this?

**Your answer:**

Hiding a "Delete Account" button on the frontend only affects what a user sees in the UI any technically savvy person can send a `DELETE /api/users/:id` request directly using a tool like **Postman** or `curl`, completely bypassing the frontend. The backend must therefore implement two layers of protection, first, **authentication middleware** that checks whether a valid session or token is present on the request, and second, authorization checks that verify the authenticated user actually has permission to perform that specific action. For example, confirming that a user can only delete their own account and not someone else's.

---

## Question 5

What is **SQL injection**? Explain what makes the code below unsafe, then describe how parameterized queries fix the problem.

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**

The unsafe code directly interpolates user input into the SQL string, so if a malicious user submits a username like `' OR '1'='1`, the resulting query becomes logically always-true and could return all rows in the database, or worse, a user could append `; DROP TABLE users;` to destroy data entirely. SQL injection exploits the fact that the database cannot distinguish between the developer's intended SQL structure and attacker-supplied input when they are concatenated together as one string. **Parameterized queries** fix this by sending the SQL template and the user input separately to the database driver, which treats the input strictly as a data value and never as executable SQL, for example, `pool.query('SELECT * FROM users WHERE username = $1', [username])`.

---

## Question 6

What problem does the **`/api/auth/me`** endpoint pattern solve? When does the frontend call it and what does it return?

**Your answer:**

The `/api/auth/me` endpoint solves the problem of the frontend not knowing who the currently logged-in user is after a page refresh. The frontend calls this endpoint on initial app load, sending along the session cookie that was stored in the browser. The server reads the cookie, validates the session, and returns the corresponding user object, allowing the frontend to restore its authenticated state without requiring the user to log in again.

---
