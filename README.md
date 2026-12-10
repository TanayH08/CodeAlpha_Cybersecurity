# Secure Coding Review

## CodeAlpha Internship --- Task 3

**Project:** Web Application Security Lab\
**Repository:**
https://github.com/Udaykaleeeeee/web-application-security-lab\
**Assessment type:** Local application security assessment\
**Environment:** Ubuntu Linux, Python virtual environment, Flask,
SQLite\
**Assessment date:** 7 December 2026

------------------------------------------------------------------------

## 1. Executive Summary

This assessment examined a Flask-based web application designed to
demonstrate common web application security vulnerabilities and their
secure alternatives.

The review combined source-code inspection with practical testing of
vulnerable and secure endpoints.

Three vulnerabilities were successfully demonstrated:

1.  SQL Injection
2.  Reflected Cross-Site Scripting (XSS)
3.  Insecure Direct Object Reference (IDOR), a form of broken access
    control

The assessment also examined authentication, password handling, session
configuration, CSRF protection indicators, application dependencies, and
Git configuration.

The application includes several positive security practices, including
password hashing, parameterized SQL queries in secure routes, HTTPOnly
session cookies, and a SameSite cookie setting.

A potential CSRF protection gap was identified. It requires further
verification before being treated as a confirmed vulnerability.

## 2. Scope and Methodology

### Scope

The assessment covered:

-   User registration and authentication
-   Password storage and verification
-   SQL query handling
-   Reflected user input
-   Profile access and authorization
-   Session configuration
-   CSRF protection indicators
-   Application templates and JavaScript
-   Dependency configuration
-   Git ignore configuration

### Methodology

The following activities were performed:

1.  Inspected relevant Python source files and HTML templates.
2.  Examined authentication and session-management logic.
3.  Compared intentionally vulnerable endpoints with secure
    alternatives.
4.  Tested harmless security payloads against the local application.
5.  Observed application responses and access-control behaviour.
6.  Inspected configuration and dependency files for additional security
    concerns.

All practical testing was conducted against the local educational
application.

## 3. Findings

### Finding 1: SQL Injection

**Severity:** High in an application handling real user data\
**Status:** Demonstrated

#### Description

SQL Injection occurs when an application incorporates untrusted user
input directly into a database query. An attacker may manipulate the
query's logic and retrieve or modify data without authorization.

#### Testing performed

The vulnerable product-search endpoint was tested using:

``` text
' OR '1'='1' --
```

#### Observed result

-   The vulnerable endpoint returned all four sample products.
-   The secure endpoint returned no matching products for the same
    input.

#### Root cause

The vulnerable implementation constructs SQL using string interpolation:

``` python
f"SELECT ... WHERE name LIKE '%{term}%' ..."
```

This allows user input to become part of the SQL statement itself.

#### Secure implementation

The secure search endpoint uses parameterized SQL queries. User input is
supplied separately as a parameter rather than incorporated into the SQL
command.

#### Recommended remediation

-   Use parameterized queries or prepared statements.
-   Avoid constructing SQL statements through string concatenation or
    interpolation.
-   Apply appropriate input validation.
-   Use database accounts with only the permissions required by the
    application.

### Finding 2: Reflected Cross-Site Scripting (XSS)

**Severity:** Medium to High, depending on application context\
**Status:** Demonstrated

#### Description

Reflected XSS occurs when an application takes user-controlled input and
returns it to a webpage without appropriate output encoding. This can
allow injected JavaScript to execute in another user's browser.

#### Testing performed

The following harmless test payload was submitted to the local
vulnerable search page:

``` html
<script>alert('XSS')</script>
```

#### Observed result

-   The vulnerable endpoint executed the injected JavaScript and
    displayed an alert.
-   The secure endpoint displayed the submitted text without executing
    it.

#### Root cause

The vulnerable implementation uses:

``` python
Markup(term)
```

This marks the supplied input as trusted HTML, bypassing normal
escaping.

The secure endpoint passes the input normally, allowing Jinja's
automatic HTML escaping to handle it.

#### Recommended remediation

