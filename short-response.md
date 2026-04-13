# Short Response: JOIN Queries and Connecting to Postgres

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is the difference between `INNER JOIN` and `LEFT JOIN`? Give a concrete example of when you would use each.

**Your answer:**

An `INNER JOIN` only returns rows where there's a match in both tables. A `LEFT JOIN` returns all rows from the left table, even if there's no match in the right table  those unmatched rows just show `NULL` for the right side. If I had a users table and a bookmarks table, I'd use `INNER JOIN` if I only want users who actually have bookmarks. I'd use `LEFT JOIN` if I want every user, including the ones with zero bookmarks.

---

## Question 2

Look at this query. What will it return, and why do users with zero bookmarks still appear in the results?

```sql
SELECT users.username, COUNT(bookmarks.bookmark_id) AS total_bookmarks
FROM users
LEFT JOIN bookmarks ON users.user_id = bookmarks.user_id
GROUP BY users.user_id;
```

**Your answer:**

This query returns every user's username along with how many bookmarks they have. Users with zero bookmarks still show up because of the `LEFT JOIN` it keeps all rows from the `users` table whether or not they have a match in `bookmarks`. When there's no match, `bookmark_id` comes back as `NULL`, and `COUNT` just treats that as 0, so those users show up with a total of 0 instead of getting dropped from the results.

---

## Question 3

What is the `pg` library and why can't you write SQL directly in a `.js` file without it? And what is a connection pool?

**Your answer:**

`pg` is a Node.js library that lets your JavaScript code actually talk to a PostgreSQL database. Without it, your `.js` file has no way to connect to Postgres JavaScript doesn't have built-in database support, so you need `pg` to handle that connection and send queries. A connection pool is basically a set of pre-opened database connections that your app reuses instead of opening a new one every single time you run a query. It's way more efficient because opening a new connection each time would be slow and expensive.

---

## Question 4

What is a parameterized query and what problem does it solve? Rewrite the unsafe query below as a safe parameterized query using `pg`:

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**

A parameterized query is when you pass user input as a separate argument instead of just dropping it straight into the SQL string. The problem it solves is SQL injection where someone could type something malicious as their username and mess with or expose your whole database. Instead of building the query with the variable baked in, you use a placeholder and let `pg` handle sanitizing it safely. Here's the safe version:

```js
pool.query(`SELECT * FROM users WHERE username = $1`, [username]);
```

---
