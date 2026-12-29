# PortSwigger Web Security Academy – Lab Findings

> **Disclaimer:** All testing, payloads, and evidence documented in this repository were conducted strictly within authorized **PortSwigger Web Security Academy** lab environments for educational purposes.

---

## Finding 1: SQL Injection in WHERE Clause (Retrieval of Hidden Data)
**Lab Link:** [SQL injection vulnerability in WHERE clause allowing retrieval of hidden data]https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data
### Cause (Plain English)
The web application takes the `category` parameter directly from the URL and concatenates it into a backend SQL query without validation or parameterization. This allows an attacker to inject SQL syntax (`' OR 1=1--`) that alters the query's `WHERE` clause and returns hidden, unreleased products.

### Evidence
**HTTP Request:**
```http
GET /filter?category=Gifts'+OR+1=1-- HTTP/2
Host: 0a42006204469b0380885104006d0067.web-security-academy.net
```

**HTTP Response (What Went Wrong):**
```http
HTTP/2 200 OK
Content-Type: text/html; charset=utf-8

<!-- The server evaluated "category = 'Gifts' OR 1=1--" as always true and returned all products in the database, including unreleased items normally hidden by "AND released = 1". -->
```

### Concrete Fix
Use **parameterized queries (prepared statements)** so the database treats user-supplied input strictly as literal data rather than executable SQL commands.

---

## Finding 2: Reflected Cross-Site Scripting (XSS) into HTML Context
**Lab Link:** [Reflected XSS into HTML context with nothing encoded]https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded
### Cause (Plain English)
The blog search feature takes the user's `search` parameter from the URL and reflects it directly inside the HTML response without escaping or encoding special characters. Because `<` and `>` are rendered as raw HTML, the browser executes the injected `<script>` tag as JavaScript.

### Evidence
**HTTP Request:**
```http
GET /?search=%3Cscript%3Ealert(1)%3C%2Fscript%3E HTTP/2
Host: 0a1600f50454e380818f080600810064.web-security-academy.net
```

**HTTP Response (What Went Wrong):**
HTTP/2 200 OK
Content-Type: text/html; charset=utf-8

<h3>Gifts</h3>
<div class="product">
    <h3>Unreleased Product / Hidden Item</h3>
</div>

<h1>0 search results for '<script>alert(1)</script>'</h1>
```

### Concrete Fix
Apply **context-aware HTML output encoding** on the server before rendering user input in the browser, converting characters like `<` and `>` into safe HTML entities (`&lt;` and `&gt;`).