-   Avoid marking untrusted input as safe HTML.
-   Retain automatic template escaping.
-   Validate and sanitize input where appropriate.
-   Apply a suitable Content Security Policy as an additional defensive
    measure.
-   Avoid unsafe DOM manipulation in client-side JavaScript.

### Finding 3: Insecure Direct Object Reference (IDOR)

**Severity:** High in an application containing private user records\
**Status:** Demonstrated

#### Description

IDOR occurs when an application allows a user to access another user's
information by manipulating an object identifier without properly
checking authorization.

#### Testing performed

Two dummy accounts were used during testing.

While authenticated as the second account, the profile identifier was
changed to request another user's profile.

The following endpoints were tested:

-   `/profile/1`
-   `/profile/secure/1`
-   `/api/users/1`
-   `/api/secure/users/1`

#### Observed result

-   The vulnerable profile endpoint exposed another user's profile.
-   The vulnerable API endpoint returned another user's profile
    information in JSON.
-   The secure profile endpoint returned HTTP 403 Forbidden.
-   The secure API endpoint also blocked unauthorized access.

#### Root cause

The vulnerable routes checked whether the requester was authenticated
but did not verify whether the requester was authorized to access the
requested user's record.

#### Recommended remediation

-   Enforce object-level authorization on every sensitive resource.
-   Verify ownership or permissions on the server side.
-   Never rely on hidden links or frontend restrictions for access
    control.
-   Apply authorization checks consistently across webpage and API
    endpoints.

## 4. Additional Security Observations

### 4.1 Authentication and Password Storage

The authentication implementation uses Werkzeug's password hashing
functions:

-   `generate_password_hash()`
-   `check_password_hash()`

The reviewed authentication and database code does not store passwords
directly as plain text.

**Assessment:** Appropriate password-hashing implementation observed.

Further checks, including rate limiting and account lockout protections,
were outside the completed review.

### 4.2 Session Configuration

The application includes the following settings:

``` python
SESSION_COOKIE_HTTPONLY=True
SESSION_COOKIE_SAMESITE="Lax"
```

The secret key is obtained from the `LAB_SECRET_KEY` environment
variable, with a random fallback.

HTTPOnly helps prevent ordinary JavaScript from reading the session
cookie.

SameSite=Lax provides some protection against cross-site request
scenarios.

For production deployment, a stable, securely managed secret key should
be configured. HTTPS deployments should also explicitly enable Secure
session cookies.

### 4.3 CSRF Protection

Searches for common CSRF protection references did not identify a CSRF
implementation in the project.

The application contains state-changing POST routes, including profile
updates and logout.

SameSite=Lax provides partial mitigation but is not a complete
replacement for CSRF protection.

**Assessment:** Potential security gap requiring further verification.

**Recommendation:** Implement CSRF tokens for state-changing forms and
validate tokens on the server side.

### 4.4 Debug Configuration

No explicit `debug=True` configuration was identified in the inspected
project files.

This does not establish whether debug mode could be enabled through an
external launch command or environment configuration.

### 4.5 Git Configuration

The `.gitignore` file excludes important local files and directories,
including:

-   Virtual environments
-   Local instance databases
-   SQLite runtime files
-   Environment variables and secret configuration files

The reviewed `git status --short` command returned no uncommitted
changes.

This does not independently verify the contents of previous Git commits.

## 5. Summary of Findings

  Finding                        Severity           Result
  ------------------------------ ------------------ -------------------------------
  SQL Injection                  High               Demonstrated
  Reflected XSS                  Medium--High       Demonstrated
  IDOR / Broken Access Control   High               Demonstrated
  CSRF protection gap            Potential          Further verification required
  Password hashing               Positive control   Observed
  HTTPOnly and SameSite          Positive control   Observed
  Git ignore configuration       Positive control   Observed

Severity ratings are contextual assessments for a real application. The
vulnerabilities were demonstrated in an intentionally vulnerable local
training environment.

## 6. Recommendations

1.  Replace dynamically constructed SQL queries with parameterized
    queries.
2.  Preserve Jinja's automatic escaping and avoid trusting unvalidated
    HTML input.
3.  Implement server-side authorization checks for every user-specific
    resource.
4.  Introduce CSRF token validation for state-changing forms.
5.  Configure a stable secret key through secure environment
    configuration.
6.  Enable Secure session cookies when deploying over HTTPS.
7.  Consider login rate limiting and additional authentication
    protections.
8.  Verify that no secrets or sensitive local database files are present
    in the Git repository's commit history.
9.  Perform further testing before deploying the application outside the
    local training environment.

## 7. Conclusion

The assessment successfully demonstrated three important web application
vulnerabilities: SQL Injection, Reflected XSS, and IDOR.

It also demonstrated how secure coding practices can mitigate these
issues through parameterized SQL queries, automatic output escaping, and
server-side authorization checks.

The exercise provided practical exposure to vulnerability
identification, source-code inspection, controlled testing, and security
remediation.

The assessment was limited to the reviewed files and tested endpoints.
It should not be interpreted as a complete penetration test or
certification of application security.

------------------------------------------------------------------------

## Appendix A: Evidence Checklist

   
-   SQL Injection: vulnerable search showing all four sample
    products after the test input. ![imag alt](https://github.com/TanayH08/CodeAlpha_Cybersecurity/blob/282af8cddbbc82cfd72274f14d36a33fc323125c/Screenshots/T3_SQLi_Vulnerable_Injection.png)
   SQL Injection: secure search showing no matching products for
    the same input. ![image alt](https://github.com/TanayH08/CodeAlpha_Cybersecurity/blob/282af8cddbbc82cfd72274f14d36a33fc323125c/Screenshots/T3_SQLi_Secure_Injection.png
)




  


- Reflected XSS: harmless alert appearing on the vulnerable page. ![image alt](https://github.com/TanayH08/CodeAlpha_Cybersecurity/blob/282af8cddbbc82cfd72274f14d36a33fc323125c/Screenshots/T3_XSS_Vulnerable.png)

 Reflected XSS: the same payload displayed as text on the secure  page. ![image alt](https://github.com/TanayH08/CodeAlpha_Cybersecurity/blob/282af8cddbbc82cfd72274f14d36a33fc323125c/Screenshots/T3_XSS_Secure.png)







- IDOR: second dummy account viewing the first account's profile through the vulnerable route. ![image alt](https://github.com/TanayH08/CodeAlpha_Cybersecurity/blob/282af8cddbbc82cfd72274f14d36a33fc323125c/Screenshots/T3_IDOR_Vulnerable_Bob.png)
     
 IDOR: secure route returning HTTP 403 Forbidden. ![image alt](https://github.com/TanayH08/CodeAlpha_Cybersecurity/blob/282af8cddbbc82cfd72274f14d36a33fc323125c/Screenshots/T3_IDOR_Secure_Bob.png)




- Project Directory Listing: ![image alt](https://github.com/TanayH08/CodeAlpha_Cybersecurity/blob/282af8cddbbc82cfd72274f14d36a33fc323125c/Screenshots/Project%20directory%20listing.png)


- Project File Listing: ![image alt](https://github.com/TanayH08/CodeAlpha_Cybersecurity/blob/282af8cddbbc82cfd72274f14d36a33fc323125c/Screenshots/Project%20file%20listing.png)


- Project Structure: ![image alt](https://github.com/TanayH08/CodeAlpha_Cybersecurity/blob/282af8cddbbc82cfd72274f14d36a33fc323125c/Screenshots/project%20str..png)
    

**Evidence handling:** Use only dummy accounts and local test data. Crop
screenshots to show the relevant application result, while retaining
enough context to identify the endpoint or test case. Do not expose real
credentials, personal information, session cookies, or secret keys.

## Appendix B: Assessment Limitations
-   Testing was performed against a local educational application.
-   Only the reviewed source files and endpoints are covered by this
    report.
-   No complete automated vulnerability scan or independent penetration
    test is claimed.
-   CSRF protection absence is a potential finding based on source
    searches and should be verified by reviewing the complete
    application and request behaviour.
-   Git status does not establish whether sensitive files exist in
    earlier commits.
-   Findings and severity ratings should be reassessed before any
    production deployment.
